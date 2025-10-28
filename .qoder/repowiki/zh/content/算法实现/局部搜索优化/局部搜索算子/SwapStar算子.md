# SwapStar算子

<cite>
**本文档中引用的文件**   
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h)
- [swap_star.cpp](file://src/problems/cvrp/operators/swap_star.cpp)
- [swap_star.cpp](file://src/problems/vrptw/operators/swap_star.cpp)
</cite>

## 目录
1. [简介](#简介)
2. [核心组件](#核心组件)
3. [候选节点选择策略](#候选节点选择策略)
4. [交换可行性评估流程](#交换可行性评估流程)
5. [全局成本变化计算](#全局成本变化计算)
6. [多路径状态更新机制](#多路径状态更新机制)
7. [复杂场景优化效果](#复杂场景优化效果)

## 简介
SwapStar算子是一种用于车辆路径优化的局部搜索算子，旨在通过在多条车辆路径之间交换任务节点来实现负载均衡。该算子通过评估全局成本变化，选择最优的交换方案，并原子性地更新多路径状态，从而提高整体解决方案的质量。

## 核心组件

SwapStar算子的核心组件包括候选节点选择策略、交换可行性评估流程、全局成本变化计算和多路径状态更新机制。这些组件协同工作，确保在复杂的车辆路径问题中实现高效的优化。

**本文档中引用的文件**   
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h)
- [swap_star.cpp](file://src/problems/cvrp/operators/swap_star.cpp)
- [swap_star.cpp](file://src/problems/vrptw/operators/swap_star.cpp)

## 候选节点选择策略

SwapStar算子利用`swap_star_utils.h`中的辅助函数`compute_best_swap_star_choice`来确定最佳的交换选择。该函数通过预处理阶段和搜索阶段来找到最优的交换方案。预处理阶段计算目标路径中每个位置的前三个最佳插入位置，搜索阶段则遍历所有可能的交换组合，评估其成本变化。

```mermaid
flowchart TD
A[开始] --> B[预处理阶段]
B --> C[计算目标路径中的最佳插入位置]
C --> D[搜索阶段]
D --> E[遍历所有可能的交换组合]
E --> F[评估成本变化]
F --> G[选择最优交换方案]
G --> H[结束]
```

**图表来源**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L172-L486)

## 交换可行性评估流程

在确定候选节点后，SwapStar算子需要评估交换的可行性。这包括检查容量约束、时间窗口约束和车辆兼容性。`valid_choice_for_insertion_ranks`函数用于验证插入位置的有效性，确保交换后的路径仍然满足所有约束条件。

```mermaid
flowchart TD
A[开始] --> B[检查容量约束]
B --> C[检查时间窗口约束]
C --> D[检查车辆兼容性]
D --> E[验证插入位置有效性]
E --> F[确定交换可行性]
F --> G[结束]
```

**图表来源**
- [swap_star_utils.h](file://src/algorithms/local_search/swap_star_utils.h#L57-L129)

## 全局成本变化计算

`evaluate`方法通过综合计算全局成本变化来评估交换方案的优劣。该方法考虑了源路径和目标路径的成本变化，以及由于交换引起的额外成本。通过比较不同交换方案的成本变化，选择最优的方案进行应用。

```mermaid
flowchart TD
A[开始] --> B[计算源路径成本变化]
B --> C[计算目标路径成本变化]
C --> D[计算额外成本]
D --> E[综合成本变化]
E --> F[选择最优方案]
F --> G[结束]
```

**图表来源**
- [swap_star.cpp](file://src/problems/cvrp/operators/swap_star.cpp#L37-L49)

## 多路径状态更新机制

`apply`方法负责原子性地更新多路径状态。该方法首先计算插入范围，然后在源路径和目标路径中进行相应的更新。通过`replace`方法，确保路径更新的原子性和一致性。

```mermaid
flowchart TD
A[开始] --> B[计算插入范围]
B --> C[更新源路径]
C --> D[更新目标路径]
D --> E[确保原子性]
E --> F[结束]
```

**图表来源**
- [swap_star.cpp](file://src/problems/vrptw/operators/swap_star.cpp#L47-L71)

## 复杂场景优化效果

SwapStar算子在MDHVRPTW等复杂场景下表现出色。通过多路径协同优化，能够有效平衡各车辆的负载，减少总行驶距离和时间。实验结果表明，该算子在处理大规模、多约束的车辆路径问题时，能够显著提升解决方案的质量。

```mermaid
flowchart TD
A[开始] --> B[应用SwapStar算子]
B --> C[平衡负载]
C --> D[减少行驶距离]
D --> E[减少行驶时间]
E --> F[提升解决方案质量]
F --> G[结束]
```

**图表来源**
- [swap_star.cpp](file://src/problems/cvrp/operators/swap_star.cpp#L37-L49)
- [swap_star.cpp](file://src/problems/vrptw/operators/swap_star.cpp#L47-L71)