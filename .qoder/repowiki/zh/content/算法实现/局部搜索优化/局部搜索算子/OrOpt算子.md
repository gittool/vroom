# OrOpt算子

<cite>
**本文档中引用的文件**  
- [or_opt.h](file://src/problems/cvrp/operators/or_opt.h)
- [or_opt.cpp](file://src/problems/cvrp/operators/or_opt.cpp)
- [vrptw/or_opt.h](file://src/problems/vrptw/operators/or_opt.h)
- [vrptw/or_opt.cpp](file://src/problems/vrptw/operators/or_opt.cpp)
- [relocate.h](file://src/problems/cvrp/operators/relocate.h)
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp)
- [vrptw/relocate.h](file://src/problems/vrptw/operators/relocate.h)
- [vrptw/relocate.cpp](file://src/problems/vrptw/operators/relocate.cpp)
- [raw_route.h](file://src/structures/vroom/raw_route.h)
- [tw_route.h](file://src/structures/vroom/tw_route.h)
- [input.h](file://src/structures/vroom/input/input.h)
- [solution_state.h](file://src/structures/vroom/solution_state.h)
</cite>

## 目录
1. [引言](#引言)
2. [OrOpt算子核心机制](#oropt算子核心机制)
3. [约束验证机制](#约束验证机制)
4. [成本预估与路径重构](#成本预估与路径重构)
5. [与Relocate算子的性能对比](#与relocate算子的性能对比)
6. [类结构与继承关系](#类结构与继承关系)
7. [应用场景与优化策略](#应用场景与优化策略)

## 引言
OrOpt算子是车辆路径优化问题（VRP）中用于局部搜索的关键操作符，专门用于对路径中的连续任务节点进行块移动优化。该算子能够将路径中连续的两个任务节点整体迁移到同路径或跨路径的其他位置，从而在保持路径可行性的同时探索更优解空间。OrOpt算子在容量约束、时间窗约束等复杂条件下表现出色，尤其适用于大规模路径调整场景。

**Section sources**
- [or_opt.h](file://src/problems/cvrp/operators/or_opt.h#L16-L52)
- [or_opt.cpp](file://src/problems/cvrp/operators/or_opt.cpp#L14-L155)

## OrOpt算子核心机制
OrOpt算子的核心机制是将源路径（s_route）中从指定排名（s_rank）开始的连续两个任务节点作为一个整体，插入到目标路径（t_route）的指定位置（t_rank）。该操作支持跨路径移动，且在插入过程中可选择是否反转被移动的边的方向，以获得更优的成本收益。

算子通过`apply`函数实现路径重构，具体操作包括：首先将源路径中指定位置的两个节点从原路径中移除，然后将其插入到目标路径的指定位置。在插入过程中，根据`reverse_s_edge`标志决定是否交换两个节点的顺序，从而探索不同的路径组合。

**Section sources**
- [or_opt.cpp](file://src/problems/cvrp/operators/or_opt.cpp#L130-L138)
- [vrptw/or_opt.cpp](file://src/problems/vrptw/operators/or_opt.cpp#L50-L82)

## 约束验证机制
OrOpt算子在执行移动操作前，必须验证操作后的路径是否满足所有约束条件，主要包括容量约束和时间窗约束。

### 容量约束验证
在CVRP（带容量约束的车辆路径问题）中，OrOpt算子通过`is_valid_addition_for_capacity`和`is_valid_addition_for_capacity_inclusion`等方法验证目标路径在插入移动块后是否仍满足容量限制。这些方法检查插入位置前后的负载峰值是否超出车辆容量，并确保移动块的交付量和取货量在目标路径的剩余容量范围内。

### 时间窗约束验证
在VRPTW（带时间窗的车辆路径问题）中，OrOpt算子继承并扩展了CVRP的验证机制。通过`is_valid_addition_for_tw`方法，算子验证移动块插入目标路径后，路径中所有任务的时间窗约束是否仍然满足。该验证考虑了移动块中任务的开始时间、服务时间、行驶时间以及前后任务的时间窗限制。

**Section sources**
- [or_opt.cpp](file://src/problems/cvrp/operators/or_opt.cpp#L88-L118)
- [vrptw/or_opt.cpp](file://src/problems/vrptw/operators/or_opt.cpp#L30-L48)
- [raw_route.h](file://src/structures/vroom/raw_route.h#L150-L180)
- [tw_route.h](file://src/structures/vroom/tw_route.h#L170-L200)

## 成本预估与路径重构
OrOpt算子通过`evaluate`函数（在代码中体现为`gain_upper_bound`和`compute_gain`方法）对长序列移动进行成本预估，通过`apply`函数高效重构路径节点序列。

### 成本预估算法
`gain_upper_bound`方法首先计算从源路径移除两个连续节点的成本变化（`s_gain`），然后计算将这两个节点插入目标路径的成本变化（`_normal_t_gain`和`_reversed_t_gain`）。该方法返回一个收益的上界值，用于快速筛选潜在的优化操作。

`compute_gain`方法在已知收益上界的基础上，结合约束验证结果，计算精确的收益值。该方法根据`is_normal_valid`和`is_reverse_valid`标志判断正向和反向插入的可行性，并选择收益最大的有效方案。

### 路径重构实现
`apply`方法通过标准的STL容器操作实现路径重构。在CVRP中，直接使用`vector::insert`和`vector::erase`方法完成节点的插入和删除。在VRPTW中，由于需要维护时间窗信息，`apply`方法调用`TWRoute`类的`replace`和`remove`方法，确保路径重构后所有时间相关属性的正确性。

**Section sources**
- [or_opt.cpp](file://src/problems/cvrp/operators/or_opt.cpp#L55-L129)
- [vrptw/or_opt.cpp](file://src/problems/vrptw/operators/or_opt.cpp#L50-L82)

## 与Relocate算子的性能对比
OrOpt算子与Relocate算子在大规模调整中表现出显著的性能差异。

### 操作粒度对比
Relocate算子每次仅移动单个任务节点，而OrOpt算子移动连续的两个节点。这种更大的操作粒度使OrOpt算子能够探索更复杂的路径重组，尤其在处理具有强顺序依赖的任务序列时，能更有效地打破局部最优。

### 搜索效率对比
由于OrOpt算子在一次操作中考虑了两个节点的移动，其搜索空间虽然增大，但通过预计算收益上界和分步验证机制，避免了对所有可能组合的穷举搜索。相比之下，Relocate算子虽然单次操作更快，但在解决复杂问题时可能需要更多次迭代才能达到相同优化水平。

### 优化效果对比
在实际应用中，OrOpt算子通常能产生更大的成本降低，尤其是在路径较长、任务密集的场景下。其块移动特性使其能够有效优化路径中的局部子序列，而Relocate算子则更适合微调单个任务的位置。

```mermaid
flowchart TD
A[Relocate算子] --> |单节点移动| B[操作粒度小]
A --> C[搜索速度快]
A --> D[优化效果有限]
E[OrOpt算子] --> |双节点块移动| F[操作粒度大]
E --> G[搜索效率高]
E --> H[优化效果显著]
I[大规模调整场景] --> J{选择策略}
J --> |追求快速收敛| A
J --> |追求深度优化| E
```

**Diagram sources**
- [relocate.h](file://src/problems/cvrp/operators/relocate.h#L16-L37)
- [or_opt.h](file://src/problems/cvrp/operators/or_opt.h#L16-L52)

**Section sources**
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L40-L91)
- [or_opt.cpp](file://src/problems/cvrp/operators/or_opt.cpp#L55-L129)

## 类结构与继承关系
OrOpt算子采用分层继承结构，实现了代码复用和功能扩展。

### CVRP层OrOpt
`vroom::cvrp::OrOpt`类继承自`ls::Operator`，实现了CVRP问题的基本块移动功能，包括容量约束验证和路径重构。

### VRPTW层OrOpt
`vroom::vrptw::OrOpt`类继承自`vroom::cvrp::OrOpt`，扩展了时间窗约束验证功能。通过重写`is_valid`和`apply`方法，将时间窗检查集成到移动验证过程中。

```mermaid
classDiagram
class ls : : Operator {
+OperatorName _name
+const Input& _input
+RawRoute& source
+RawRoute& target
+virtual void compute_gain() = 0
+virtual bool is_valid() = 0
+virtual void apply() = 0
}
class cvrp : : OrOpt {
-Eval _normal_t_gain
-Eval _reversed_t_gain
+bool reverse_s_edge
+const Amount edge_delivery
+void compute_gain() override
+bool is_valid() override
+void apply() override
}
class vrptw : : OrOpt {
-TWRoute& _tw_s_route
-TWRoute& _tw_t_route
+bool is_valid() override
+void apply() override
}
ls : : Operator <|-- cvrp : : OrOpt
cvrp : : OrOpt <|-- vrptw : : OrOpt
```

**Diagram sources**
- [or_opt.h](file://src/problems/cvrp/operators/or_opt.h#L16-L52)
- [vrptw/or_opt.h](file://src/problems/vrptw/operators/or_opt.h#L16-L39)

**Section sources**
- [or_opt.h](file://src/problems/cvrp/operators/or_opt.h#L16-L52)
- [vrptw/or_opt.h](file://src/problems/vrptw/operators/or_opt.h#L16-L39)

## 应用场景与优化策略
OrOpt算子适用于需要大规模路径重组的优化场景，特别是在以下情况下表现优异：

1. **路径长度较长**：当路径包含大量任务时，OrOpt算子的块移动特性能够有效优化局部子序列。
2. **任务密集分布**：在任务地理位置密集的区域，OrOpt算子能够发现更优的访问顺序。
3. **存在强顺序依赖**：当某些任务需要按特定顺序访问时，OrOpt算子能够保持这种顺序的同时优化整体路径。

优化策略建议：
- 在局部搜索的早期阶段，优先使用OrOpt算子进行大范围探索。
- 在搜索后期，结合Relocate等精细调整算子进行微调。
- 根据问题规模动态调整OrOpt算子的使用频率，平衡搜索广度和深度。

**Section sources**
- [or_opt.cpp](file://src/problems/cvrp/operators/or_opt.cpp#L1-L155)
- [vrptw/or_opt.cpp](file://src/problems/vrptw/operators/or_opt.cpp#L1-L82)