# Relocate算子

<cite>
**本文档中引用的文件**  
- [relocate.h](file://src/problems/cvrp/operators/relocate.h)
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp)
- [relocate.h](file://src/problems/vrptw/operators/relocate.h)
- [relocate.cpp](file://src/problems/vrptw/operators/relocate.cpp)
- [operator.h](file://src/algorithms/local_search/operator.h)
- [operator.cpp](file://src/algorithms/local_search/operator.cpp)
- [raw_route.h](file://src/structures/vroom/raw_route.h)
- [tw_route.h](file://src/structures/vroom/tw_route.h)
- [typedefs.h](file://src/structures/typedefs.h)
- [local_search.cpp](file://src/algorithms/local_search/local_search.cpp)
</cite>

## 目录
1. [引言](#引言)
2. [核心机制分析](#核心机制分析)
3. [约束验证机制](#约束验证机制)
4. [增量成本计算模型](#增量成本计算模型)
5. [路径结构更新逻辑](#路径结构更新逻辑)
6. [执行模式对比](#执行模式对比)
7. [解空间探索贡献](#解空间探索贡献)
8. [结论](#结论)

## 引言
Relocate算子是车辆路径问题（VRP）优化中的一种关键局部搜索操作，用于通过移动任务节点来改进当前解的质量。该算子能够将一个任务节点从一条路径中的某个位置移动到同一条或另一条路径中的不同位置，从而探索更优的解空间。在容量约束车辆路径问题（CVRP）和带时间窗的车辆路径问题（VRPTW）场景下，Relocate算子需要验证移动后车辆容量和时间窗约束的可行性，并通过增量方式计算成本变化以提高效率。

**本节不涉及具体源文件分析，因此无来源标注**

## 核心机制分析
Relocate算子的核心机制是将源路径（source route）中指定位置的任务节点移除，并将其插入目标路径（target route）的指定位置。该操作支持两种模式：intra-route（路径内重定位）和inter-route（路径间重定位）。在实现上，`Relocate`类继承自`ls::Operator`基类，定义了`compute_gain`、`is_valid`和`apply`等虚方法，确保所有局部搜索算子具有一致的接口。

在CVRP场景中，`cvrp::Relocate`直接继承自`ls::Operator`，而在VRPTW场景中，`vrptw::Relocate`进一步继承自`cvrp::Relocate`，以扩展时间窗约束的验证逻辑。构造函数中通过断言确保源车辆与目标车辆不同、源路径非空、索引有效以及目标车辆兼容该任务。

```mermaid
classDiagram
class ls : : Operator {
+OperatorName _name
+const Input& _input
+const utils : : SolutionState& _sol_state
+RawRoute& source
+std : : vector<Index>& s_route
+const Index s_vehicle
+const Index s_rank
+RawRoute& target
+std : : vector<Index>& t_route
+const Index t_vehicle
+const Index t_rank
+bool gain_computed
+Eval s_gain
+Eval t_gain
+Eval stored_gain
+virtual void compute_gain() = 0
+virtual bool is_valid() = 0
+virtual void apply() = 0
}
class cvrp : : Relocate {
+Relocate(...)
+void compute_gain() override
+bool is_valid() override
+void apply() override
}
class vrptw : : Relocate {
+TWRoute& _tw_s_route
+TWRoute& _tw_t_route
+Relocate(...)
+bool is_valid() override
+void apply() override
}
ls : : Operator <|-- cvrp : : Relocate
cvrp : : Relocate <|-- vrptw : : Relocate
```

**图示来源**  
- [operator.h](file://src/algorithms/local_search/operator.h#L18-L93)
- [relocate.h](file://src/problems/cvrp/operators/relocate.h#L16-L37)
- [relocate.h](file://src/problems/vrptw/operators/relocate.h#L16-L34)

**本节来源**  
- [relocate.h](file://src/problems/cvrp/operators/relocate.h#L16-L37)
- [relocate.h](file://src/problems/vrptw/operators/relocate.h#L16-L34)
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L14-L37)
- [relocate.cpp](file://src/problems/vrptw/operators/relocate.cpp#L13-L31)

## 约束验证机制
在执行Relocate操作前，必须验证移动后的解是否满足问题约束条件。对于CVRP问题，主要验证车辆容量约束；对于VRPTW问题，则还需验证时间窗约束。

在`cvrp::Relocate::is_valid`方法中，首先调用基类的`is_valid_for_source_range_bounds`和`is_valid_for_target_range_bounds`检查源路径和目标路径的成本范围是否有效，然后调用`target.is_valid_addition_for_capacity`验证目标路径在插入任务后的容量可行性。该方法利用预计算的`_delivery_margin`和`_pickup_margin`快速判断是否超出车辆容量限制。

在`vrptw::Relocate::is_valid`中，除了继承CVRP的容量验证外，还增加了时间窗约束的检查。通过调用`_tw_t_route.is_valid_addition_for_tw`验证在目标路径指定位置插入任务后时间窗的可行性，并通过`_tw_s_route.is_valid_removal`验证从源路径移除任务不会导致时间窗冲突。

```mermaid
flowchart TD
Start([开始验证]) --> CheckSourceBounds["检查源路径范围有效性<br/>is_valid_for_source_range_bounds"]
CheckSourceBounds --> CheckTargetBounds["检查目标路径范围有效性<br/>is_valid_for_target_range_bounds"]
CheckTargetBounds --> CheckCapacity["检查目标路径容量约束<br/>is_valid_addition_for_capacity"]
CheckCapacity --> CheckTW["检查目标路径时间窗约束<br/>is_valid_addition_for_tw"]
CheckTW --> CheckRemoval["检查源路径移除可行性<br/>is_valid_removal"]
CheckRemoval --> IsValid{是否全部通过?}
IsValid --> |是| Valid([有效])
IsValid --> |否| Invalid([无效])
```

**图示来源**  
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L40-L50)
- [relocate.cpp](file://src/problems/vrptw/operators/relocate.cpp#L33-L49)

**本节来源**  
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L40-L50)
- [relocate.cpp](file://src/problems/vrptw/operators/relocate.cpp#L33-L49)
- [raw_route.h](file://src/structures/vroom/raw_route.h#L150-L170)
- [tw_route.h](file://src/structures/vroom/tw_route.h#L170-L200)

## 增量成本计算模型
Relocate算子通过增量方式计算移动操作带来的成本变化，避免重新计算整个路径的成本，从而显著提升性能。`compute_gain`方法是增量成本计算的核心，它分别计算源路径和目标路径的成本变化，并求和得到总收益。

在`cvrp::Relocate::compute_gain`中，源路径的成本变化`s_gain`直接从预计算的`_sol_state.node_gains[s_vehicle][s_rank]`获取，该值表示移除指定位置任务的成本节省。如果源路径在移除任务后变为空，则还需加上车辆的固定成本节省。目标路径的成本变化`t_gain`通过调用`utils::addition_cost`计算在指定位置插入任务的额外成本，并取负值表示成本增加。最终的总收益`stored_gain`为两者之和。

```mermaid
flowchart LR
subgraph 源路径成本变化
A["s_gain = _sol_state.node_gains[s_vehicle][s_rank]"]
B["若 s_route.size() == 1<br/>则 s_gain += 固定成本"]
end
subgraph 目标路径成本变化
C["t_gain = -addition_cost(...)"]
D["若 t_route.empty()<br/>则 t_gain -= 固定成本"]
end
A --> E["stored_gain = s_gain + t_gain"]
B --> E
C --> E
D --> E
```

**图示来源**  
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L39-L57)

**本节来源**  
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L39-L57)
- [operator.cpp](file://src/algorithms/local_search/operator.cpp#L15-L25)
- [helpers.cpp](file://src/utils/helpers.cpp#L100-L120)

## 路径结构更新逻辑
当Relocate操作被确认有效并决定应用时，`apply`方法负责实际修改路径结构。该方法需要高效地更新源路径和目标路径的任务序列，并触发相关状态的重新计算。

在`cvrp::Relocate::apply`中，首先记录要移动的任务索引`relocate_job_rank`，然后使用`std::vector::erase`从源路径中移除该任务，再使用`std::vector::insert`将其插入目标路径的指定位置。最后调用`source.update_amounts`和`target.update_amounts`更新两条路径的载荷状态，包括前向/后向提送货量、峰值负载等。

在`vrptw::Relocate::apply`中，由于涉及时间窗约束，直接操作`TWRoute`对象的`remove`和`add`方法，这些方法会自动维护时间窗相关的最早/最晚时间、动作时间、休息点等状态信息。

```mermaid
sequenceDiagram
participant Operator as Relocate算子
participant Source as 源路径
participant Target as 目标路径
Operator->>Source : 获取要移动的任务索引
Operator->>Source : erase(源位置)
Operator->>Target : insert(目标位置, 任务索引)
Operator->>Source : update_amounts()
Operator->>Target : update_amounts()
Note over Operator,Target : 路径结构已更新
```

**图示来源**  
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L59-L67)
- [relocate.cpp](file://src/problems/vrptw/operators/relocate.cpp#L41-L47)

**本节来源**  
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L59-L67)
- [relocate.cpp](file://src/problems/vrptw/operators/relocate.cpp#L41-L47)
- [raw_route.h](file://src/structures/vroom/raw_route.h#L200-L220)
- [tw_route.h](file://src/structures/vroom/tw_route.h#L200-L220)

## 执行模式对比
Relocate算子支持两种执行模式：intra-route（路径内重定位）和inter-route（路径间重定位）。这两种模式在实现上通过相同的接口进行调用，但在实际效果和应用场景上有所不同。

| 特性 | intra-route模式 | inter-route模式 |
|------|----------------|-----------------|
| **源车辆与目标车辆** | 相同 | 不同 |
| **主要优化目标** | 路径内部顺序优化 | 车辆间任务重新分配 |
| **约束验证重点** | 时间窗连续性 | 容量与时间窗双重约束 |
| **成本变化计算** | 仅目标路径变化 | 源路径和目标路径均变化 |
| **适用场景** | 路径内任务顺序不佳 | 车辆负载不均衡 |

在代码实现中，当`s_vehicle == t_vehicle`时为intra-route模式，否则为inter-route模式。`local_search.cpp`中的`run_ls_step`方法会遍历所有可能的车辆对组合，生成相应的Relocate操作实例，并评估其收益。

**本节来源**  
- [local_search.cpp](file://src/algorithms/local_search/local_search.cpp#L355-L912)
- [relocate.cpp](file://src/problems/cvrp/operators/relocate.cpp#L14-L37)
- [relocate.cpp](file://src/problems/vrptw/operators/relocate.cpp#L13-L31)

## 解空间探索贡献
Relocate算子在解空间探索中扮演着重要角色，它通过简单的单任务移动操作，能够有效跳出局部最优解，向更优解收敛。相比于交换（Swap）或两两交换（2-opt）等操作，Relocate具有更大的搜索灵活性，因为它不仅改变了任务顺序，还可能改变了任务所属的车辆。

在局部搜索框架中，Relocate与其他算子（如CrossExchange、OrOpt等）协同工作，构成完整的邻域搜索策略。通过`addition_candidates`和`update_candidates`方法，系统可以精确知道哪些路径在操作后需要重新评估，从而实现高效的增量更新。

此外，Relocate算子的设计体现了良好的继承与扩展性：基础的CVRP版本提供核心功能，而VRPTW版本在此基础上添加时间窗约束，这种分层设计使得算法易于维护和扩展。

**本节来源**  
- [local_search.cpp](file://src/algorithms/local_search/local_search.cpp#L355-L912)
- [relocate.h](file://src/problems/cvrp/operators/relocate.h#L34-L36)
- [relocate.h](file://src/problems/cvrp/operators/relocate.h#L36-L36)

## 结论
Relocate算子是一种高效且灵活的局部搜索操作，通过将任务节点从一条路径移动到另一条路径来优化车辆路径问题的解。其核心优势在于增量成本计算和约束验证机制，能够在保证解可行性的前提下快速评估大量潜在移动操作。在CVRP和VRPTW场景下，该算子分别通过容量约束和时间窗约束的验证确保解的有效性。通过对intra-route和inter-route两种模式的支持，Relocate算子能够全面探索解空间，为求解器找到更优解提供了有力支持。

**本节不涉及具体源文件分析，因此无来源标注**