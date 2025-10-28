# steps部分

<cite>
**本文档中引用的文件**  
- [output_json.cpp](file://src/utils/output_json.cpp#L280-L368)
- [step.h](file://src/structures/vroom/solution/step.h#L21-L45)
- [step.cpp](file://src/structures/vroom/solution/step.cpp#L14-L35)
- [typedefs.h](file://src/structures/typedefs.h#L115-L115)
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [break.h](file://src/structures/vroom/break.h#L20-L37)
- [location.h](file://src/structures/vroom/location.h#L18-L54)
- [violations.h](file://src/structures/vroom/solution/violations.h#L20-L37)
</cite>

## 目录
1. [Step类型与JSON结构映射](#step类型与json结构映射)
2. [Job类型任务的详细字段解析](#job类型任务的详细字段解析)
3. [时间逻辑关系分析](#时间逻辑关系分析)
4. [Step级违规信息定位](#step级违规信息定位)
5. [到达时间计算依据](#到达时间计算依据)
6. [已弃用字段的兼容性处理](#已弃用字段的兼容性处理)

## Step类型与JSON结构映射

`steps`数组中的每个元素代表路线中的一个步骤，其JSON结构根据`step_type`的不同而有所差异。`step_type`定义在`typedefs.h`中，包含四种类型：START、END、JOB、BREAK。

- **START/END类型**：表示路线的起点和终点，包含基础的时间和位置信息。
- **BREAK类型**：表示车辆休息点，包含ID、描述、服务时间等信息。
- **JOB类型**：表示具体任务点，根据`job_type`进一步细分为"job"、"pickup"、"delivery"三种子类型。

每种类型在序列化为JSON时，通过`output_json.cpp`中的`to_json(const Step&, ...)`函数进行类型判断和字段填充。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L280-L368)
- [typedefs.h](file://src/structures/typedefs.h#L115-L115)

## Job类型任务的详细字段解析

对于`step_type`为JOB的任务，其JSON结构包含以下关键字段：

- **id**：任务的唯一标识符，从`Step`对象的`id`成员获取。
- **location**：任务的地理位置，由`Location`对象的经纬度坐标构成。
- **arrival**：到达该任务点的时间，单位为百分之一秒。
- **duration**：在该任务点的总持续时间，包括等待、设置和服务时间。
- **load**：任务执行后的车辆负载变化，以数组形式表示多维度容量。
- **description**：任务的描述信息，可选字段。

这些字段直接映射自`Step`类的数据成员，通过`to_json`函数序列化输出。

**Section sources**
- [step.h](file://src/structures/vroom/solution/step.h#L21-L45)
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [output_json.cpp](file://src/utils/output_json.cpp#L280-L368)

## 时间逻辑关系分析

Step中的时间字段存在明确的逻辑关系：

- **setup**：任务前的准备时间，从`Job`对象的`default_setup`或`setup_per_type`获取。
- **service**：任务执行的服务时间，从`Job`对象的`default_service`或`service_per_type`获取。
- **waiting_time**：在任务点的等待时间，用于满足时间窗约束。
- **duration**：总持续时间，等于`waiting_time + setup + service`。

`departure()`方法计算离开时间，公式为：`arrival + waiting_time + setup + service`，确保时间流的一致性。

**Section sources**
- [step.h](file://src/structures/vroom/solution/step.h#L26-L27)
- [step.cpp](file://src/structures/vroom/solution/step.cpp#L44-L44)

## Step级违规信息定位

每个Step都包含`violations`字段，用于定位具体任务的约束冲突。`violations`结构包含：

- **types**：违反的约束类型集合，如LOAD（负载）、DELAY（延迟）、SKILLS（技能）等。
- **lead_time**：前置时间违规的持续时间。
- **delay**：延迟时间违规的持续时间。

通过分析`violations`中的`cause`字段，可以精确识别是哪种约束（如最大负载、技能要求、时间窗等）导致了问题，便于调试和优化。

**Section sources**
- [violations.h](file://src/structures/vroom/solution/violations.h#L20-L37)
- [output_json.cpp](file://src/utils/output_json.cpp#L1-L40)

## 到达时间计算依据

`arrival`时间的计算基于前序步骤的离开时间和行驶时间。具体逻辑如下：

1. 起点（START）的`arrival`时间为车辆的出发时间。
2. 后续每个步骤的`arrival`时间 = 前一步骤的`departure()`时间 + 从前往后的位置间行驶时间。
3. `departure()`时间由`arrival`、`waiting_time`、`setup`和`service`共同决定。

该计算在求解过程中由算法模块完成，`Step`对象在构造时即已确定`arrival`值。

**Section sources**
- [step.h](file://src/structures/vroom/solution/step.h#L31-L31)
- [step.cpp](file://src/structures/vroom/solution/step.cpp#L44-L44)

## 已弃用字段的兼容性处理

为保持向后兼容性，代码中对已弃用字段进行了特殊处理：

- **job字段**：在`to_json`函数中，当`step_type`为JOB时，仍会输出`job`字段，其值等于`id`。代码注释明确指出该字段"Should be removed at some point"。
- **amount字段**：在`Route`和`Summary`的JSON输出中，同时保留`delivery`和已弃用的`amount`字段，确保旧版客户端仍能正常解析。

这种兼容性处理允许平滑过渡，避免因API变更导致的客户端中断。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L340-L342)
- [output_json.cpp](file://src/utils/output_json.cpp#L105-L108)