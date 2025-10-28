# ETA验证功能

<cite>
**本文档引用的文件**
- [check.h](file://src/algorithms/validation/check.h)
- [choose_ETA.h](file://src/algorithms/validation/choose_ETA.h)
- [check.cpp](file://src/algorithms/validation/check.cpp)
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp)
- [input.h](file://src/structures/vroom/input/input.h)
- [solution.h](file://src/structures/vroom/solution/solution.h)
- [route.h](file://src/structures/vroom/solution/route.h)
- [vehicle.h](file://src/structures/vroom/vehicle.h)
- [job.h](file://src/structures/vroom/job.h)
- [time_window.h](file://src/structures/vroom/time_window.h)
- [step.h](file://src/structures/vroom/solution/step.h)
- [violations.h](file://src/structures/vroom/solution/violations.h)
- [location.h](file://src/structures/vroom/location.h)
- [vehicle_step.h](file://src/structures/vroom/input/vehicle_step.h)
- [break.h](file://src/structures/vroom/break.h)
- [amount.h](file://src/structures/vroom/amount.h)
</cite>

## 目录
1. [简介](#简介)
2. [核心组件](#核心组件)
3. [架构概述](#架构概述)
4. [详细组件分析](#详细组件分析)
5. [依赖分析](#依赖分析)
6. [性能考虑](#性能考虑)
7. [故障排除指南](#故障排除指南)
8. [结论](#结论)

## 简介
ETA验证功能是VROOM项目中的关键组件，用于验证自定义路线的时间可行性。该功能通过`--c,choose-eta`参数启用，能够评估时间窗、服务时间和车辆容量等约束条件。本技术文档深入解释了该功能的技术实现和使用场景，包括验证算法的工作原理、实际用例、输入数据格式要求、输出报告结构以及大规模验证任务中的性能优化策略。

## 核心组件

`--c,choose-eta`功能的核心由两个主要组件构成：`check_and_set_ETA`函数和`choose_ETA`函数。`check_and_set_ETA`函数负责整体验证流程的协调和多线程处理，而`choose_ETA`函数则专注于单个车辆路线的详细时间可行性分析。这两个函数共同工作，确保自定义路线在时间窗、服务时间和车辆容量等约束下的可行性。

**核心组件来源**
- [check.h](file://src/algorithms/validation/check.h#L1-L27)
- [choose_ETA.h](file://src/algorithms/validation/choose_ETA.h#L1-L24)
- [check.cpp](file://src/algorithms/validation/check.cpp#L1-L111)
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp#L1-L799)

## 架构概述

```mermaid
graph TD
A[输入数据] --> B[check_and_set_ETA]
B --> C[多线程分发]
C --> D[choose_ETA]
D --> E[时间窗验证]
D --> F[服务时间验证]
D --> G[车辆容量验证]
E --> H[GLPK求解器]
F --> H
G --> H
H --> I[输出结果]
I --> J[路线]
I --> K[未分配任务]
I --> L[违反情况]
```

**图表来源**
- [check.cpp](file://src/algorithms/validation/check.cpp#L1-L111)
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp#L1-L799)

## 详细组件分析

### check_and_set_ETA函数分析

`check_and_set_ETA`函数是ETA验证功能的入口点，负责协调整个验证过程。该函数接收输入数据、线程数和路线排名到车辆排名的映射作为参数。它首先确定需要处理的车辆数量，并将工作分配给多个线程。每个线程调用`choose_ETA`函数来处理分配给它的车辆路线。最后，函数收集所有线程的结果，生成最终的解决方案。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Check as "check_and_set_ETA"
participant Choose as "choose_ETA"
participant GLPK as "GLPK求解器"
Client->>Check : 调用check_and_set_ETA
Check->>Check : 计算车辆数量
Check->>Check : 分配工作到线程
loop 每个线程
Check->>Choose : 调用choose_ETA
Choose->>GLPK : 设置MIP问题
GLPK-->>Choose : 返回解决方案
Choose-->>Check : 返回路线
end
Check->>Check : 收集结果
Check-->>Client : 返回最终解决方案
```

**图表来源**
- [check.cpp](file://src/algorithms/validation/check.cpp#L1-L111)

**组件来源**
- [check.cpp](file://src/algorithms/validation/check.cpp#L1-L111)

### choose_ETA函数分析

`choose_ETA`函数是ETA验证功能的核心，负责单个车辆路线的详细时间可行性分析。该函数使用混合整数规划（MIP）方法来确定最优的到达时间，同时最小化时间窗违反情况。函数首先收集路线中所有任务的时间窗信息，然后设置MIP问题的目标函数和约束条件。目标函数包括最小化总违反时间和最小化完工时间。约束条件包括任务顺序约束、时间窗约束和车辆容量约束。

```mermaid
flowchart TD
A[开始] --> B[收集时间窗信息]
B --> C[设置MIP问题]
C --> D[定义目标函数]
D --> E[添加约束条件]
E --> F[求解MIP问题]
F --> G[检查解决方案]
G --> H[返回路线]
H --> I[结束]
D --> D1[最小化违反时间]
D --> D2[最小化完工时间]
E --> E1[任务顺序约束]
E --> E2[时间窗约束]
E --> E3[车辆容量约束]
```

**图表来源**
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp#L1-L799)

**组件来源**
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp#L1-L799)

### 验证算法分析

```mermaid
classDiagram
class Input {
+vehicles : vector<Vehicle>
+jobs : vector<Job>
+zero_amount() : Amount
}
class Vehicle {
+id : Id
+start : optional<Location>
+end : optional<Location>
+profile : string
+capacity : Amount
+tw : TimeWindow
+breaks : vector<Break>
+steps : vector<VehicleStep>
}
class Job {
+location : Location
+id : Id
+tws : vector<TimeWindow>
+delivery : Amount
+pickup : Amount
}
class Route {
+vehicle : Id
+steps : vector<Step>
+violations : Violations
}
class Step {
+arrival : UserDuration
+service : UserDuration
+waiting_time : UserDuration
+violations : Violations
}
class Violations {
+lead_time : UserDuration
+delay : UserDuration
}
Input --> Vehicle : "包含"
Input --> Job : "包含"
Vehicle --> Route : "生成"
Job --> Step : "转换"
Route --> Step : "包含"
Step --> Violations : "包含"
Route --> Violations : "包含"
```

**图表来源**
- [input.h](file://src/structures/vroom/input/input.h#L1-L228)
- [vehicle.h](file://src/structures/vroom/vehicle.h#L1-L159)
- [job.h](file://src/structures/vroom/job.h#L1-L79)
- [route.h](file://src/structures/vroom/solution/route.h#L1-L60)
- [step.h](file://src/structures/vroom/solution/step.h#L1-L50)
- [violations.h](file://src/structures/vroom/solution/violations.h#L1-L37)

**组件来源**
- [input.h](file://src/structures/vroom/input/input.h#L1-L228)
- [vehicle.h](file://src/structures/vroom/vehicle.h#L1-L159)
- [job.h](file://src/structures/vroom/job.h#L1-L79)
- [route.h](file://src/structures/vroom/solution/route.h#L1-L60)
- [step.h](file://src/structures/vroom/solution/step.h#L1-L50)
- [violations.h](file://src/structures/vroom/solution/violations.h#L1-L37)

## 依赖分析

```mermaid
graph TD
A[check_and_set_ETA] --> B[choose_ETA]
B --> C[GLPK]
B --> D[helpers]
A --> E[Input]
A --> F[Solution]
B --> G[TimeWindow]
B --> H[Vehicle]
B --> I[Job]
B --> J[Step]
B --> K[Violations]
```

**图表来源**
- [check.cpp](file://src/algorithms/validation/check.cpp#L1-L111)
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp#L1-L799)

**依赖来源**
- [check.cpp](file://src/algorithms/validation/check.cpp#L1-L111)
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp#L1-L799)
- [input.h](file://src/structures/vroom/input/input.h#L1-L228)
- [solution.h](file://src/structures/vroom/solution/solution.h#L1-L34)
- [time_window.h](file://src/structures/vroom/time_window.h#L1-L37)
- [vehicle.h](file://src/structures/vroom/vehicle.h#L1-L159)
- [job.h](file://src/structures/vroom/job.h#L1-L79)
- [step.h](file://src/structures/vroom/solution/step.h#L1-L50)
- [violations.h](file://src/structures/vroom/solution/violations.h#L1-L37)

## 性能考虑

ETA验证功能在大规模验证任务中表现出色，主要得益于其多线程设计和高效的MIP求解器。`check_and_set_ETA`函数通过将工作分配给多个线程来充分利用多核处理器的性能。每个线程独立处理一个车辆路线，从而实现了并行处理。此外，`choose_ETA`函数使用GLPK求解器来解决MIP问题，该求解器在处理大规模优化问题时表现出色。为了进一步优化性能，建议在输入数据中尽量减少时间窗的数量，并使用合理的车辆容量限制。

**性能来源**
- [check.cpp](file://src/algorithms/validation/check.cpp#L1-L111)
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp#L1-L799)

## 故障排除指南

在使用ETA验证功能时，可能会遇到一些常见问题。以下是一些可能的错误及其解决方案：

1. **输入数据格式错误**：确保输入数据符合VROOM的JSON格式要求。特别是检查时间窗、服务时间和车辆容量等字段的格式是否正确。
2. **时间窗冲突**：如果路线中的任务时间窗存在冲突，`choose_ETA`函数将抛出`InputException`。检查任务的时间窗设置，确保它们是可行的。
3. **车辆容量超限**：如果路线中的任务总负载超过车辆容量，`choose_ETA`函数将无法找到可行解。检查任务的负载和车辆的容量设置。
4. **GLPK求解器错误**：如果GLPK求解器无法找到可行解，可能是由于输入数据中的约束过于严格。尝试放宽一些约束条件，如时间窗或车辆容量。

**故障排除来源**
- [check.cpp](file://src/algorithms/validation/check.cpp#L1-L111)
- [choose_ETA.cpp](file://src/algorithms/validation/choose_ETA.cpp#L1-L799)

## 结论

`--c,choose-eta`功能是VROOM项目中一个强大而灵活的工具，用于验证自定义路线的时间可行性。通过使用混合整数规划方法和多线程处理，该功能能够高效地评估时间窗、服务时间和车辆容量等约束条件。本技术文档详细介绍了该功能的技术实现、使用场景、输入数据格式要求、输出报告结构以及性能优化策略。通过正确使用此功能，用户可以确保其自定义路线在实际操作中的可行性，从而提高物流和配送效率。