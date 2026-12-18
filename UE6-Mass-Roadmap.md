## 先说结论：Mass 哪些部分值得学？

这次查阅 UE6 源码有一个很有价值的发现：Epic 已经在各模块的 `README.md` 中明确标注了模块成熟度。

| 模块                | 源码标注                                           | 学习优先级 |
| ------------------- | -------------------------------------------------- | ---------- |
| MassCore            | Production                                         | ⭐⭐⭐⭐⭐ |
| MassEntity          | Production                                         | ⭐⭐⭐⭐⭐ |
| MassSignals         | Production                                         | ⭐⭐⭐⭐⭐ |
| MassEntityDebugger  | Production                                         | ⭐⭐⭐⭐⭐ |
| MassSpawner         | Experimental，但明确注明 Trait/Template API 已成熟 | ⭐⭐⭐⭐   |
| MassSimulation      | Experimental                                       | ⭐⭐⭐⭐   |
| MassMovement        | Experimental                                       | ⭐⭐⭐⭐   |
| MassLOD             | Experimental                                       | ⭐⭐⭐     |
| MassRepresentation  | Experimental                                       | ⭐⭐⭐     |
| MassActors          | Experimental                                       | ⭐⭐⭐     |
| MassEngine          | Experimental                                       | ⭐⭐       |
| MassAI / MassCrowd  | Experimental                                       | ⭐⭐       |
| MassIrisReplication | Experimental                                       | ⭐         |
| MassCharacters      | Experimental                                       | ⭐         |
