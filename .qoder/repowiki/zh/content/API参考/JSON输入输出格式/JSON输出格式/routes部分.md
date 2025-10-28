# routes部分

<cite>
**Referenced Files in This Document**   
- [output_json.cpp](file://src/utils/output_json.cpp#L201-L267)
- [route.h](file://src/structures/vroom/solution/route.h#L19-L55)
- [step.h](file://src/structures/vroom/solution/step.h#L19-L50)
- [violations.h](file://src/structures/vroom/solution/violations.h#L19-L37)
</cite>

## Table of Contents
1. [routes数组结构与生成逻辑](#routes数组结构与生成逻辑)
2. [Route对象核心字段解析](#route对象核心字段解析)
3. [steps数组与Step对象](#steps数组与step对象)
4. [summary指标计算](#summary指标计算)
5. [distance与geometry字段](#distance与geometry字段)
6. [载荷处理与问题类型关联](#载荷处理与问题类型关联)
7. [约束违反处理机制](#约束违反处理机制)
8. [实际输出示例](#实际输出示例)

## routes数组结构与生成逻辑

vroom输出JSON中的routes数组由`output_json.cpp`文件中的`to_json(const Route&, ...)`函数生成，该函数将内部`Route`结构体序列化为JSON格式。每个route对象代表一个车辆的完整行驶路线，包含车辆标识、成本、步骤序列和汇总指标等信息。该函数通过遍历解决方案中的所有路线，为每条路线调用`to_json`函数生成对应的JSON对象，并将这些对象添加到routes数组中。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)
- [output_json.cpp](file://src/utils/output_json.cpp#L201-L267)

## Route对象核心字段解析

每个route对象包含以下核心字段：
- **vehicle**: 车辆标识符，对应`Route`结构体中的`vehicle`成员
- **cost**: 路线总成本，对应`Route`结构体中的`cost`成员
- **setup**: 路线总准备时间，对应`Route`结构体中的`setup`成员
- **service**: 路线总服务时间，对应`Route`结构体中的`service`成员
- **duration**: 路线总持续时间，对应`Route`结构体中的`duration`成员
- **waiting_time**: 路线总等待时间，对应`Route`结构体中的`waiting_time`成员
- **priority**: 路线优先级，对应`Route`结构体中的`priority`成员

这些字段直接从`Route`结构体中获取，反映了路线的整体性能指标。

**Section sources**
- [route.h](file://src/structures/vroom/solution/route.h#L19-L55)
- [output_json.cpp](file://src/utils/output_json.cpp#L201-L267)

## steps数组与Step对象

routes数组中的每个route对象包含一个steps数组，该数组由`to_json(const Step&, ...)`函数生成。每个step对象代表路线中的一个操作步骤，如起点、终点、任务点或休息点。step对象包含详细的执行信息，包括到达时间、服务时间、等待时间等。steps数组的生成通过遍历`Route`结构体中的`steps`向量，为每个`Step`对象调用`to_json`函数实现。

**Section sources**
- [step.h](file://src/structures/vroom/solution/step.h#L19-L50)
- [output_json.cpp](file://src/utils/output_json.cpp#L280-L368)

## summary指标计算

routes中的summary指标（如duration、service、waiting_time）是通过对steps数组中所有step对象的相应指标求和计算得出的。这些汇总值在`Route`结构体中作为成员变量预先计算并存储，确保了输出的一致性和效率。`to_json`函数直接使用这些预计算的值，避免了在序列化过程中重复计算。

**Section sources**
- [route.h](file://src/structures/vroom/solution/route.h#L19-L55)
- [output_json.cpp](file://src/utils/output_json.cpp#L201-L267)

## distance与geometry字段

distance字段表示路线的总距离，仅在`report_distances`参数为true时包含在输出中。geometry字段包含路线的几何形状编码，通常为Polyline编码的坐标序列，用于在地图上可视化路线。这些字段的处理逻辑在`to_json`函数中实现，根据条件判断是否添加到输出JSON中。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L201-L267)

## 载荷处理与问题类型关联

route对象中的`delivery`和`pickup`字段表示路线的载荷变化，以数组形式存储各维度的载荷值。这些字段与问题类型直接关联：在配送问题中，`delivery`数组表示各任务点的交付量；在取货问题中，`pickup`数组表示各任务点的取货量。`to_json`函数通过检查`Route`结构体中的`delivery`和`pickup`成员，将非空的载荷数组添加到输出JSON中，并同时支持已弃用的`amount`键以保持向后兼容性。

**Section sources**
- [route.h](file://src/structures/vroom/solution/route.h#L19-L55)
- [output_json.cpp](file://src/utils/output_json.cpp#L201-L267)

## 约束违反处理机制

route-level的violations字段通过`get_violations`函数生成，反映路线层面的约束违反情况。该函数遍历`Violations`结构体中的`types`集合，为每种违反类型创建对应的JSON对象，包含`cause`（违反原因）和可选的`duration`（违反持续时间）字段。违反类型包括`lead_time`、`delay`、`load`等，这些信息对于诊断和优化路线至关重要。

```mermaid
classDiagram
class Route {
+Id vehicle
+std : : vector<Step> steps
+UserCost cost
+UserDuration duration
+UserDistance distance
+UserDuration setup
+UserDuration service
+UserDuration waiting_time
+Priority priority
+Amount delivery
+Amount pickup
+std : : string profile
+std : : string description
+Violations violations
+std : : string geometry
}
class Step {
+const STEP_TYPE step_type
+const std : : optional<JOB_TYPE> job_type
+const std : : optional<Location> location
+const Id id
+UserDuration setup
+UserDuration service
+const Amount load
+const std : : string description
+UserDuration arrival
+UserDuration duration
+UserDuration waiting_time
+UserDistance distance
+Violations violations
}
class Violations {
+UserDuration lead_time
+UserDuration delay
+std : : unordered_set<VIOLATION> types
}
Route --> Step : "包含"
Route --> Violations : "包含"
Step --> Violations : "包含"
```

**Diagram sources**
- [route.h](file://src/structures/vroom/solution/route.h#L19-L55)
- [step.h](file://src/structures/vroom/solution/step.h#L19-L50)
- [violations.h](file://src/structures/vroom/solution/violations.h#L19-L37)

**Section sources**
- [violations.h](file://src/structures/vroom/solution/violations.h#L19-L37)
- [output_json.cpp](file://src/utils/output_json.cpp#L20-L73)

## 实际输出示例

以下是一个典型的routes数组输出示例：

```json
"routes": [
  {
    "vehicle": 1,
    "cost": 471,
    "delivery": [10, 5],
    "amount": [10, 5],
    "pickup": [3, 2],
    "setup": 0,
    "service": 360,
    "duration": 471,
    "waiting_time": 0,
    "priority": 0,
    "steps": [
      {
        "type": "start",
        "location": [2.3522, 48.8566],
        "setup": 0,
        "service": 0,
        "waiting_time": 0,
        "duration": 0,
        "arrival": 0
      },
      {
        "type": "job",
        "id": 1,
        "location": [2.3530, 48.8570],
        "setup": 0,
        "service": 180,
        "waiting_time": 0,
        "duration": 120,
        "arrival": 120,
        "load": [10, 5]
      },
      {
        "type": "end",
        "location": [2.3522, 48.8566],
        "setup": 0,
        "service": 0,
        "waiting_time": 0,
        "duration": 351,
        "arrival": 471
      }
    ],
    "violations": [],
    "geometry": "uq~fF|}~rO...（Polyline编码）"
  }
]
```

此示例展示了包含一个任务点的简单路线，其中`delivery`和`pickup`数组表示二维载荷，`steps`数组包含起点、任务点和终点三个步骤，`violations`为空表示无约束违反。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L201-L267)