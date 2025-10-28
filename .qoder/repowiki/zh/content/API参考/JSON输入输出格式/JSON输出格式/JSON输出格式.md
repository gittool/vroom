# JSON输出格式

<cite>
**本文档中引用的文件**  
- [output_json.cpp](file://src/utils/output_json.cpp)
- [solution.h](file://src/structures/vroom/solution/solution.h)
- [route.h](file://src/structures/vroom/solution/route.h)
- [step.h](file://src/structures/vroom/solution/step.h)
- [summary.h](file://src/structures/vroom/solution/summary.h)
- [violations.h](file://src/structures/vroom/solution/violations.h)
- [computing_times.h](file://src/structures/vroom/solution/computing_times.h)
</cite>

## 目录
1. [简介](#简介)
2. [Solution结构体与JSON输出构建](#solution结构体与json输出构建)
3. [routes字段解析](#routes字段解析)
4. [steps字段解析](#steps字段解析)
5. [summary字段解析](#summary字段解析)
6. [unassigned字段解析](#unassigned字段解析)
7. [时间相关字段计算逻辑](#时间相关字段计算逻辑)
8. [诊断信息生成](#诊断信息生成)
9. [完整JSON输出示例](#完整json输出示例)
10. [错误响应格式](#错误响应格式)

## 简介
vroom是一个用于解决复杂车辆路径问题（VRP）的开源求解器，其输出结果以JSON格式呈现。该JSON输出包含了完整的路径规划解决方案，包括成功分配的路径、未分配的任务、总体摘要信息以及诊断数据。本文档基于`output_json.cpp`中的序列化过程，详细解析vroom的JSON输出格式，重点说明`routes`、`steps`、`summary`、`unassigned`等核心字段的组织形式，深入分析`duration`、`waiting_time`、`service`等时间相关字段的计算逻辑，并解释`violations`、`computing_times`等诊断信息的生成方式。通过结合`Solution`结构体的定义，全面阐述输出数据的构建过程，并提供完整的成功响应和错误响应示例。

## Solution结构体与JSON输出构建
vroom的JSON输出是基于`Solution`结构体序列化生成的。`Solution`结构体是所有求解结果的核心容器，它包含了求解的完整信息。`output_json.cpp`文件中的`to_json(const Solution&, bool)`函数负责将`Solution`对象转换为`rapidjson::Document`对象，最终生成JSON字符串。

`Solution`结构体定义在`solution.h`中，包含三个主要成员：
- `summary`：一个`Summary`类型的对象，提供整个解决方案的全局统计信息。
- `routes`：一个`Route`对象的向量，包含所有已规划车辆的详细路径。
- `unassigned`：一个`Job`对象的向量，包含所有因各种约束而未能被分配到任何路径的任务。

序列化过程从`to_json`函数开始，它首先创建一个空的JSON对象，并设置`"code"`为0表示成功。然后，它递归地调用其他`to_json`重载函数来序列化`summary`、`routes`和`unassigned`成员，最终将它们作为顶级字段添加到输出JSON中。

**Section sources**
- [solution.h](file://src/structures/vroom/solution/solution.h#L21-L29)
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)

## routes字段解析
`routes`字段是JSON输出中的一个数组，其每个元素代表一辆车辆的完整路径。每条路径由`Route`结构体序列化而来，该结构体定义在`route.h`中。

一个`Route`对象包含以下关键信息：
- `vehicle`：车辆的唯一标识符（ID）。
- `steps`：一个`Step`对象的数组，按顺序描述了车辆在整个路径中的所有操作，包括起点、任务点、休息点和终点。
- `cost`：该路径的总成本，通常与时间或距离相关。
- `duration`：该路径的总持续时间，从车辆出发到返回终点的总时长。
- `service`：在所有任务点上执行服务操作的总时间。
- `setup`：在所有任务点上进行准备操作的总时间。
- `waiting_time`：车辆在路径中等待的总时间（例如，等待时间窗开启）。
- `delivery` 和 `pickup`：分别表示该路径上交付和取货的总量。
- `violations`：一个包含该路径违反约束信息的对象数组。
- `geometry`：一个可选的编码字符串，表示路径的详细地理轨迹（当请求时）。

`to_json`函数在序列化`Route`时，会遍历其`steps`成员，并为每个`Step`调用相应的`to_json`函数，从而构建出完整的`steps`数组。

**Section sources**
- [route.h](file://src/structures/vroom/solution/route.h#L19-L55)
- [output_json.cpp](file://src/utils/output_json.cpp#L201-L267)

## steps字段解析
`steps`字段是`routes`数组中每个元素的子数组，它详细描述了车辆在路径中的每一个具体步骤。每个步骤由`Step`结构体表示，该结构体定义在`step.h`中。

`Step`结构体的关键成员包括：
- `type`：步骤的类型，可以是`"start"`（起点）、`"end"`（终点）、`"break"`（休息）或`"job"`（任务，包括`"pickup"`和`"delivery"`）。
- `id`：如果步骤是任务或休息，则包含其唯一标识符。
- `location`：步骤的地理位置，以经度和纬度坐标表示。
- `arrival`：车辆到达此步骤的绝对时间（从规划开始计算）。
- `duration`：从路径开始到到达此步骤所经过的总时间。
- `setup` 和 `service`：在此步骤上进行准备和服务操作所需的时间。
- `waiting_time`：在此步骤等待的时间（例如，提前到达时间窗但需等待）。
- `load`：车辆在完成此步骤后所承载的货物量。
- `violations`：此步骤可能违反的约束信息。

`Step`的`type`字段通过`switch`语句从`STEP_TYPE`枚举映射为对应的字符串。例如，`START`类型被映射为`"start"`。`location`字段被序列化为一个包含两个元素的数组：`[longitude, latitude]`。

**Section sources**
- [step.h](file://src/structures/vroom/solution/step.h#L21-L45)
- [output_json.cpp](file://src/utils/output_json.cpp#L280-L368)

## summary字段解析
`summary`字段是JSON输出中的一个对象，它提供了整个解决方案的汇总统计信息。这些信息对于快速评估求解结果的整体性能至关重要。

`Summary`结构体定义在`summary.h`中，其主要成员包括：
- `cost`：所有路径的总成本。
- `routes`：成功规划的路径数量。
- `unassigned`：未能分配的任务数量。
- `delivery` 和 `pickup`：整个解决方案中交付和取货的总量。
- `setup`、`service`、`duration`、`waiting_time`：所有路径上相应时间的总和。
- `violations`：整个解决方案违反约束的汇总信息。
- `computing_times`：求解过程中各阶段的耗时。

`summary`中的`duration`是所有`Route`的`duration`之和，`service`是所有`Route`的`service`之和，以此类推。`computing_times`字段提供了关于求解性能的宝贵诊断信息。

**Section sources**
- [summary.h](file://src/structures/vroom/solution/summary.h#L19-L39)
- [output_json.cpp](file://src/utils/output_json.cpp#L148-L199)

## unassigned字段解析
`unassigned`字段是JSON输出中的一个数组，它列出了所有未能被分配到任何车辆路径的任务。当求解器无法在满足所有约束（如时间窗、容量、技能匹配等）的前提下将所有任务纳入路径时，这些任务就会出现在此列表中。

每个未分配的任务在JSON中表示为一个对象，包含以下信息：
- `id`：任务的唯一标识符。
- `location`：任务的地理位置（如果已知）。
- `location_index`：任务在输入矩阵中的索引。
- `type`：任务的类型，`"job"`（单点任务）、`"pickup"`（取货）或`"delivery"`（送货）。
- `description`：任务的描述（如果已提供）。

`to_json`函数在处理`unassigned`向量时，会遍历其中的每个`Job`对象，并根据其属性构建相应的JSON对象。

**Section sources**
- [solution.h](file://src/structures/vroom/solution/solution.h#L24-L24)
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)

## 时间相关字段计算逻辑
vroom中的时间相关字段（如`duration`、`waiting_time`、`service`）是通过累加路径中各个步骤的时间来计算的。

- **`service`**：表示在所有任务点执行核心服务操作的总时间。它等于路径中所有`Step`的`service`字段之和。例如，如果一个路径包含三个任务，服务时间分别为10、15和20分钟，那么`service`就是45分钟。
- **`setup`**：表示在所有任务点进行准备工作的总时间。它等于路径中所有`Step`的`setup`字段之和。这可能包括车辆停靠、设备准备等时间。
- **`waiting_time`**：表示车辆在路径中等待的总时间。这通常发生在车辆提前到达一个任务点，但该任务的时间窗尚未开启，因此必须等待。`waiting_time`是路径中所有`Step`的`waiting_time`字段之和。
- **`duration`**：表示路径的总持续时间。它从车辆离开起点开始计算，到车辆返回终点结束。`duration`不仅包括行驶时间、服务时间和等待时间，还包括准备时间。在`Route`结构体中，`duration`是一个直接计算并存储的值，代表了路径的总行程时间。

这些时间字段在`format_solution`等函数中被计算和填充，然后在序列化时直接写入JSON。

**Section sources**
- [route.h](file://src/structures/vroom/solution/route.h#L23-L28)
- [step.h](file://src/structures/vroom/solution/step.h#L26-L27)
- [summary.h](file://src/structures/vroom/solution/summary.h#L25-L30)

## 诊断信息生成
vroom的JSON输出包含两个关键的诊断信息字段：`violations`和`computing_times`。

### violations字段
`violations`字段用于报告求解过程中发现的约束违反情况。它可以出现在`summary`、`routes`和`steps`级别。`Violations`结构体定义在`violations.h`中，包含一个`types`集合，用于存储违反的约束类型（如`LOAD`, `MAX_TASKS`, `SKILLS`等），以及`lead_time`和`delay`等具体数值。

`get_violations`函数负责将`Violations`对象序列化为JSON数组。对于`types`集合中的每一种违反类型，它都会创建一个包含`"cause"`（原因）和`"duration"`（持续时间，如果适用）的JSON对象。例如，一个`LOAD`违反会被序列化为`{"cause": "load"}`。

### computing_times字段
`computing_times`字段提供了求解过程的性能分析，帮助用户了解求解器在不同阶段的耗时。`ComputingTimes`结构体定义在`computing_times.h`中，包含三个成员：
- `loading`：加载输入数据、计算矩阵等预处理阶段的耗时（毫秒）。
- `solving`：核心求解算法（如启发式、局部搜索）的耗时（毫秒）。
- `routing`：获取路径几何形状（如Polyline编码）的耗时（毫秒），仅在请求时计算。

这些时间在`Input::solve`等求解函数中通过高精度计时器测量，并最终填充到`Solution`的`summary`中。

**Section sources**
- [violations.h](file://src/structures/vroom/solution/violations.h#L16-L32)
- [computing_times.h](file://src/structures/vroom/solution/computing_times.h#L16-L23)
- [output_json.cpp](file://src/utils/output_json.cpp#L20-L73)
- [output_json.cpp](file://src/utils/output_json.cpp#L269-L278)

## 完整JSON输出示例
以下是一个vroom成功求解后的完整JSON输出示例，所有字段均已注释其含义。

```json
{
  "code": 0, // 响应代码，0表示成功
  "summary": {
    "cost": 1234, // 所有路径的总成本
    "routes": 2, // 成功规划的路径数量
    "unassigned": 1, // 未分配的任务数量
    "delivery": [5], // 整个解决方案的交付总量（按维度）
    "pickup": [3], // 整个解决方案的取货总量（按维度）
    "amount": [5], // 已弃用，与"delivery"相同
    "setup": 10, // 所有路径的总准备时间
    "service": 180, // 所有路径的总服务时间
    "duration": 3600, // 所有路径的总持续时间
    "waiting_time": 300, // 所有路径的总等待时间
    "priority": 100, // 所有路径的优先级总和
    "distance": 25000, // 所有路径的总距离（米）
    "violations": [], // 整个解决方案的约束违反情况
    "computing_times": {
      "loading": 50, // 数据加载耗时（毫秒）
      "solving": 1500, // 核心求解耗时（毫秒）
      "routing": 200 // 路径几何计算耗时（毫秒）
    }
  },
  "unassigned": [
    {
      "id": 10, // 未分配任务的ID
      "type": "job", // 任务类型
      "location": [2.3522, 48.8566] // 任务的地理位置（经度, 纬度）
    }
  ],
  "routes": [
    {
      "vehicle": 1, // 车辆ID
      "cost": 600, // 该路径的成本
      "duration": 1800, // 该路径的持续时间
      "service": 90, // 该路径的服务时间
      "waiting_time": 150, // 该路径的等待时间
      "setup": 5, // 该路径的准备时间
      "priority": 50, // 该路径的优先级
      "delivery": [3], // 该路径的交付总量
      "pickup": [2], // 该路径的取货总量
      "amount": [3], // 已弃用
      "violations": [], // 该路径的约束违反情况
      "steps": [
        {
          "type": "start", // 步骤类型：起点
          "location": [2.2945, 48.8584], // 起点位置
          "arrival": 0, // 到达时间
          "duration": 0, // 从开始到此的持续时间
          "load": [0] // 车辆负载
        },
        {
          "type": "job", // 步骤类型：任务
          "id": 5, // 任务ID
          "location": [2.3333, 48.8667], // 任务位置
          "service": 30, // 服务时间
          "waiting_time": 150, // 等待时间
          "load": [2], // 完成此任务后的负载
          "arrival": 600, // 到达时间
          "duration": 600 // 从开始到此的持续时间
        },
        {
          "type": "end", // 步骤类型：终点
          "location": [2.2945, 48.8584], // 终点位置
          "arrival": 1800, // 到达时间
          "duration": 1800 // 从开始到此的持续时间
        }
      ]
    }
  ]
}
```

## 错误响应格式
当求解过程发生错误时（例如，输入数据无效、路由服务不可用），vroom会返回一个错误响应。该响应的`"code"`字段将不为0，并包含一个`"error"`字段来描述错误信息。

```json
{
  "code": 1, // 非零错误代码
  "error": "Invalid input: missing required 'jobs' field." // 错误描述
}
```

这种格式与成功响应的结构不同，它不包含`summary`、`routes`或`unassigned`字段，便于客户端快速识别错误状态。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L136-L146)
- [output_json.cpp](file://src/utils/output_json.cpp#L136-L146)