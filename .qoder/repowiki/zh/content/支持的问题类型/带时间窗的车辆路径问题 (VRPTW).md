# 带时间窗的车辆路径问题 (VRPTW)

<cite>
**本文档引用文件**  
- [vrptw.h](file://src/problems/vrptw/vrptw.h)
- [vrptw.cpp](file://src/problems/vrptw/vrptw.cpp)
- [time_window.h](file://src/structures/vroom/time_window.h)
- [step.h](file://src/structures/vroom/solution/step.h)
- [input_parser.cpp](file://src/utils/input_parser.cpp)
- [vrp.h](file://src/problems/vrp.h)
- [input.h](file://src/structures/vroom/input/input.h)
</cite>

## 目录
1. [引言](#引言)
2. [业务需求与时间窗约束](#业务需求与时间窗约束)
3. [VRPTW类结构与继承关系](#vrptw类结构与继承关系)
4. [求解参数策略](#求解参数策略)
5. [输入JSON结构分析](#输入json结构分析)
6. [时间窗约束验证机制](#时间窗约束验证机制)
7. [输出结果与时间字段解析](#输出结果与时间字段解析)
8. [示例分析](#示例分析)

## 引言
带时间窗的车辆路径问题（Vehicle Routing Problem with Time Windows, VRPTW）是车辆路径问题（VRP）的一个重要扩展，广泛应用于物流配送、快递服务、外卖配送等场景。该问题要求在满足车辆容量、路径成本等传统约束的同时，确保每个客户任务在指定的时间窗口内完成服务。本文档基于VROOM开源项目中的`vrptw.h`及相关源码，深入解析VRPTW的实现机制、数据结构和求解逻辑。

**Section sources**
- [vrptw.h](file://src/problems/vrptw/vrptw.h#L1-L35)
- [vrp.h](file://src/problems/vrp.h#L1-L282)

## 业务需求与时间窗约束
在现实世界的配送业务中，客户通常对服务时间有明确要求。例如，超市要求在上午8点至10点之间收货，医院要求药品在下午2点前送达。这些要求构成了“时间窗”（Time Window）约束。VRPTW的核心业务需求是：
- **准时送达**：车辆必须在客户指定的时间窗内到达并开始服务。
- **避免过早到达**：如果车辆过早到达，可能需要等待，这会增加总行程时间。
- **避免迟到**：如果车辆在时间窗结束后才到达，则被视为违反约束，可能导致客户投诉或罚款。

在VROOM中，时间窗约束是通过`TimeWindow`结构体来建模的，它定义了服务可以开始的最早时间和必须完成的最晚时间。

**Section sources**
- [time_window.h](file://src/structures/vroom/time_window.h#L1-L37)

## VRPTW类结构与继承关系
`VRPTW`类是VROOM求解器中专门用于处理带时间窗问题的核心类。它通过继承`VRP`基类来复用通用的车辆路径问题求解框架，并针对时间窗特性进行特化。

```mermaid
classDiagram
class VRP {
+solve(...) Solution
}
class VRPTW {
-homogeneous_parameters
-heterogeneous_parameters
+VRPTW(Input)
+solve(...) Solution
}
class TWRoute {
<<class>>
}
VRPTW --> VRP : "继承"
VRPTW ..> TWRoute : "使用"
```

**Diagram sources**
- [vrptw.h](file://src/problems/vrptw/vrptw.h#L16-L30)
- [vrp.h](file://src/problems/vrp.h#L179-L277)

### 继承与特化
- **继承自VRP**：`VRPTW`类继承自抽象基类`VRP`，这意味着它必须实现`solve`虚函数。`VRP`类提供了求解的通用流程，包括启发式初始化和局部搜索。
- **构造函数**：`VRPTW(const Input& input)`构造函数接收一个包含所有任务和车辆信息的`Input`对象，并将其传递给父类`VRP`进行初始化。
- **求解函数重写**：`VRPTW`重写了`solve`方法，以提供针对时间窗问题的特定求解逻辑。

**Section sources**
- [vrptw.h](file://src/problems/vrptw/vrptw.h#L24-L29)
- [vrptw.cpp](file://src/problems/vrptw/vrptw.cpp#L139-L157)

## 求解参数策略
为了适应不同规模和复杂度的VRPTW实例，VROOM定义了两组启发式参数集，分别用于同质和异质场景。

### homogeneous_parameters
当所有车辆具有相同的属性（如速度、成本）时，系统使用`homogeneous_parameters`。这组参数包含一系列`HeuristicParameters`对象，每个对象定义了：
- **启发式类型**（HEURISTIC::BASIC）：使用基本的贪心或后悔值启发式。
- **初始排序策略**（INIT::HIGHER_AMOUNT, INIT::EARLIEST_DEADLINE, INIT::FURTHEST）：决定任务的初始处理顺序。
- **后悔系数**（regret_coeff）：一个浮点数，用于调节在分配任务时考虑未来机会成本的程度。

### heterogeneous_parameters
当车辆属性不同时（例如，不同车型、不同成本），系统使用`heterogeneous_parameters`。这组参数同样包含多个`HeuristicParameters`，但其启发式类型为`HEURISTIC::DYNAMIC`，表示在求解过程中会动态选择最合适的车辆。

**Section sources**
- [vrptw.h](file://src/problems/vrptw/vrptw.h#L18-L19)
- [vrptw.cpp](file://src/problems/vrptw/vrptw.cpp#L38-L137)

## 输入JSON结构分析
用户通过JSON格式的输入向VROOM提交VRPTW问题。时间窗信息是其中的关键部分。

### time_window字段结构
在JSON输入中，时间窗通过`time_window`或`time_windows`字段定义：
- **单个时间窗**：使用`"time_window": [start, end]`，其中`start`是服务可开始的最早时间（Unix时间戳或相对时间），`end`是最晚完成时间。
- **多个时间窗**：使用`"time_windows": [[start1, end1], [start2, end2], ...]`，表示一个任务可以在多个非连续的时间段内完成。
- **服务时长**：通过`"service"`字段定义，表示在该地点完成服务所需的时间。

### 输入解析
`input_parser.cpp`文件中的`get_time_window`和`get_time_windows`函数负责将JSON中的时间窗数组解析为C++中的`TimeWindow`对象。如果任务未指定时间窗，则会创建一个默认的、无约束的时间窗。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L580-L600)
- [time_window.h](file://src/structures/vroom/time_window.h#L15-L25)

## 时间窗约束验证机制
求解器在路径规划过程中，会同步验证时间窗约束，确保生成的解是可行的。

### 路径计算与时间推进
对于每条路径（`TWRoute`），求解器会模拟车辆的行驶过程，计算每个任务点的到达时间（`arrival`）、服务开始时间、服务结束时间和离开时间（`departure`）。
- **到达时间**：由前一个任务点的离开时间加上行驶时间决定。
- **服务开始时间**：取到达时间和时间窗开始时间的最大值（即，如果早到则等待）。
- **服务结束时间**：服务开始时间加上服务时长。
- **离开时间**：等于服务结束时间。

### 约束检查
在计算过程中，系统会检查：
- **是否迟到**：如果`arrival` > `time_window.end`，则违反了时间窗约束。
- **等待时间**：如果`arrival` < `time_window.start`，则`waiting_time = time_window.start - arrival`。

这些计算和检查在局部搜索（Local Search）操作中被频繁调用，以确保任何路径调整都不会导致新的约束违反。

**Section sources**
- [vrptw.cpp](file://src/problems/vrptw/vrptw.cpp#L142-L157)
- [step.h](file://src/structures/vroom/solution/step.h#L35-L50)

## 输出结果与时间字段解析
求解成功后，VROOM会返回一个包含详细路径信息的JSON结果。与时间相关的字段是理解解的关键。

### 核心时间字段
在输出的`steps`数组中，每个步骤（`Step`）都包含以下时间相关字段：
- **arrival**：车辆到达该点的绝对时间。
- **departure**：车辆离开该点的绝对时间，可通过`departure()`方法计算得出。
- **waiting_time**：车辆在该点等待服务开始的时间。
- **service**：在该点执行服务的时长。

### 语义解释
- **arrival ≤ departure**：这是基本的时间逻辑。
- **departure = arrival + waiting_time + service**：离开时间等于到达时间加上等待时间和服务时长。
- **arrival ≥ time_window.start**：车辆不会在时间窗开始前开始服务（但可以提前到达并等待）。
- **departure ≤ time_window.end**：服务必须在时间窗结束前完成。

**Section sources**
- [step.h](file://src/structures/vroom/solution/step.h#L25-L35)

## 示例分析
考虑一个包含两个客户的配送任务：
```json
{
  "vehicles": [{"id": 1, "start": [0,0], "end": [0,0]}],
  "jobs": [
    {"id": 1, "location": [1,1], "service": 10, "time_window": [60, 120]},
    {"id": 2, "location": [2,2], "service": 15, "time_window": [100, 180]}
  ]
}
```
假设从起点到客户1的行驶时间为50秒，客户1到客户2为30秒。
- **客户1**：到达时间 = 50。由于50 < 60，车辆需等待10秒。服务从60开始，10秒后结束。离开时间 = 60 + 10 = 70。
- **客户2**：到达时间 = 70 + 30 = 100。正好在时间窗[100, 180]的开始时间到达，无需等待。服务从100开始，15秒后结束。离开时间 = 100 + 15 = 115。

输出中，客户1的步骤将显示`arrival: 50, service: 10, waiting_time: 10, departure: 70`，客户2的步骤将显示`arrival: 100, service: 15, waiting_time: 0, departure: 115`。这表明求解器成功地规划了一条满足所有时间窗约束的路径。

**Section sources**
- [step.h](file://src/structures/vroom/solution/step.h#L1-L50)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L1-L690)