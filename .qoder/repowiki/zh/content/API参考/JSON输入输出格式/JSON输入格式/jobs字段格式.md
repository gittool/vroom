# jobs字段格式

<cite>
**本文档中引用的文件**  
- [input_parser.cpp](file://src/utils/input_parser.cpp)
- [job.h](file://src/structures/vroom/job.h)
- [job.cpp](file://src/structures/vroom/job.cpp)
- [time_window.h](file://src/structures/vroom/time_window.h)
- [time_window.cpp](file://src/structures/vroom/time_window.cpp)
- [amount.h](file://src/structures/vroom/amount.h)
- [typedefs.h](file://src/structures/typedefs.h)
- [location.h](file://src/structures/vroom/location.h)
</cite>

## 目录
1. [简介](#简介)
2. [Job对象结构规范](#job对象结构规范)
3. [时间窗处理机制](#时间窗处理机制)
4. [服务时长类型化配置](#服务时长类型化配置)
5. [向后兼容的amount字段](#向后兼容的amount字段)
6. [任务优先级与技能匹配](#任务优先级与技能匹配)
7. [典型jobs示例](#典型jobs示例)

## 简介
本文档深入解析vroom输入JSON中jobs对象数组的结构规范。基于`input_parser.cpp`中`get_job`函数的实现逻辑，详细说明job的各个字段的语义和约束条件。结合Job类的设计，解释任务优先级的量化表示方法和技能匹配规则，并提供涵盖标准配送、高优先级任务和多时间窗场景的典型jobs示例。

**本节不分析具体源文件，因此不提供来源**

## Job对象结构规范
job对象是vroom路由优化系统中的核心任务单元，其结构定义在`job.h`文件中。每个job必须包含id、location等基本字段，同时可选地配置服务时长、时间窗、技能要求等约束条件。

job对象的主要字段包括：
- **id**: 任务的唯一标识符，必须为64位无符号整数
- **location**: 任务的地理位置，可通过坐标或矩阵索引指定
- **service**: 服务时长，单位为用户定义的时间单位
- **setup**: 准备时长，单位为用户定义的时间单位
- **delivery**: 交付量，表示任务需要交付的货物数量
- **pickup**: 取货量，表示任务需要取走的货物数量
- **skills**: 技能要求，表示执行此任务所需的技能集合
- **priority**: 优先级，量化表示任务的重要程度
- **time_windows**: 时间窗数组，定义任务可执行的时间范围

**本节来源**
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)

## 时间窗处理机制
时间窗是任务调度中的重要约束条件，用于定义任务可执行的时间范围。vroom系统通过`TimeWindow`结构体来表示单个时间窗，其包含start和end两个属性，分别表示时间窗的开始和结束时间。

在`get_time_windows`函数中，系统会对输入的时间窗数组进行排序和验证：
1. 如果未提供时间窗，则创建一个默认的无约束时间窗
2. 如果提供了时间窗数组，则对其进行排序，确保时间窗按开始时间升序排列
3. 检查时间窗是否存在重叠或无序的情况

时间窗的排序规则由`operator<`定义：首先按开始时间排序，如果开始时间相同，则按结束时间排序。这种排序确保了时间窗的处理顺序一致，避免了调度算法中的不确定性。

```mermaid
classDiagram
class TimeWindow {
+Duration start
+Duration end
+Duration length
+TimeWindow()
+TimeWindow(UserDuration start, UserDuration end)
+contains(Duration time) bool
+is_default() bool
}
class Job {
+std : : vector<TimeWindow> tws
+is_valid_start(Duration time) bool
}
Job --> TimeWindow : "包含"
```

**图表来源**
- [time_window.h](file://src/structures/vroom/time_window.h#L16-L32)
- [time_window.cpp](file://src/structures/vroom/time_window.cpp#L40-L47)

**本节来源**
- [time_window.h](file://src/structures/vroom/time_window.h#L16-L32)
- [time_window.cpp](file://src/structures/vroom/time_window.cpp#L20-L35)

## 服务时长类型化配置
vroom系统支持基于任务类型的差异化服务时长配置，通过`setup_per_type`和`service_per_type`字段实现。这两个字段都是字符串到持续时间的映射，允许为不同类型的车辆或任务配置不同的准备和服务时长。

在`get_duration_per_type`函数中，系统会解析输入JSON中的`setup_per_type`和`service_per_type`对象：
1. 检查字段是否存在且为对象类型
2. 遍历对象中的每个键值对，将字符串类型的键作为类型标识，数值类型的值作为持续时间
3. 将解析结果存储在`TypeToUserDurationMap`中

这种类型化配置机制提供了极大的灵活性，允许系统根据不同车辆类型、任务类型或环境条件调整服务时长，从而更精确地反映实际运营情况。

```mermaid
classDiagram
class Job {
+TypeToDurationMap setup_per_type
+TypeToDurationMap service_per_type
+std : : vector<Duration> setups
+std : : vector<Duration> services
}
class TypeToDurationMap {
+std : : string type
+Duration duration
}
Job --> TypeToDurationMap : "映射"
```

**图表来源**
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [typedefs.h](file://src/structures/typedefs.h#L200-L210)

**本节来源**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L150-L170)
- [job.h](file://src/structures/vroom/job.h#L21-L74)

## 向后兼容的amount字段
为了保持向后兼容性，vroom系统实现了对已弃用的`amount`字段的特殊处理机制。当输入JSON中存在`amount`字段但不存在`delivery`和`pickup`字段时，系统会将`amount`值解释为交付量。

这一兼容性处理逻辑在`get_job`函数中实现：
```cpp
const bool need_amount_compat = json_job.HasMember("amount") &&
                                !json_job.HasMember("delivery") &&
                                !json_job.HasMember("pickup");
```

如果满足兼容性条件，则使用`amount`字段的值作为`delivery`参数，否则使用`delivery`字段的值。这种设计确保了旧版本的输入数据仍然可以在新版本系统中正确解析和处理，避免了因字段变更导致的系统升级问题。

**本节来源**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [job.h](file://src/structures/vroom/job.h#L39-L51)

## 任务优先级与技能匹配
vroom系统通过优先级和技能匹配机制来实现任务的差异化处理和资源优化配置。

### 任务优先级
任务优先级使用`Priority`类型表示，其值范围为0到`MAX_PRIORITY`(100)。在`check_priority`函数中，系统会验证优先级值是否在有效范围内。优先级值越大，表示任务越重要，在调度时会被优先考虑。

优先级机制在`priority_sum_for_route`函数中得到应用，该函数计算路线中所有任务的优先级总和，为路线评估提供重要依据。

### 技能匹配
技能匹配通过`Skills`集合实现，表示执行任务所需的技能。`Skills`是一个无序集合，存储32位无符号整数类型的技能标识。在车辆分配时，系统会检查车辆的技能集合是否包含任务所需的所有技能，确保任务只能由具备相应技能的车辆执行。

```mermaid
classDiagram
class Job {
+Priority priority
+Skills skills
}
class Vehicle {
+Skills skills
}
class Input {
+bool vehicle_ok_with_job(Index v_rank, Index j_rank)
}
Job --> Skills : "需要"
Vehicle --> Skills : "具备"
Input --> Job : "包含"
Input --> Vehicle : "包含"
```

**图表来源**
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [typedefs.h](file://src/structures/typedefs.h#L100-L110)

**本节来源**
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [helpers.cpp](file://src/utils/helpers.cpp#L100-L120)
- [typedefs.h](file://src/structures/typedefs.h#L100-L110)

## 典型jobs示例
以下提供几种典型场景下的jobs示例，展示不同配置的实际应用。

### 标准配送任务
标准配送任务包含基本的id、位置、交付量和时间窗信息：
```json
{
  "id": 1,
  "location": [2.3522, 48.8566],
  "delivery": [5],
  "time_windows": [[32400, 39600]]
}
```

### 高优先级任务
高优先级任务通过priority字段强调其重要性，确保在调度中优先处理：
```json
{
  "id": 2,
  "location": [2.3522, 48.8566],
  "service": 600,
  "delivery": [3],
  "priority": 90,
  "skills": [1, 3]
}
```

### 多时间窗场景
多时间窗任务提供多个可选的时间段，增加调度灵活性：
```json
{
  "id": 3,
  "location": [2.3522, 48.8566],
  "pickup": [8],
  "time_windows": [[28800, 32400], [43200, 50400], [61200, 68400]]
}
```

这些示例展示了vroom系统在不同业务场景下的灵活配置能力，通过组合不同的字段和值，可以精确描述各种复杂的配送需求。

**本节来源**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L492-L515)
- [job.h](file://src/structures/vroom/job.h#L39-L67)