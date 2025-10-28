# vehicles字段格式

<cite>
**本文档中引用的文件**  
- [input_parser.cpp](file://src/utils/input_parser.cpp)
- [vehicle.h](file://src/structures/vroom/vehicle.h)
- [break.h](file://src/structures/vroom/break.h)
- [time_window.h](file://src/structures/vroom/time_window.h)
</cite>

## 目录
1. [简介](#简介)
2. [vehicles数组结构概述](#vehicles数组结构概述)
3. [核心字段定义与解析逻辑](#核心字段定义与解析逻辑)
4. [location与index的混合使用方式](#location与index的混合使用方式)
5. [时间窗口解析机制](#时间窗口解析机制)
6. [车辆成本的默认值处理](#车辆成本的默认值处理)
7. [技能集的位掩码表示方法](#技能集的位掩码表示方法)
8. [Vehicle类构造函数中的参数验证与初始化](#vehicle类构造函数中的参数验证与初始化)
9. [完整vehicles配置示例](#完整vehicles配置示例)
10. [结论](#结论)

## 简介
本文档详细描述了VROOM优化引擎中输入JSON格式下`vehicles`数组的结构及其各字段的定义。基于`input_parser.cpp`中的`get_vehicle`函数实现，深入分析`id`、`profile`、`start`、`end`、`capacity`、`skills`、`time_window`、`breaks`、`costs`、`speed_factor`等关键字段的数据类型、可选性及相互关系。重点说明location与index的混合使用策略、时间窗口的解析逻辑、车辆成本的默认值机制以及技能集的位掩码表示方法。结合`Vehicle`类的构造函数，阐述各参数如何被验证和初始化，并提供多种典型配置场景的完整示例。

## vehicles数组结构概述
`vehicles`数组是VROOM输入JSON的核心组成部分之一，用于定义参与路径规划的所有车辆。每个车辆对象包含一系列属性，用以描述其物理特性、运行约束和行为规则。该数组必须为JSON数组类型，且至少包含一个元素。每个车辆对象通过`id`字段唯一标识，其余字段则定义其起点、终点、载重能力、服务技能、时间约束、休息安排、成本模型等信息。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L393-L467)
- [vehicle.h](file://src/structures/vroom/vehicle.h#L48-L154)

## 核心字段定义与解析逻辑
以下为`vehicles`数组中各字段的详细定义，包括数据类型、是否可选、默认值及解析规则。

### id
- **数据类型**: `uint64`
- **可选性**: 必需
- **说明**: 车辆的唯一标识符。在输入解析阶段会检查是否存在且为无符号64位整数，否则抛出`InputException`异常。

### profile
- **数据类型**: `string`
- **可选性**: 可选
- **默认值**: `DEFAULT_PROFILE`
- **说明**: 指定车辆使用的路线计算配置文件（如car、bike等）。若未提供，则使用默认配置文件。

### start
- **数据类型**: 坐标数组 `[lon, lat]` 或结合 `start_index` 的复合结构
- **可选性**: 可选
- **说明**: 定义车辆的起始位置。支持纯坐标或索引+坐标的混合模式。

### end
- **数据类型**: 坐标数组 `[lon, lat]` 或结合 `end_index` 的复合结构
- **可选性**: 可选
- **说明**: 定义车辆的结束位置。逻辑同`start`字段。

### capacity
- **数据类型**: 整数数组
- **可选性**: 可选
- **默认值**: 空数组（维度由首辆车决定）
- **说明**: 多维容量限制，例如货物体积、重量等。数组长度即为维度数。

### skills
- **数据类型**: 无符号整数数组
- **可选性**: 可选
- **默认值**: 空集合
- **说明**: 表示车辆具备的服务技能，采用集合形式存储，用于匹配任务需求。

### time_window
- **数据类型**: `[start_time, end_time]`
- **可选性**: 可选
- **默认值**: 无约束时间窗
- **说明**: 车辆可开始服务的时间范围，单位为秒。

### breaks
- **数据类型**: Break对象数组
- **可选性**: 可选
- **说明**: 描述车辆的休息时段安排，每个break包含时间窗、服务时长、描述和最大载荷限制。

### costs
- **数据类型**: 包含`fixed`、`per_hour`、`per_km`的对象
- **可选性**: 可选
- **默认值**: `fixed=0`, `per_hour=DEFAULT_COST_PER_HOUR`, `per_km=DEFAULT_COST_PER_KM`
- **说明**: 定义车辆的运营成本模型。

### speed_factor
- **数据类型**: `double`
- **可选性**: 可选
- **默认值**: `1.0`
- **说明**: 速度调节因子，用于调整车辆在矩阵中的实际行驶速度。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L393-L467)
- [vehicle.h](file://src/structures/vroom/vehicle.h#L48-L154)

## location与index的混合使用方式
VROOM支持灵活的地理位置表示方式，允许在`start`和`end`字段中混合使用坐标和索引：

- 若仅提供`start`或`end`坐标，则直接解析为经纬度。
- 若提供`start_index`或`end_index`，则使用该索引访问自定义距离/持续时间矩阵。
- 若同时提供`*_index`和`*_coordinates`，则构造一个包含索引和坐标的复合`Location`对象，既可用于矩阵查找，也可用于地理编码输出。

这种设计使得系统既能利用预计算的矩阵提升性能，又能保留原始地理信息用于结果展示。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L404-L435)

## 时间窗口解析机制
时间窗口字段`time_window`的解析遵循严格格式：

- 必须为包含两个元素的数组，分别表示开始时间和结束时间（单位：秒）。
- 元素必须为非负整数。
- 解析函数`get_time_window`会验证输入有效性，若不符合要求则抛出异常。
- 对于车辆整体时间窗，调用`get_vehicle_time_window`进行封装，默认返回无约束窗口。

此外，`break`中的时间窗支持多时段定义（`time_windows`数组），并按起始时间排序，确保调度逻辑正确。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L192-L197)
- [time_window.h](file://src/structures/vroom/time_window.h#L27-L37)

## 车辆成本的默认值处理
车辆成本通过`costs`对象定义，包含三项：`fixed`（固定成本）、`per_hour`（每小时成本）、`per_km`（每公里成本）。其默认值处理机制如下：

- `fixed` 默认为 `0`
- `per_hour` 默认为 `DEFAULT_COST_PER_HOUR`
- `per_km` 默认为 `DEFAULT_COST_PER_KM`

在`get_vehicle_costs`函数中，若`costs`对象存在，则逐项解析；否则使用上述默认值构造`VehicleCosts`实例。所有值必须为非负整数，否则抛出异常。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L267-L308)
- [vehicle.h](file://src/structures/vroom/vehicle.h#L27-L46)

## 技能集的位掩码表示方法
车辆的`skills`字段采用`std::set<Id>`类型存储，本质上是一种位掩码的集合表示法：

- 每个技能由一个无符号整数ID表示。
- 车辆可拥有多个技能，形成技能集合。
- 任务（job/shipment）也可定义所需技能，只有当车辆技能集合包含任务所需全部技能时，才可执行该任务。
- 解析时遍历`skills`数组，逐个插入集合，确保唯一性和高效查询。

此机制支持复杂的任务分配策略，实现精细化的资源匹配。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L79-L94)
- [vehicle.h](file://src/structures/vroom/vehicle.h#L48-L154)

## Vehicle类构造函数中的参数验证与初始化
`Vehicle`类的构造函数接收所有解析后的参数，并进行最终初始化：

- 所有`const`成员在初始化列表中赋值。
- `cost_wrapper`根据`speed_factor`和`profile`构建，用于后续路径成本计算。
- `break_id_to_rank`映射表用于快速查找break的执行顺序。
- `max_tasks`、`max_travel_time`、`max_distance`等可选约束以`std::optional`传递，未设置时保持默认行为。
- 构造完成后，车辆对象不可变，保证线程安全和逻辑一致性。

**Section sources**
- [vehicle.h](file://src/structures/vroom/vehicle.h#L69-L87)

## 完整vehicles配置示例

### 带时间窗的车辆
```json
{
  "id": 1,
  "profile": "car",
  "start": [2.3522, 48.8566],
  "end": [2.3522, 48.8566],
  "capacity": [10],
  "time_window": [36000, 64800],
  "costs": {
    "fixed": 100,
    "per_hour": 20,
    "per_km": 5
  }
}
```

### 带休息时段的车辆
```json
{
  "id": 2,
  "start": [2.3522, 48.8566],
  "capacity": [8],
  "breaks": [
    {
      "id": 1001,
      "time_windows": [[43200, 46800]],
      "service": 1800,
      "description": "Lunch break"
    }
  ]
}
```

### 多维容量限制的车辆
```json
{
  "id": 3,
  "start": [2.3522, 48.8566],
  "capacity": [5, 1000],
  "skills": [1, 3],
  "max_distance": 100000
}
```

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L393-L467)
- [break.h](file://src/structures/vroom/break.h#L20-L37)

## 结论
VROOM的`vehicles`字段设计灵活且功能丰富，支持从基础路径规划到复杂约束优化的多种应用场景。通过对`get_vehicle`函数和`Vehicle`类的分析，可以看出系统在输入验证、默认值处理、数据结构设计等方面均具备良好的健壮性和扩展性。合理配置`vehicles`数组中的各项参数，能够有效提升路径规划的质量和实用性。