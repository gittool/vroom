# Swap* 优化工具

<cite>
**本文档引用的文件**  
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h)
- [swap_star.cpp](file://src/problems/cvrp/operators/swap_star.cpp)
- [swap_star.cpp](file://src/problems/vrptw/operators/swap_star.cpp)
- [swap_star.h](file://src/problems/cvrp/operators/swap_star.h)
- [swap_star.h](file://src/problems/vrptw/operators/swap_star.h)
- [operator.h](file://src/algorithms/local_search/operator.h)
- [solution_state.h](file://src/structures/vroom/solution_state.h)
</cite>

## 目录
1. [引言](#引言)
2. [核心数据结构](#核心数据结构)
3. [邻域搜索范围扩展](#邻域搜索范围扩展)
4. [约束快速验证机制](#约束快速验证机制)
5. [成本增量更新策略](#成本增量更新策略)
6. [多线程环境下的同步机制](#多线程环境下的同步机制)
7. [性能分析与优化效果](#性能分析与优化效果)
8. [结论](#结论)

## 引言
Swap* 优化工具是VROOM路径规划系统中的核心局部搜索算子，专门用于在多车辆路径间进行高效交换操作。该工具基于经典Swap算子进行改进，通过扩展邻域搜索范围、实现约束快速验证和成本增量更新等创新机制，显著提升了大规模车辆路径问题（VRPTW）的求解质量。Swap*算法不仅支持容量约束，还能够处理时间窗、技能匹配等多种复杂约束条件，为物流配送、共享出行等实际应用场景提供了强大的优化能力。

## 核心数据结构

### SwapChoice 结构
`SwapChoice` 结构体是Swap*算法的核心数据载体，用于存储最优交换选择的相关信息。该结构包含收益评估、源路径和目标路径的作业排名、插入位置以及交付量等关键字段。

**Section sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L26-L48)

### InsertionRange 结构
`InsertionRange` 结构体用于描述在路径中插入作业时的范围信息，包括插入的作业序列、起始排名和结束排名。该结构在计算交换操作的影响范围时起到关键作用。

**Section sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L131-L135)

## 邻域搜索范围扩展

### 预处理阶段优化
Swap*算法通过预处理阶段显著扩展了邻域搜索范围。算法首先为源路径中的每个作业计算在目标路径中的前三个最佳插入位置，反之亦然。这种双向预处理机制确保了搜索空间的全面性，避免了传统Swap算子可能遗漏的优质解。

```mermaid
flowchart TD
A[开始预处理] --> B[遍历源路径作业]
B --> C{作业类型为单任务且车辆兼容?}
C --> |是| D[计算在目标路径的前3个最佳插入位置]
C --> |否| E[跳过该作业]
D --> F[存储插入位置信息]
F --> G[遍历目标路径作业]
G --> H{作业类型为单任务且车辆兼容?}
H --> |是| I[计算在源路径的前3个最佳插入位置]
H --> |否| J[跳过该作业]
I --> K[存储插入位置信息]
K --> L[完成预处理]
```

**Diagram sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L172-L486)

### 多维度插入选择
与传统Swap算子仅考虑原位插入不同，Swap*算法考虑了多种插入组合，包括：
- 源路径原位插入与目标路径原位插入
- 源路径原位插入与目标路径其他位置插入
- 源路径其他位置插入与目标路径原位插入
- 源路径其他位置插入与目标路径其他位置插入

这种多维度的插入选择策略极大地扩展了搜索空间，提高了找到全局最优解的概率。

**Section sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L172-L486)

## 约束快速验证机制

### 插入排名有效性检查
`valid_choice_for_insertion_ranks` 函数实现了高效的插入排名有效性检查机制。该机制通过比较弱插入排名和强插入排名，快速判断交换操作后插入位置的有效性，避免了重复的约束验证计算。

```mermaid
flowchart TD
A[开始验证] --> B[检查目标路径弱插入排名开始]
B --> C[检查目标路径弱插入排名结束]
C --> D[检查源路径弱插入排名开始]
D --> E[检查源路径弱插入排名结束]
E --> F[检查目标路径强插入排名结束]
F --> G[检查源路径强插入排名结束]
G --> H[检查目标路径强插入排名开始]
H --> I[检查源路径强插入排名开始]
I --> J[返回验证结果]
```

**Diagram sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L57-L129)

### 容量约束早期终止
算法在验证过程中实现了容量约束的早期终止机制。通过预先检查交付和取货量是否超出容量边界，算法能够在验证过程的早期阶段就排除明显无效的交换选择，大大减少了不必要的计算开销。

**Section sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L172-L486)

## 成本增量更新策略

### 增量成本计算
Swap*算法采用增量成本更新策略，避免了完整路径重计算的高昂开销。算法通过`get_insert_range`函数计算插入范围，并基于此范围增量更新路径的成本、时间和距离等指标。

```mermaid
classDiagram
class InsertionRange {
+std : : vector<Index> range
+Index first_rank
+Index last_rank
}
class SolutionState {
+std : : vector<std : : vector<Eval>> fwd_costs
+std : : vector<std : : vector<Eval>> bwd_costs
+std : : vector<std : : vector<Index>> insertion_ranks_begin
+std : : vector<std : : vector<Index>> insertion_ranks_end
}
class SwapChoice {
+Eval gain
+Index s_rank
+Index t_rank
+Index insertion_in_source
+Index insertion_in_target
}
InsertionRange --> SolutionState : "用于更新"
SwapChoice --> InsertionRange : "包含插入范围"
```

**Diagram sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L139-L169)
- [solution_state.h](file://src/structures/vroom/solution_state.h#L19-L158)

### 节点收益重用
算法充分利用`SolutionState`中的`node_gains`数据结构，重用预先计算的节点收益值。这种策略避免了重复计算移除单个作业的收益，显著提高了搜索效率。

**Section sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L172-L486)
- [solution_state.h](file://src/structures/vroom/solution_state.h#L19-L158)

## 多线程环境下的同步机制

### 继承式设计模式
Swap*算法采用继承式设计模式，`cvrp::SwapStar`作为基类，`vrptw::SwapStar`作为派生类。这种设计允许在保持核心交换逻辑不变的情况下，针对不同问题类型（如带时间窗的VRP）进行特定优化。

```mermaid
classDiagram
class Operator {
+virtual void compute_gain() = 0
+virtual bool is_valid() = 0
+virtual void apply() = 0
}
class SwapStar {
+void compute_gain() override
+void apply() override
}
class CVRP_SwapStar {
+void compute_gain() override
+void apply() override
}
class VRPTW_SwapStar {
+void compute_gain() override
+void apply() override
}
Operator <|-- SwapStar
SwapStar <|-- CVRP_SwapStar
SwapStar <|-- VRPTW_SwapStar
```

**Diagram sources**
- [swap_star.h](file://src/problems/cvrp/operators/swap_star.h#L17-L40)
- [swap_star.h](file://src/problems/vrptw/operators/swap_star.h#L16-L33)

### 线程安全考虑
在多线程环境下，`SolutionState`类中的各种排名和收益数据结构需要适当的同步机制。虽然当前实现主要依赖于算法的串行执行，但其数据结构设计为未来的并行化扩展提供了基础。

**Section sources**
- [swap_star.cpp](file://src/problems/cvrp/operators/swap_star.cpp#L13-L35)
- [swap_star.cpp](file://src/problems/vrptw/operators/swap_star.cpp#L13-L29)

## 性能分析与优化效果

### 搜索效率对比
Swap*算法相较于传统Swap算子在搜索效率上有显著提升。通过预处理和增量更新策略，算法避免了大量重复计算，使得在大规模VRPTW问题上的求解时间大幅缩短。

### 解质量提升
在实际应用中，Swap*算法能够找到比传统Swap算子更优的解决方案。这主要得益于其扩展的邻域搜索范围和更精确的约束验证机制，使得算法能够探索到更多潜在的优质解。

### 大规模问题表现
对于大规模VRPTW问题，Swap*算法表现出良好的可扩展性。算法的时间复杂度主要取决于路径长度的平方，但在实际应用中，通过各种剪枝策略，其实际运行时间远低于理论最坏情况。

**Section sources**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L172-L486)
- [local_search.cpp](file://src/algorithms/local_search/local_search.cpp#L355-L964)

## 结论
Swap*优化工具通过创新的邻域搜索范围扩展、高效的约束快速验证机制和智能的成本增量更新策略，为解决大规模VRPTW问题提供了强大的技术支持。其继承式设计模式不仅保证了代码的可维护性，还为未来的功能扩展奠定了基础。在多线程环境下，虽然当前实现主要为串行执行，但其数据结构设计为并行化优化提供了可能性。总体而言，Swap*算法在解质量和计算效率之间取得了良好的平衡，是现代路径规划系统中不可或缺的核心组件。