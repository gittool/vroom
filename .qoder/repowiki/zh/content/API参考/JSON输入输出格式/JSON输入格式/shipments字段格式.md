# shipments字段格式

<cite>
**本文档中引用的文件**  
- [input_parser.cpp](file://src/utils/input_parser.cpp)
- [job.h](file://src/structures/vroom/job.h)
- [input.h](file://src/structures/vroom/input/input.h)
- [typedefs.h](file://src/structures/typedefs.h)
- [amount.h](file://src/structures/vroom/amount.h)
- [time_window.h](file://src/structures/vroom/time_window.h)
- [location.h](file://src/structures/vroom/location.h)
</cite>

## 目录
1. [简介](#简介)
2. [shipments数组结构概述](#shipments数组结构概述)
3. [pickup与delivery子对象结构](#pickup与delivery子对象结构)
4. [共享属性详解](#共享属性详解)
5. [取送货任务关联机制](#取送货任务关联机制)
6. [货物量一致性校验规则](#货物量一致性校验规则)
7. [时间窗与服务时长配置](#时间窗与服务时长配置)
8. [内部实现：shipment转为job](#内部实现shipment转为job)
9. [与普通job的区别](#与普通job的区别)
10. [完整示例：带时间窗的取送货问题(PDPTW)](#完整示例带时间窗的取送货问题pdptw)

## 简介
`shipments`字段用于在VROOM输入JSON中定义取送货任务对（pickup-delivery pairs），每个shipment表示一个货物从取货点到送货点的运输需求。该机制支持复杂的物流约束建模，如多维货物量、技能匹配、优先级和时间窗限制。

## shipments数组结构概述
`shipments`是一个JSON数组，每个元素代表一个取送货任务对。其基本结构如下：
```json
{
  "shipments": [
    {
      "amount": [...],
      "skills": [...],
      "priority": ...,
      "pickup": { ... },
      "delivery": { ... }
    }
  ]
}
```
每个shipment对象包含两个核心子对象：`pickup`和`delivery`，分别描述取货和送货任务。此外，`amount`、`skills`、`priority`等属性在取货和送货之间共享。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [job.h](file://src/structures/vroom/job.h#L21-L74)

## pickup与delivery子对象结构
`pickup`和`delivery`子对象具有相似的结构，均包含任务的基本信息：
- `id`：任务唯一标识符
- `location`：地理坐标或矩阵索引
- `setup`：准备时间
- `service`：服务时长
- `time_windows`：可选的时间窗数组
- `description`：描述信息
- `setup_per_type`：按车辆类型区分的准备时间
- `service_per_type`：按车辆类型区分的服务时长

这些字段通过`input_parser.cpp`中的`get_task_location`和相关解析函数进行验证和构建。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [location.h](file://src/structures/vroom/location.h#L18-L54)

## 共享属性详解
### amount（货物量）
`amount`属性定义了货物的数量，通常为一个整数数组，支持多维货物（如体积、重量等）。该值在`pickup`和`delivery`之间必须一致，确保取货量等于送货量。

### skills（技能要求）
`skills`是一个无序整数集合，表示执行该任务所需的技能。取货和送货任务共享相同的技能要求，确保同一车辆能完成整个取送货流程。

### priority（优先级）
`priority`是一个非负整数，表示任务的优先级（0为最低，MAX_PRIORITY为最高）。优先级影响任务的调度顺序。

这些共享属性在解析时从shipment对象提取，并分别应用于`pickup`和`delivery`的Job构造。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [typedefs.h](file://src/structures/typedefs.h#L112-L112)

## 取送货任务关联机制
在内部，每个shipment通过`Input::add_shipment`方法被转换为两个关联的Job对象：一个类型为`JOB_TYPE::PICKUP`的取货任务和一个类型为`JOB_TYPE::DELIVERY`的送货任务。这两个任务通过其ID在`pickup_id_to_rank`和`delivery_id_to_rank`映射表中建立关联，确保调度算法能识别它们的先后顺序约束。

```mermaid
classDiagram
class Job {
+Location location
+Id id
+JOB_TYPE type
+Duration default_setup
+Duration default_service
+Amount delivery
+Amount pickup
+Skills skills
+Priority priority
+vector~TimeWindow~ tws
+string description
}
class Input {
+vector~Job~ jobs
+unordered_map~Id, Index~ pickup_id_to_rank
+unordered_map~Id, Index~ delivery_id_to_rank
+void add_shipment(Job pickup, Job delivery)
}
Input --> Job : "包含"
Job <|-- PickupJob : "继承"
Job <|-- DeliveryJob : "继承"
```

**Diagram sources**
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [input.h](file://src/structures/vroom/input/input.h#L34-L223)

## 货物量一致性校验规则
系统在解析输入时强制执行货物量一致性：
1. `pickup`任务的`delivery`量必须为零，`pickup`量等于shipment的`amount`
2. `delivery`任务的`pickup`量必须为零，`delivery`量等于shipment的`amount`
3. 两个任务的`amount`值必须完全相同

此规则通过`get_job`函数中的构造逻辑保证，确保模型的物理可行性。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [amount.h](file://src/structures/vroom/amount.h#L1-L209)

## 时间窗与服务时长配置
### 时间窗（Time Window）
`time_windows`字段为`pickup`和`delivery`分别定义了可选的时间窗数组。每个时间窗由`[start, end]`表示，单位为用户定义的时间单位。若未指定，则使用默认无约束时间窗。

### 服务时长（Service Duration）
`service`字段定义了在取货点或送货点的标准服务时长。`service_per_type`允许为不同车辆类型指定不同的服务时长，实现精细化调度。

时间窗和服务时长在`get_time_windows`和`get_duration`函数中解析，并传递给Job构造函数。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [time_window.h](file://src/structures/vroom/time_window.h#L16-L32)

## 内部实现：shipment转为job
当解析到`shipments`数组时，`parse`函数会为每个shipment创建两个Job对象：
1. 使用`JOB_TYPE::PICKUP`构造函数创建取货任务
2. 使用`JOB_TYPE::DELIVERY`构造函数创建送货任务
3. 调用`Input::add_shipment`将两个任务添加到输入中

这一过程确保了取货任务必须在送货任务之前完成的业务逻辑。

```mermaid
sequenceDiagram
participant Input as Input
participant Parser as input_parser
participant Job as Job
Parser->>Parser : 解析shipment JSON
Parser->>Job : 创建pickup Job (type=PICKUP)
Parser->>Job : 创建delivery Job (type=DELIVERY)
Job-->>Parser : 返回两个Job对象
Parser->>Input : 调用add_shipment(pickup, delivery)
Input-->>Parser : 完成添加
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [input.h](file://src/structures/vroom/input/input.h#L150-L150)

## 与普通job的区别
| 特性 | 普通Job | Shipment关联Job |
|------|--------|----------------|
| 类型 | JOB_TYPE::SINGLE | JOB_TYPE::PICKUP 或 DELIVERY |
| 关联性 | 独立任务 | 强制前后顺序约束 |
| 货物量 | pickup和delivery可同时非零 | pickup任务delivery=0，delivery任务pickup=0 |
| 创建方式 | add_job | add_shipment |

普通Job通过`add_job`添加，而shipment任务对通过`add_shipment`添加，后者在内部维护了任务间的依赖关系。

**Section sources**
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [input.h](file://src/structures/vroom/input/input.h#L148-L150)

## 完整示例：带时间窗的取送货问题(PDPTW)
以下JSON示例展示了一个包含时间窗、技能和优先级的复杂取送货任务：
```json
{
  "vehicles": [
    {
      "id": 1,
      "profile": "car",
      "start": [2.3522, 48.8566],
      "end": [2.3522, 48.8566]
    }
  ],
  "shipments": [
    {
      "id": 1,
      "amount": [5],
      "skills": [1, 2],
      "priority": 50,
      "pickup": {
        "id": 101,
        "location": [2.3522, 48.8566],
        "service": 10,
        "time_windows": [[3600, 7200]]
      },
      "delivery": {
        "id": 102,
        "location": [2.3522, 48.8566],
        "service": 15,
        "time_windows": [[10800, 18000]]
      }
    }
  ]
}
```
此示例定义了一个从巴黎市中心取货并在同日稍晚时间送货的任务，要求车辆具备技能1和2，优先级为50。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [job.h](file://src/structures/vroom/job.h#L21-L74)