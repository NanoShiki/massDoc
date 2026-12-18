# UE6 MassCore 系统详解

> **源码位置**：`Engine/Source/Runtime/Mass/MassCore`  
> **阅读前提**：面向刚接触 UE、此前未学过 ECS 的开发者。全文不堆砌未解释的术语，首次出现的概念均直接说明原理，并与 UE6 `MassCore` 源码一一对应。

---

## 目录

1. [MassCore 解决什么问题，以及在 UE6 中的模块定位](#1-masscore-解决什么问题以及在-ue6-中的模块定位)
2. [实体与数据：Entity 和 Element 体系](#2-实体与数据entity-和-element-体系)
3. [内存组织方式：Archetype、Chunk 与稀疏存储](#3-内存组织方式archetypechunk-与稀疏存储)
4. [实体存储与总管理器：EntityStorage 与 EntityManager](#4-实体存储与总管理器entitystorage-与-entitymanager)
5. [筛选与遍历数据：Query、ExecutionContext 与表达式](#5-筛选与遍历数据queryexecutioncontext-与表达式)
6. [逻辑执行与多线程调度：Processor、依赖求解与 ProcessingQueue](#6-逻辑执行与多线程调度processor依赖求解与-processingqueue)
7. [访问外部引擎系统：FMassSystem 与线程安全声明](#7-访问外部引擎系统fmasssystem-与线程安全声明)
8. [结构修改的延迟提交：CommandBuffer 与 EntityBuilder](#8-结构修改的延迟提交commandbuffer-与-entitybuilder)
9. [变更监听与实体关系：Observer 与 Relation](#9-变更监听与实体关系observer-与-relation)
10. [动态卸载机制、调试工具与常见错误](#10-动态卸载机制调试工具与常见错误)

---

## 1. MassCore 解决什么问题，以及在 UE6 中的模块定位

### 1.1 传统 `AActor` 在大数量场景下的两个瓶颈

在传统 UE 开发中，一个单位通常是一个 `AActor` 子类，上面挂着各种 `UActorComponent`，每帧在 `Tick()` 里执行逻辑。当场景里同时存在上万个单位（如人群、怪物、子弹）时，性能会明显下降，原因有两点：

1. **对象本身开销过大**：每个 `AActor` 继承自 `UObject`，自带垃圾回收追踪、蓝图反射、组件层级、网络同步框架等大量字段和逻辑，即使这个单位只需要算位置和血量，也要承担全部内存和 `Tick` 调度开销。
2. **内存布局对 CPU 缓存不友好**：
   - 传统对象在内存中是分散分配的，且每个对象把自己的位置、血量、名字、模型指针等所有字段混在一起存放。
   - CPU 每次从主内存读数据时，会一次性读取一整段连续内存（通常 64 字节）放进高速缓存。如果移动逻辑只需要读【位置】和【速度】，却因为数据混放而顺带读进了大量无关字段，缓存命中率会很低，CPU 大部分时间都在等待主内存传输。

### 1.2 ECS 的核心做法

ECS（Entity-Component-System）将“对象”拆开，把**数据**和**逻辑**彻底分离：

- **Entity（实体）**：不再是一个包含数据和函数的类对象，而仅仅是一个编号（ID）。
- **Element（数据与标记，对应 ECS 中的 Component）**：把数据拆成独立的纯结构体，例如位置结构体、速度结构体、血量结构体。结构体里只存数据，不写 `Tick` 逻辑。
- **Processor（处理器，对应 ECS 中的 System）**：只写处理逻辑，不持有具体实体的数据。例如“移动处理器”每帧统一找出所有同时拥有【位置】和【速度】的实体，集中在一个紧密的 `for` 循环里批量更新。

### 1.3 UE6 中 `MassCore` 与 `MassEntity` 的边界

在早期 UE5 中，ECS 核心运行时和 UE 的 `UWorld`（关卡世界）绑定在同一个 `MassEntity` 模块里。在 UE6 中，Epic 完成了拆分：

- **`MassCore`**：存放全部**不依赖 `Engine` 和 `UWorld`** 的纯 ECS 运行时代码，仅依赖 `Core`、`CoreUObject`、`TraceLog`。因此它既可以用于正常游戏，也可以直接运行在无关卡、无渲染的独立命令行程序或纯 C++ 测试程序里。
- **`MassEntity`**：作为 UE 引擎绑定层，负责为每个 `UWorld` 创建和管理 `UMassEntitySubsystem`、把引擎每帧的 Tick 接到 Mass 的阶段调度器上、读取项目配置（`DefaultMass.ini`）。

`MassCore` 自身没有模块启动逻辑（`MassCoreModule.cpp` 是空的默认模块）。当 `MassCore` 需要调用依赖 `UWorld` 的能力（例如按当前世界查找某个 `USubsystem`、读取项目设置的默认 Chunk 大小）时，它在内部定义了函数指针接口（Hook），由 `MassEntity` 模块启动时把具体实现注册进来。

> **新代码编写规范**：只要你的代码不需要访问 `UWorld`、`UMassEntitySubsystem` 或 `UMassEntitySettings`，就直接依赖 `MassCore` 模块，并包含 `#include "Mass/xxx.h"`（例如 `#include "Mass/EntityManager.h"`），不要再使用 `MassEntity` 里已被标注废弃的旧头文件。

---

## 2. 实体与数据：Entity 和 Element 体系

### 2.1 `FMassEntityHandle`（实体句柄）

在代码里代表一个实体的类型是 `FMassEntityHandle`（`Public/Mass/EntityHandle.h`），大小严格为 8 字节，只包含两个 32 位整数：

```cpp
struct alignas(8) FMassEntityHandle
{
    int32 Index = 0;        // 槽位索引。0 固定保留为无效实体
    int32 SerialNumber = 0; // 版本号，每次该槽位重新分配或释放都会递增
};
```

**为什么除了 `Index` 还需要 `SerialNumber`？**  
实体销毁后，它的 `Index` 会被回收并分配给新创建的实体。如果旧代码还留着旧的 `FMassEntityHandle`，系统会对比它的 `SerialNumber` 与该槽位当前的版本号；不一致就说明原实体已销毁，防止误操作到复用该槽位的新实体。

注意：`Handle.IsValid()` / `Handle.IsSet()` 只检查 `Index != 0 && SerialNumber != 0`，无法判断实体当前是否仍然存活；要确认实体是否存活，必须调用 `EntityManager.IsEntityValid(Handle)`。

### 2.2 `FMassElement` 的 7 种数据与标记类型

所有可以挂到实体上的结构体都继承自 `FMassElement`（`Public/Mass/EntityElementTypes.h`）：

| 类型 | 继承的基类 | 作用与特点 | 增删时是否移动实体内存 |
| :--- | :--- | :--- | :---: |
| **Fragment** | `FMassFragment` | 每个实体独有一份的数据（如位置、速度、血量），连续存储在内存块中 | 是 |
| **Tag** | `FMassTag` | 不包含任何成员变量的空结构体，只用来表示“是否具备某种状态”，不占实体数据内存 | 是 |
| **ChunkFragment** | `FMassChunkFragment` | 每个内存块（Chunk）共享一份的数据，用于存放整块实体的汇总信息（如整块包围盒） | 是 |
| **ConstSharedFragment** | `FMassConstSharedFragment` | 多个实体共享的只读数据（如配置参数），因为只读，多线程并发读取天然安全 | 是（改值时可能换块） |
| **SharedFragment** | `FMassSharedFragment` | 多个实体共享的可读写数据。因为支持修改，多线程并发访问受限 | 是（改值时可能换块） |
| **SparseFragment** | `FMassSparseFragment` | 稀疏数据，独立存放在外部按类型划分的存储池里，适合少量实体或频繁开关的附带数据 | **否** |
| **SparseTag** | `FMassSparseTag` | 稀疏标记，仅记录在内存块的稀疏位图中，不改变实体所属的类型组合 | **否** |

### 2.3 对 `FMassFragment` 的内存限制

默认情况下，任何继承自 `FMassFragment` 的结构体都必须满足 C++ 的 `std::is_trivially_copyable_v<T>`（平凡可拷贝，即只包含基础数值、定长数组、`FName`、`FVector` 等可以直接按字节拷贝的成员，**不能包含 `FString`、`TArray`、`TMap` 等自带堆内存分配和自定义析构函数的类型**）。

原因：Mass 在移动实体数据或压缩内存块时，直接执行底层的整块字节拷贝（`FMemory::Memcpy`），且需要保证数据紧密排布在连续内存里。

如果确实需要在 Fragment 中放非平凡可拷贝的成员，必须显式特化以下 Traits 才能通过编译（`Public/MassCoreConcepts.h`）：

```cpp
template<>
struct TMassFragmentTraits<FMyNonTrivialFragment> final
{
    enum { AuthorAcceptsItsNotTriviallyCopyable = true };
};
```

### 2.4 用位图（`FMassElementBitSet`）表示类型集合

程序中所有 `FMassElement` 子类在首次使用时都会被分配一个全局唯一的整数编号（0, 1, 2, ...）。Mass 使用 **`FMassElementBitSet`**（`Public/Mass/Element.h`）来表示“一组元素类型”——本质上是一个二进制位数组，第 `N` 位为 `1` 表示包含编号为 `N` 的结构体。

- 在 UE6 中，Fragment、Tag、ChunkFragment、SharedFragment、ConstSharedFragment 统一共用同一个 `FMassElementBitSet` 编号空间，判断两个集合是否有交集、是否包含，只需要做极快的 CPU 按位与/按位或运算。
- 为了进一步提速，每个组合还会把完整位图折叠压缩成一个 64 位整数 `CompositionSignature`。筛选时先用一条 64 位位运算指令快速排除明显不匹配的组合，通过后再比对完整位图。

---

## 3. 内存组织方式：Archetype、Chunk 与稀疏存储

### 3.1 `Archetype`（按数据组合分组）

Mass 会把**拥有完全相同常规 Element 组合**的所有实体归入同一个 **`FMassArchetypeData`**（简称 Archetype，`Internal/MassArchetypeData.h`）。例如：

- Archetype 1：`[位置, 速度]`
- Archetype 2：`[位置, 速度, 血量]`
- Archetype 3：`[位置, 血量, 死亡Tag]`

此外，Mass 还支持 **`FArchetypeGroups`**（`Public/Mass/ArchetypeGroup.h`）：即使两组实体的 Element 组合完全相同，也可以通过附加 `(GroupType, GroupID)` 把它们拆分到不同的 Archetype 中（例如按父子关系的层级深度分组，或按渲染批次分组）。

### 3.2 `Chunk`（固定大小、按字段分列存放的内存块）

每个 Archetype 内部由若干个固定大小的连续内存块 **`FMassArchetypeChunk`** 组成（默认每块 `128 KB`，可通过 `mass.DefaultChunkMemorySize` 调整）。

在一个 Chunk 内部，数据不是“按实体连续放”，而是 **按字段类型分数组连续存放**（业内称为 SoA，Structure of Arrays）：

```
一个 128 KB 的 FMassArchetypeChunk 内存排布（假设该块可容纳 N 个实体）：
┌──────────────────────────────────────────────────────────────────┐
│ Offset 0 : FMassEntityHandle[N]   (所有实体的句柄连续排在一起)     │
├──────────────────────────────────────────────────────────────────┤
│ 对齐填充  | FragmentA[N]          (所有实体的 FragmentA 连续排布) │
├──────────────────────────────────────────────────────────────────┤
│ 对齐填充  | FragmentB[N]          (所有实体的 FragmentB 连续排布) │
├──────────────────────────────────────────────────────────────────┤
│ 对齐填充  | FragmentC[N]          (所有实体的 FragmentC 连续排布) │
└──────────────────────────────────────────────────────────────────┘
```

这种排布直接解决了 1.1 节里的缓存问题：当处理器遍历【位置】和【速度】时，CPU 顺序读取两条紧邻的连续数组，不需要加载当前逻辑不关心的其他 Fragment（如血量），缓存命中率大幅提高。

同时，Chunk 头部在连续内存之外还存放：
- `ChunkFragmentData`：当前块的一份 ChunkFragment 实例；
- `SharedFragmentValues`：当前块内所有实体共同使用的共享数据值（**注意**：同属一个 Archetype 但共享数据值不同的实体，会被自动分到不同的 Chunk 中）；
- `SparseElements`：当前块内实体的稀疏元素存在性记录；
- `ActiveContentionMask`：64 位原子掩码，供 UE6 并发调度器协调对当前块的并发访问。

### 3.3 实体迁移、删除与内存回收规则

1. **增删常规 Element 会导致实体迁移**：给实体添加一个常规 Fragment 或 Tag 后，它的组合变了，必须把它从旧 Archetype 的 Chunk 中移除，并把它的原有数据拷贝到目标 Archetype 的 Chunk 中。
2. **删除实体采用末尾交换（Swap-with-Last）**：删除一个 Chunk 中间的某个实体时，Mass 会直接把该 Chunk 最后一个存活实体的数据挪到这个空位里，以保持数组绝对紧凑且删除耗时为 `O(1)`。**副作用是实体在 Chunk 里的下标随时可能变化，绝不能在外部缓存实体在 Chunk 中的数组下标。**
3. **插入空位提示（Hint）**：Archetype 维护了 `FirstChunkWithSpaceHint`（全局下界）和 `FirstChunkWithSpaceHintByHash`（按共享值哈希细分的下界），插入新实体时可以直接跳过前面已满的 Chunk，避免线性扫描。
4. **内存自动回收**：
   - 某个 Chunk 的实体数量降为 0 时，会立即调用 `FMemory::Free` 释放那 128 KB 内存（保留空槽位以保证其他 Chunk 索引不变，下次复用再重新分配）。
   - 整个 Archetype 变为 0 个实体时，会登记到 `FDrainedArchetypeList` 中。当所有空 Archetype 持有的残余管理内存超出预算字节数时，按最早变空的顺序释放松弛内存。
   - 当同一共享值组存在多个半满 Chunk 时，可调用 `CompactEntities()` 把它们合并紧缩。

### 3.4 稀疏元素存储（`FSparseElementsStorage`）

如果某个 Tag 或 Fragment 只挂在极少数实体上，或者每几帧就频繁添加/移除，使用常规元素会导致大量 Archetype 组合膨胀和频繁内存拷贝。此时应使用 `FMassSparseTag` 或 `FMassSparseFragment`（`Public/Mass/SparseElementsStorage.h`）：

- **存在性记录在 Chunk 上**：每个 Chunk 按需初始化 `FChunkSparseElements`，维护整块是否含有某稀疏元素的汇总位图 `SparseElementsPresent`（查询时整块都不含则直接跳过）以及每个实体的稀疏位图。
- **数据本体存在外部按类型分块的池里**：`FSparseElementsStorage` 为每种 `FMassSparseFragment` 单独维护一个 `FTypePool`，按 `EntityHandle.Index` 映射到固定大小（默认 128 个元素）的 `FPackedStructDataChunk` 中，并用 `OccupationMask` 位图标记哪些槽位有效。
- 增删稀疏元素**完全不移动实体所在的 Archetype 和 Chunk**。
- 限制：稀疏 Fragment 的析构函数中**不允许**再次调用增删稀疏元素的接口（会破坏正在操作的存储池，在非 Shipping 构建中会触发断言）。

---

## 4. 实体存储与总管理器：EntityStorage 与 EntityManager

### 4.1 实体生命周期的三种状态

一个实体索引在存储层有三种状态（`IEntityStorageInterface::EEntityState`）：

- **`Free`**：未分配，索引在空闲列表里。
- **`Reserved`**：已预留出 `FMassEntityHandle`，但尚未分配 Archetype 和初始化 Fragment 数据。
- **`Created`**：已正式放入某个 Archetype 的 Chunk 中，可以被 Query 遍历到。

### 4.2 并发实体存储（`FConcurrentEntityStorage`）

旧版单线程存储（`FSingleThreadedEntityStorage`）在 5.8 已标记废弃，UE6 统一使用 `FConcurrentEntityStorage`（`Public/Mass/EntityManagerStorage.h`）：

- **两级定长分页表**：默认支持最多 `2^30`（约 10 亿）个实体，每页 `65536` 个槽位。初始化时只分配一个长度为 `16384` 的页指针数组（占用 128 KB），按需分配具体数据页。**已分配的页永远不会重分配或移动地址**，所以查询实体是否有效、获取所属 Archetype 时，通过位运算定位页指针即可无锁读取。
- **单字状态位编码**：每个槽位用一个 32 位整数 `State` 同时存低 30 位 `Generation`（版本号）和第 30 位 `AllocatedBit`（是否已分配）。每次分配与释放都会使版本号加 1（跳过 0），因此已分配槽位的版本号为奇数，空闲槽位为偶数。
- **并发能力边界**：支持多线程并发预留句柄（`Acquire`）和释放句柄（`Release`）；但把预留实体正式写入 Archetype/Chunk 仍需在单线程或 CommandBuffer Flush 时执行。

### 4.3 总管理器 `FMassEntityManager`

`FMassEntityManager`（`Public/Mass/EntityManager.h`）是单个 Mass 运行时实例的根容器。它继承自 `TSharedFromThis<FMassEntityManager>` 和 `FGCObject`（不是 `UObject`，便于脱离 `UWorld` 独立使用），内部统一持有：

- `EntityStorage`：实体槽位表；
- `AllArchetypes`、`FragmentHashToArchetypeMap`、`FragmentTypeToArchetypeMap`：Archetype 存储与检索表；
- `SharedFragmentsContainer` / `ConstSharedFragmentsContainer`：共享数据去重与托管容器；
- `SparseElementsStorage`：稀疏 Fragment 存储池；
- `DrainedArchetypes`：空 Archetype 内存回收列表；
- `ObserverManager`、`TypeManager`、`RelationManager`：观察者、类型元数据、关系管理器；
- `DeferredCommandBuffers[2]` 与 `CommandBufferPool`：双缓冲延迟命令队列与线程缓冲池。

在引擎环境中，通常从 `UMassEntitySubsystem::GetMutableEntityManager()` 获取当前世界的实例；只有在无 `UWorld` 程序中才手动创建 `FMassEntityManager` 并调用 `Initialize()`。

---

## 5. 筛选与遍历数据：Query、ExecutionContext 与表达式

### 5.1 `FMassEntityQuery`（查询条件与缓存）

`FMassEntityQuery`（`Public/Mass/EntityQuery.h`、`Requirements.h`）用于声明“要筛选哪些实体”以及“对每个数据要读还是写”：

- **存在性规则（`EMassFragmentPresence`）**：
  - `All`：必须全部包含；
  - `Any`：至少包含其中一个；
  - `None`：必须全部不包含；
  - `Optional`：如果包含就绑定数组视图，不包含也能匹配（视图为空）。
- **访问权限（`EMassFragmentAccess`）**：`None`（仅判断有无，不读写数据）、`ReadOnly`（只读）、`ReadWrite`（可读写）。
- 如果传入的模板类型是稀疏元素（`FMassSparseFragment` / `FMassSparseTag`），`AddRequirement<T>` 和 `AddTagRequirement<T>` 会自动转发给稀疏需求列表。
- **增量缓存机制**：每个 Archetype 创建时记录了递增的 `CreatedArchetypeDataVersion`。Query 在 `CacheArchetypes()` 时只检查版本号大于上次缓存值的新 Archetype，避免每帧重复扫描所有历史 Archetype。

### 5.2 标准遍历写法与常用变体

最基础的处理器查询写法如下：

```cpp
void UMyMoveProcessor::ConfigureQueries(const TSharedRef<FMassEntityManager>& EntityManager)
{
    EntityQuery.AddRequirement<FTransformFragment>(EMassFragmentAccess::ReadWrite);
    EntityQuery.AddRequirement<FVelocityFragment>(EMassFragmentAccess::ReadOnly);
    EntityQuery.AddTagRequirement<FDeadTag>(EMassFragmentPresence::None);
}

void UMyMoveProcessor::Execute(FMassEntityManager& EntityManager, FMassExecutionContext& Context)
{
    EntityQuery.ForEachEntityChunk(Context, [](FMassExecutionContext& ChunkContext)
    {
        const float DeltaTime = ChunkContext.GetDeltaTimeSeconds();
        TArrayView<FTransformFragment> Transforms = ChunkContext.GetMutableFragmentView<FTransformFragment>();
        TConstArrayView<FVelocityFragment> Velocities = ChunkContext.GetFragmentView<FVelocityFragment>();

        for (int32 Index = 0; Index < ChunkContext.GetNumEntities(); ++Index)
        {
            Transforms[Index].Location += Velocities[Index].Value * DeltaTime;
        }
    });
}
```

除基础 `ForEachEntityChunk` 外，常用的遍历能力包括：

| 接口 / 类型 | 说明 |
| :--- | :--- |
| `ParallelForEachEntityChunk` | 将各个 Chunk 分发到工作线程并行处理；支持 `EParallelExecutionFlags::AutoBalance` 动态负载均衡。**若 Query 声明了写入 `SharedFragment`，会自动回退为串行执行** |
| `ForEachEntityChunk(Context, FExecutionLimiter&, Func)` | 限额分批遍历：每次调用最多处理达到 `EntityLimit` 所在 Chunk 后暂停，内部游标自动记住进度，下次调用接着往后遍历 |
| `ForEachEntityChunk(EntityCollection, ...)` | 仅处理指定的部分实体集合（例如 Observer 刚收到的变动实体） |
| `FMassEntityFilterFunction` | 逐实体批量过滤：给回调传入句柄数组和栈内联位图（512 位无堆分配），由回调标出要保留的实体 |
| `UE::Mass::FQueryExecutor` | 更安全的声明式封装（`Mass/QueryExecutor.h`）：将查询需求和数组视图访问器声明在同一处，自动完成注册和每 Chunk 绑定，避免手写 `AddRequirement` 与 `GetFragmentView` 不一致 |

### 5.3 辅助访问类型

- **`FMassExecutionContext`**（`Mass/ExecutionContext.h`）：在遍历回调中提供当前 Chunk 的 Fragment 数组视图、ChunkFragment、SharedFragment、实体句柄列表、DeltaTime、外部系统访问接口以及 `Defer()` 延迟命令缓冲。
- **`FMassEntityView`**（`Mass/EntityView.h`）：用于按单个 `FMassEntityHandle` 临时读取或修改其 Fragment（推荐使用 `FMassEntityView::TryMakeView(EntityManager, Handle)`）。它直接指向当前 Chunk 的内存位置，**仅在当前作用域有效，禁止跨帧或跨结构修改保存**。
- **`UE::Mass::FEntityCollection`**（`Mass/EntityCollection.h`）：跨多个 Archetype 收集任意实体句柄的容器。它内部缓存了按 Archetype 分组后的连续下标范围，并通过 `EntityOrderVersion` 自动检测过期与重建，适合传递给批量 API。

### 5.4 UE6 通用布尔表达式引擎（`MassElementExpression`）

传统 Query 只能表达扁平的 `All / Any / None` 条件。UE6 新增了 `TMassExpressionDomain`（`Public/MassElementExpression.h`），支持用 `And / Or / Not` 与括号作用域组合成任意复杂的布尔逻辑树，编译后将多态节点紧凑存放在一块连续内存中，配合基于 `FMemStack` 的零堆分配位掩码做批量求值。注意：文本序列化（从字符串解析表达式）在 Shipping 构建中会被 `WITH_MASS_EXPRESSION_SERIALIZATION=0` 裁剪，正式逻辑应通过 C++ 构建表达式。

---

## 6. 逻辑执行与多线程调度：Processor、依赖求解与 ProcessingQueue

### 6.1 `UMassProcessor` 与执行阶段（Phase）

业务逻辑通过继承 `UMassProcessor`（`Public/Mass/Processor.h`）实现。关键属性包括：

- **运行环境过滤**：`EProcessorExecutionFlags` 控制该处理器在 `Standalone` / `Server` / `Client` / `Editor` / `EditorWorld` 中的哪些模式运行。
- **所属执行阶段**：默认支持 6 个标准阶段 `EMassProcessingPhase`（`PrePhysics`、`StartPhysics`、`DuringPhysics`、`EndPhysics`、`PostPhysics`、`FrameEnd`），也支持通过 `ProcessingPhaseName` 归属到自定义名称的阶段。
- **显式顺序配置**：`FMassProcessorExecutionOrder` 可设置所属组（`ExecuteInGroup`）、必须在哪些处理器/组之前运行（`ExecuteBefore`）或之后运行（`ExecuteAfter`），并可配合 `ExecutionPriority` 调整优先级。
- **激活状态**：`EActivationState` 支持 `Inactive`（停用）、`Active`（每帧执行）、`OneShot`（执行一次后自动停用）。
- **阶段协调器 `FPhaseCoordinator`**（`Public/Mass/PhaseCoordinator.h`）：在 `MassCore` 内管理所有注册阶段的处理器图、动态增删处理器、阶段先后编排与周期暂停逻辑；引擎侧的 `FMassProcessingPhaseManager` 只负责按 UE 的 Tick 回调驱动它。

### 6.2 依赖求解器（`FMassProcessorDependencySolver`）

每个 `UMassProcessor` 把自己的 `FMassEntityQuery` 通过 `RegisterQuery()` 注册后，框架就知道每个处理器会读取和修改哪些资源（Fragment、ChunkFragment、SharedFragment、SparseElement、External System）。

`FMassProcessorDependencySolver`（`Public/Mass/ProcessorDependencySolver.h`）在执行前根据这些信息构建无冲突的依赖图：

1. **自动生成数据依赖边**：
   - 两个处理器都只读同一资源 → 无冲突，允许并行；
   - 至少一方写该资源 → 产生读写或写写冲突，建立先后顺序边（如果两者的资源按 Archetype 隔离且匹配的 Archetype 列表没有交集，则无需建边；间接 Fragment 和稀疏元素属于跨 Archetype 访问，始终按类型冲突建边）。
   - 如果配置产生了循环依赖，求解器会记录错误日志并断环。
2. **无匹配实体的处理器裁剪（Query-based Pruning）**：如果某个处理器所有注册的 Query 当前都没有匹配到任何 Archetype，且 `ShouldAllowQueryBasedPruning()` 返回 `true`，求解器会把它从本轮执行中剔除，但保留它原本连接的先后依赖传递关系，防止破坏其他处理器的顺序。
3. **增量失效校验（`IsResultUpToDateIncremental`）**：当运行时新建了 Archetype 时，UE6 不再无条件重算整个阶段的依赖图，而是先检查新 Archetype 是否激活了之前被裁剪的处理器，或者是否在现有处理器之间引入了新的冲突；如果没有，直接复用已缓存的依赖图。

### 6.3 UE6 新一代并发调度器：`FProcessingQueue`

传统静态依赖图（`UE::Mass::Executor::TriggerParallelTasks`）中，只要两个处理器都修改了同一个 Fragment（即使业务上不要求严格先后），也只能完全串行执行。

UE6 引入的 `UE::Mass::FProcessingQueue`（`Public/Mass/ProcessingQueue.h`、`ProcessingQueueTypes.h`）将并发粒度细化到了 **Chunk 级别**：

1. **全局级互斥（`FContentionMatrix`）**：针对无法按 Chunk 隔离的共享资源（如外部系统、`SharedFragment`、稀疏元素、间接访问），构建位矩阵并用 `FActiveContentionTracker` 保证冲突项不会同时运行。
2. **Chunk 级无锁竞争染色（Contention Coloring）**：
   - `InitQueue()` 分析可并发但访问同一 Fragment 的 Query 对，为每对冲突分配一个 64 位掩码中的共享颜色位。
   - 执行时，Query 在处理某个 `FMassArchetypeChunk` 前，用无锁原子 CAS 调用 `Chunk.TryAcquireContention(Mask)` 占位，处理完释放；如果目标 Chunk 已被冲突 Query 占用，就先延后处理其他 Chunk，稍后重试。
   - 对没有任何冲突的 Query（`Mask == 0`），直接跳过原子操作，无额外开销。
3. **主线程调度优化**：队列将处理器区分为“主线程专属”、“主线程关键路径”和“纯异步”三类。主线程完成必须由主线程执行的处理器后，如果还有空闲时间，会主动领取关键路径和异步任务协助完成；在专用服务器（`MASS_DO_PARALLEL == 0`）或开启 `SetRunInline(true)` 时，直接在调用线程按确定的 `CommandMergeRank` 顺序执行，避免线程派发开销。

---

## 7. 访问外部引擎系统：`FMassSystem` 与线程安全声明

处理器如果需要访问 Mass 之外的系统（例如 UE 的 `UWorldSubsystem`、导航系统、物理系统），不能直接绕过框架调用 `GetWorld()->GetSubsystem<...>()`，否则依赖求解器无法感知冲突，会导致多线程数据竞争。

### 7.1 声明与注册方式（UE6 规范）

UE6 废弃了直接以 `USubsystem` 类作为键的旧路径，统一使用派生自 `FMassSystem` 的伴随结构体（`Public/MassSystem.h`）：

```cpp
// MySubsystem.h
USTRUCT()
struct FMassSystem_MySubsystem : public FMassSystem
{
    GENERATED_BODY()
};

template<>
struct TMassSystemTraits<FMassSystem_MySubsystem> final
{
    enum
    {
        GameThreadOnly = false,   // 默认是 true！不声明就会强制在主线程执行
        ThreadSafeWrite = true,   // 为 true 时表示写操作本身已保证线程安全，求解器按只读处理
    };
};

UE_DECLARE_MASS_SUBSYSTEM_WRAPPER(UMySubsystem, FMassSystem_MySubsystem);

// MySubsystem.cpp（必须放在 .cpp 中，不可放在头文件）
UE_DEFINE_MASS_SUBSYSTEM_WRAPPER(UMySubsystem, FMassSystem_MySubsystem);
```

**为什么 `UE_DEFINE_MASS_SUBSYSTEM_WRAPPER` 必须写在 `.cpp` 里？**  
该宏会引用 `MassCore` 导出的函数 `RegisterStaticSubsystemWrapper`。如果写在头文件里，所有包含该头文件的模块都会被迫增加对 `MassCore` 的链接依赖。

### 7.2 权限声明与运行时校验

- 在 `ConfigureQueries` 中调用 `EntityQuery.AddSystemRequirement<FMassSystem_MySubsystem>(EMassFragmentAccess::ReadWrite)`（旧代码仍可暂时调用 `AddSubsystemRequirement<UMySubsystem>`）。
- 在 `Execute` 中通过 `Context.GetSystem<UMySubsystem>()`（只读）或 `Context.GetMutableSystem<UMySubsystem>()`（读写）获取实例。
- 底层由 `UE::Mass::FSystemAccess`（`Mass/SystemAccess.h`）负责两件事：先对照位图校验是否声明了对应权限（未声明直接触发 `ensure` 报错），再通过 `ResolveSystemInstanceHook` 解析系统实例并缓存在本次执行上下文中。

---

## 8. 结构修改的延迟提交：CommandBuffer 与 EntityBuilder

### 8.1 为什么不能在遍历期间直接修改实体结构？

当处理器正在遍历 Chunk 时，多个线程可能正同时读取各个 Archetype 下的 Chunk 指针和数组视图。如果此时直接创建实体、销毁实体或增删常规 Fragment/Tag，就会引发 Chunk 重分配或 Swap-with-Last 重排，使正在运行的视图指针失效。

因此，处理器内部对实体结构的修改必须通过 `Context.Defer()` 写入延迟命令缓冲区 **`FMassCommandBuffer`**（`Public/Mass/CommandBuffer.h`），等本轮执行结束后统一在主线程提交（Flush）：

```cpp
if (Healths[Index].Value <= 0.f)
{
    Context.Defer().AddTag<FDeadTag>(ChunkContext.GetEntity(Index));
    // 或销毁实体：Context.Defer().DestroyEntity(ChunkContext.GetEntity(Index));
}
```

### 8.2 多线程缓冲、双缓冲与 Flush 排序规则

1. **线程专属缓冲与对象池（`FCommandBufferPool`）**：每个 `FMassCommandBuffer` 只允许创建它的线程执行 `PushCommand`。并行执行时，工作线程仅在真正调用 `Defer()` 时才从对象池借出一个空缓冲，执行完后通过带锁的 `MoveAppend` 合并到主缓冲中，再把空缓冲还回池内复用。
2. **双缓冲机制**：`FMassEntityManager` 持有 `DeferredCommandBuffers[2]`。Flush 正在消费 0 号缓冲时，如果中途触发的 Observer 又调用 `Defer()` 推入了新命令，新命令会被写入 1 号缓冲，待 0 号缓冲执行完后自动翻转继续消费 1 号缓冲，避免边读边写冲突。
3. **Flush 固定优先级排序（`Private/CommandBuffer.cpp`）**：无论命令推入的先后顺序如何，Flush 前会按操作类型进行稳定排序（同类型保留推入顺序），依次执行：
   1. `Create`（创建实体）
   2. `Add`（添加 Fragment / Tag / Sparse）
   3. `ChangeComposition`（切换组成，如 `SwapTags`）
   4. `Set`（设置 Fragment 数值）
   5. `Remove` / `Destroy`（移除元素、销毁实体）
   6. `None`（未分类命令）
4. **优先使用编译期模板命令自动合批**：如 `AddElements<T...>()`、`RemoveElements<T...>()`、`SwapTags<TOld, TNew>()`、`DestroyEntity()` 会把全帧所有实体聚合成同一条批量命令，一次性按 Archetype 迁移；需要执行自定义回调时，可使用 `FMassDeferredCreate/Add/Remove/ChangeComposition/Set/DestroyCommand`。

### 8.3 单实体链式构造器：`FEntityBuilder`

在非遍历热路径（如关卡初始化、响应交互）创建单个实体时，可以使用 `UE::Mass::FEntityBuilder`（`Public/Mass/EntityBuilder.h`）：

```cpp
FMassEntityHandle NewEntity = EntityManager.MakeEntityBuilder()
    .Add<FAliveTag>()
    .Add<FTransformFragment>(FTransform(FVector(100, 200, 0)))
    .Add_GetRef<FHealthFragment>().Value = 100.f;
// 调用 .Commit() 完成创建；若需连续创建多个相同配置的实体，可调用 .CommitAndReprepare()
```

- `FEntityBuilder` 支持隐式转换为 `FMassEntityHandle`（首次取值时自动预留实体句柄）。
- 支持 `SetForceDeferredCommit(true)` 强制通过延迟命令提交；实例非线程安全，仅限单线程使用。
- 另外，`MassCore` 的实体存储、处理窗口计数和命令缓冲区均使用了事务安全锁（`UE::FTransactionallySafeMutex`）及 `UE_AUTORTFM_OPEN` 回滚处理器，兼容 UE6 的 AutoRTFM 事务内存机制。

---

## 9. 变更监听与实体关系：Observer 与 Relation

### 9.1 Observer（变更观察者）

当需要在实体出生、销毁或添加/移除特定 Element 时自动执行一段初始化或清理逻辑，可以继承 `UMassObserverProcessor`（`Public/Mass/ObserverProcessor.h`、`ObserverManager.h`）：

- **支持的 4 种操作（`EMassObservedOperation`）**：`CreateEntity`、`DestroyEntity`、`AddElement`、`RemoveElement`（可通过 `EMassObservedOperationFlags` 组合订阅，例如 `Add = CreateEntity | AddElement`）。
- **多类型订阅与自动去重**：在构造函数中填充 `ObservedTypes` 数组和 `ObservedOperations`。如果同一批实体同时添加了多个被观察的类型，框架内部会自动去重，确保该观察者的 `Execute()` 每批只触发一次。通过 `Context.GetAuxData().Get<FMassObserverExecutionContext>()` 可读取当前触发的操作类型和涉及的结构体列表。
- **触发时机**：
  - `CreateEntity` / `AddElement` 在数据写入完成后触发；
  - `DestroyEntity` / `RemoveElement` 在数据**真正删除之前**触发，因此观察者里仍然可以读取即将被移除的 Fragment 数据来做资源回收。
- **合并通知锁**：连续对同一批实体执行多次结构操作时，可以提前持有 `EntityManager.GetOrMakeCreationContext()`（创建期）或 `EntityManager.GetOrMakeObserversLock()`（修改期），把多次零散变更合并到锁释放时统一派发一次观察者。

### 9.2 Relation（实体间关系系统）

`MassCore` 内置了实体关系管理机制（`Public/Mass/EntityRelations.h`、`RelationManager.h`、`Relations/ChildOf.h`），用来表达实体之间的有向关联（如父子关系）：

- **关系实例化为实体**：创建一条 `(Subject, Object)` 关系时，系统会创建一个专门的“关系实体”（携带 `FMassRelation` 派生 Tag 和关系 Fragment），同时在 `FRelationManager` 中维护双向查找表，支持零堆分配的回调遍历（`ForEachRelationSubject` / `ForEachRelationObject`）。
- **可配置的关系约束（`FRelationTypeTraits` / `FRoleTraits`）**：
  - **独占性（`bExclusive`）**：分别控制 Subject 和 Object 能否同时参与多条同类型关系，从而定义 `1:1`、`N:1` 或 `N:M` 关系。例如内置的 `FMassChildOfRelation` 规定每个子节点只能有 1 个父节点，但 1 个父节点可以有多个子节点。
  - **删除策略（`ERemovalPolicy`）**：任意一方实体被销毁时，自动执行 `CleanUp`（仅清理关系记录）、`Destroy`（级联销毁关系实体及另一方实体）、`Splice`（重连拓扑）或 `Custom`（自定义观察者处理）。
  - **层级深度排序（`bCreateRelationEntitiesInHierarchy`）**：开启后会自动按层级深度为关系实体分配 `FArchetypeGroup`，保证 Query 在处理关系时天然按从顶层到底层的顺序执行。
- **共享实体链接（`FMassEntityLinkFragment`）**：继承自 `FMassConstSharedFragment`，当大量实体需要间接读取同一个目标实体的数据时，使用该 Fragment 可把指向同一目标的实体自动归入相同 Chunk，减少随机内存访问。

---

## 10. 动态卸载机制、调试工具与常见错误

### 10.1 模块动态卸载管理（`FModuleElementLedger`）

UE6 支持运行时卸载包含编译期 `UClass` / `UScriptStruct` 的模块（如 Merged Modules 或插件卸载）。`Public/Mass/ModuleElementLedger.h` 作为 Mass 中唯一监听 `CompiledInUObjectsRegisteredDelegate` 和 `CompiledInUObjectsRemovedDelegate` 的中枢，在模块卸载时协调全系统安全清理：

- **Manifest 通道**：向注册表类组件（如 ObserverRegistry、TypeManager）下发以 `TObjectKey` 记录的不可变卸载清单 `FModuleUnloadManifest`，清理过期注册项（可立即执行或推迟到安全点，并在 GC 前强制完成）。
- **4 阶段全局屏障（`EModuleUnloadStage`）**：
  1. `SafePoint`：检查是否正处于 Phase 执行或 CommandBuffer Flush 中，若是则整批推迟到安全点重放；
  2. `InstanceData`：趁死亡类型尚有效时，把受影响的实体迁移到剥离死亡元素的新 Archetype，退役旧 Archetype，中和死亡类型的 SharedFragment，销毁对应 Sparse 池；
  3. `ProcessorSweep`：从 Phase 和 Observer 管线中移除属于卸载模块的 Processor；
  4. `TypeInvalidation`：隔离（Quarantine）`FElementBitSet` 和 `FMassSystemBitSet` 中已卸载类型的位图索引，防止地址复用造成类型错乱，并在模块重新加载时按分类一致性校验安全恢复原索引。

### 10.2 常用调试与性能分析工具

| 工具 / 控制台变量 | 头文件 | 用途 |
| :--- | :--- | :--- |
| `mass.debug.TrackRequirementsAccess 1` | `Mass/RequirementAccessDetector.h` | 为每种 Fragment 和 System 挂载读写检测器，运行期直接捕获未正确声明 `ReadWrite` 引发的并发冲突 |
| `mass.debug.DetectExternalFragmentAccess 1/2` | `Mass/FragmentAccessDetection.h` | 捕获在 Mass Processing 窗口期间从外部代码违规读写 Fragment 内存的行为（1=每调用栈打一次日志，2=触发 ensure）；调试工具可用 `FScopedSanctionedFragmentAccess` 豁免 |
| `FMassDebugger` & Mass Entity Debugger | `Mass/Debugger.h` | 查看所有 Archetype 数量、Chunk 内存与浪费比例、实体槽位统计、稀疏元素增删频率，并支持在命令推入处针对特定实体或类型设置调试断点 |
| `FMassTrace`（`MassChannel`） | `Mass/EntityTrace.h` | 向 Unreal Insights 输出 Phase 耗时、Query 遍历实体数、实体创建/迁移/销毁事件，支持同步时间轴供 RewindDebugger 回放 |

### 10.3 初学者常见错误清单

1. **在 Fragment 中存放 `FString` / `TArray` / `TMap`**：破坏连续内存布局和快速拷贝，应优先改用 `FName`、定长数组或句柄。
2. **用常规 `FMassTag` 表示高频开关的瞬态状态**：会引发实体反复在 Archetype 之间拷贝迁移，应改用 `FMassSparseTag` 或 `FMassSparseFragment`。
3. **在 Processor 遍历回调中直接调用 `EntityManager` 的同步增删接口**：会破坏当前迭代器的内存视图，必须改为通过 `Context.Defer()` 提交延迟命令。
4. **跨帧缓存 `FMassEntityView` 或 Chunk 内下标**：实体删除时的末尾交换（Swap-with-Last）会使旧下标指向其他实体，跨帧只应保存 `FMassEntityHandle` 或 `UE::Mass::FEntityCollection`。
5. **注册 `FMassSystem` 时忘记设置 `GameThreadOnly = false`**：默认值是 `true`，会导致依赖该系统的所有处理器退化到主线程串行执行；反之若系统本身非线程安全却设为 `false`，会造成并发竞争。
6. **把 `UE_DEFINE_MASS_SUBSYSTEM_WRAPPER` 写在头文件里**：会把 `MassCore` 符号依赖泄漏给所有包含该头文件的模块，必须写在 `.cpp` 中。
