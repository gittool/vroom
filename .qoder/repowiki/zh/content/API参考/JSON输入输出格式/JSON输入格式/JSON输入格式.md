# JSON输入格式

<cite>
**本文档中引用的文件**  
- [input_parser.cpp](file://src/utils/input_parser.cpp)
- [input.h](file://src/structures/vroom/input/input.h)
- [vehicle.h](file://src/structures/vroom/vehicle.h)
- [job.h](file://src/structures/vroom/job.h)
- [time_window.h](file://src/structures/vroom/time_window.h)
- [location.h](file://src/structures/vroom/location.h)
</cite>

## 目录
1. [简介](#简介)
2. [顶级字段结构](#顶级字段结构)
3. [车辆定义](#车辆定义)
4. [任务定义](#任务定义)
5. [运输任务定义](#运输任务定义)
6. [矩阵定义](#矩阵定义)
7. [复杂嵌套结构](#复杂嵌套结构)
8. [输入验证与初始化](#输入验证与初始化)
9. [完整JSON示例](#完整json示例)
10. [解析过程与错误处理](#解析过程与错误处理)

## 简介
vroom是一个用于解决车辆路径问题（VRP）的开源求解器，它通过JSON格式接收输入数据。本文档基于`input_parser.cpp`的解析逻辑，详细描述了vroom的JSON输入格式。文档涵盖了vehicles、jobs、shipments、matrices等顶级字段的结构，解释了每个字段的数据类型、必选/可选状态、取值范围及相互关系。特别说明了profile、time windows、skills、coordinates等复杂嵌套结构的使用方式，并结合Input类的构造函数和成员变量，说明输入数据如何被验证和初始化。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [input.h](file://src/structures/vroom/input/input.h#L34-L223)

## 顶级字段结构
vroom的JSON输入由以下几个顶级字段组成：vehicles、jobs、shipments和matrices。其中vehicles字段是必选的，其他字段为可选。这些字段共同定义了车辆路径问题的所有参数。

```mermaid
flowchart TD
Root["JSON根对象"] --> Vehicles["vehicles (必选)"]
Root --> Jobs["jobs (可选)"]
Root --> Shipments["shipments (可选)"]
Root --> Matrices["matrices (可选)"]
Vehicles --> Vehicle["车辆数组"]
Jobs --> Job["任务数组"]
Shipments --> Shipment["运输任务数组"]
Matrices --> Matrix["矩阵对象"]
style Root fill:#f9f,stroke:#333
style Vehicles fill:#bbf,stroke:#333
style Jobs fill:#bbf,stroke:#333
style Shipments fill:#bbf,stroke:#333
style Matrices fill:#bbf,stroke:#333
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)

## 车辆定义
vehicles字段是一个包含车辆对象的数组。每个车辆对象定义了车辆的属性和约束条件。

### 基本属性
- **id**: 车辆的唯一标识符，必须是无符号64位整数，是必选字段。
- **profile**: 车辆的配置文件名称，字符串类型，可选字段，默认值为"default"。
- **description**: 车辆描述，字符串类型，可选字段。

### 位置属性
车辆的位置可以通过坐标或索引指定：
- **start**: 车辆的起始位置，可选字段。可以是包含经度和纬度的坐标数组，或通过start_index指定的索引。
- **end**: 车辆的结束位置，可选字段。可以是包含经度和纬度的坐标数组，或通过end_index指定的索引。
- **start_index**: 起始位置的索引，无符号整数，可选字段。
- **end_index**: 结束位置的索引，无符号整数，可选字段。

### 容量与技能
- **capacity**: 车辆的容量，整数数组，可选字段。数组长度决定了问题的维度（如重量、体积等）。
- **skills**: 车辆的技能集合，无符号整数数组，可选字段。用于匹配任务的技能要求。

### 时间约束
- **time_window**: 车辆的时间窗口，包含两个无符号整数的数组，可选字段。第一个值是开始时间，第二个值是结束时间。

### 成本参数
- **costs**: 车辆的成本参数对象，可选字段。
  - **fixed**: 固定成本，无符号整数。
  - **per_hour**: 每小时成本，无符号整数。
  - **per_km**: 每公里成本，无符号整数。

### 其他约束
- **breaks**: 车辆的休息时间数组，可选字段。
- **max_tasks**: 车辆最多可执行的任务数，无符号整数，可选字段。
- **max_travel_time**: 车辆最大行驶时间，无符号整数，可选字段。
- **max_distance**: 车辆最大行驶距离，无符号整数，可选字段。
- **speed_factor**: 速度因子，浮点数，可选字段，默认值为1.0。
- **type**: 车辆类型，字符串，可选字段。

```mermaid
classDiagram
class Vehicle {
+Id id
+optional~Location~ start
+optional~Location~ end
+string profile
+Amount capacity
+Skills skills
+TimeWindow tw
+vector~Break~ breaks
+string description
+VehicleCosts costs
+size_t max_tasks
+Duration max_travel_time
+Distance max_distance
+vector~VehicleStep~ steps
+string type_str
}
class Location {
+Index index
+optional~Coordinates~ coords
}
class TimeWindow {
+Duration start
+Duration end
}
class Break {
+Id id
+vector~TimeWindow~ tws
+Duration service
+string description
+optional~Amount~ max_load
}
class VehicleCosts {
+Cost fixed
+Cost per_hour
+Cost per_km
}
Vehicle --> Location : "has"
Vehicle --> TimeWindow : "has"
Vehicle --> Break : "has"
Vehicle --> VehicleCosts : "has"
```

**Diagram sources**
- [vehicle.h](file://src/structures/vroom/vehicle.h#L48-L154)
- [location.h](file://src/structures/vroom/location.h#L18-L54)
- [time_window.h](file://src/structures/vroom/time_window.h#L16-L32)

**Section sources**
- [vehicle.h](file://src/structures/vroom/vehicle.h#L48-L154)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L438-L497)

## 任务定义
jobs字段是一个包含任务对象的数组。每个任务对象定义了一个需要服务的地点。

### 基本属性
- **id**: 任务的唯一标识符，必须是无符号64位整数，是必选字段。
- **location**: 任务的位置，必选字段。可以是包含经度和纬度的坐标数组，或通过location_index指定的索引。
- **location_index**: 位置的索引，无符号整数，可选字段。

### 服务时间
- **service**: 服务时间，无符号整数，可选字段，默认值为0。
- **setup**: 准备时间，无符号整数，可选字段，默认值为0。
- **service_per_type**: 按车辆类型的服务时间，对象类型，可选字段。
- **setup_per_type**: 按车辆类型的准备时间，对象类型，可选字段。

### 容量变化
- **delivery**: 交付量，整数数组，可选字段。表示在该任务点卸载的货物量。
- **pickup**: 拾取量，整数数组，可选字段。表示在该任务点装载的货物量。
- **amount**: 兼容性字段，整数数组，可选字段。当没有定义pickup和delivery时，用于表示交付量。

### 约束条件
- **skills**: 任务的技能要求，无符号整数数组，可选字段。车辆必须具备这些技能才能服务此任务。
- **priority**: 优先级，无符号整数，可选字段。值越大优先级越高。
- **time_windows**: 时间窗口数组，可选字段。每个时间窗口是包含两个无符号整数的数组。

### 其他属性
- **description**: 任务描述，字符串，可选字段。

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
+TypeToDurationMap setup_per_type
+TypeToDurationMap service_per_type
}
class Location {
+Index index
+optional~Coordinates~ coords
}
class TimeWindow {
+Duration start
+Duration end
}
Job --> Location : "has"
Job --> TimeWindow : "has"
```

**Diagram sources**
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [location.h](file://src/structures/vroom/location.h#L18-L54)
- [time_window.h](file://src/structures/vroom/time_window.h#L16-L32)

**Section sources**
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L348-L375)

## 运输任务定义
shipments字段是一个包含运输任务对象的数组。每个运输任务由一个取货任务和一个送货任务组成。

### 结构
- **pickup**: 取货任务对象，必选字段。
- **delivery**: 送货任务对象，必选字段。
- **amount**: 运输量，整数数组，可选字段。同时应用于取货和送货任务。
- **skills**: 技能要求，无符号整数数组，可选字段。同时应用于取货和送货任务。
- **priority**: 优先级，无符号整数，可选字段。同时应用于取货和送货任务。

### 取货任务属性
取货任务具有与普通任务相同的属性，但其type为"pickup"。

### 送货任务属性
送货任务具有与普通任务相同的属性，但其type为"delivery"。

```mermaid
classDiagram
class Shipment {
+Job pickup
+Job delivery
+Amount amount
+Skills skills
+Priority priority
}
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
Shipment --> Job : "has pickup"
Shipment --> Job : "has delivery"
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L585-L628)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L585-L628)

## 矩阵定义
matrices字段定义了不同配置文件的距离、时间和成本矩阵。

### 结构
matrices是一个对象，其键为配置文件名称，值为包含矩阵的对象。

### 矩阵类型
每个配置文件对象可以包含以下矩阵：
- **durations**: 时间矩阵，二维无符号整数数组。
- **distances**: 距离矩阵，二维无符号整数数组。
- **costs**: 成本矩阵，二维无符号整数数组。

### 矩阵要求
- 矩阵必须是方阵（行数等于列数）。
- 所有元素必须是非负整数。
- 矩阵的大小必须与位置的数量匹配。

### 兼容性
为了向后兼容，如果存在"matrix"字段，则将其解释为"default"配置文件的持续时间矩阵。

```mermaid
erDiagram
PROFILE {
string name PK
matrix durations
matrix distances
matrix costs
}
MATRIX {
int size
array data
}
PROFILE ||--o{ MATRIX : "has"
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L630-L687)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L630-L687)

## 复杂嵌套结构
vroom的JSON输入包含多个复杂的嵌套结构，这些结构用于定义详细的约束和参数。

### Profile（配置文件）
配置文件用于区分不同类型的车辆和路线计算。每个配置文件对应一组矩阵（时间、距离、成本）。车辆通过profile字段关联到特定的配置文件。如果没有指定profile，则使用默认的"default"配置文件。

### Time Windows（时间窗口）
时间窗口用于限制任务或车辆的可用时间。时间窗口是一个包含两个无符号整数的数组，第一个值是开始时间，第二个值是结束时间。对于任务，可以定义多个时间窗口，表示任务可以在这些时间段内的任意一个时间段内被服务。

### Skills（技能）
技能系统用于匹配车辆和任务。车辆和任务都可以定义技能集合，只有当车辆的技能集合包含任务所需的所有技能时，车辆才能服务该任务。技能用无符号整数表示，形成一个集合。

### Coordinates（坐标）
坐标用于定义地理位置，由经度和纬度组成。坐标可以与索引结合使用，也可以单独使用。当使用自定义矩阵时，索引用于映射到矩阵中的位置。

```mermaid
flowchart TD
Complex["复杂嵌套结构"] --> Profile["Profile"]
Complex --> TimeWindows["Time Windows"]
Complex --> Skills["Skills"]
Complex --> Coordinates["Coordinates"]
Profile --> Usage["用于区分车辆类型和路线计算"]
Profile --> Default["默认值: default"]
TimeWindows --> Structure["[开始时间, 结束时间]"]
TimeWindows --> Multiple["可定义多个时间窗口"]
TimeWindows --> Constraint["限制服务时间"]
Skills --> VehicleSkills["车辆技能集合"]
Skills --> JobSkills["任务技能要求"]
Skills --> Matching["车辆必须包含任务的所有技能"]
Coordinates --> Structure["[经度, 纬度]"]
Coordinates --> Index["可与索引结合使用"]
Coordinates --> CustomMatrix["用于自定义矩阵映射"]
style Complex fill:#f9f,stroke:#333
style Profile fill:#bbf,stroke:#333
style TimeWindows fill:#bbf,stroke:#333
style Skills fill:#bbf,stroke:#333
style Coordinates fill:#bbf,stroke:#333
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L100-L120)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L240-L260)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L200-L220)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L50-L70)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L100-L120)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L240-L260)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L200-L220)
- [input_parser.cpp](file://src/utils/input_parser.cpp#L50-L70)

## 输入验证与初始化
vroom使用rapidjson库解析JSON输入，并在解析过程中进行严格的验证。

### 验证过程
1. 首先验证JSON语法是否正确。
2. 检查根对象是否为JSON对象。
3. 验证vehicles字段是否存在且为数组。
4. 验证每个车辆、任务和运输任务的必选字段。
5. 验证数据类型是否正确。
6. 验证数值范围是否合理。

### 初始化过程
1. 创建Input对象。
2. 设置几何信息。
3. 添加所有车辆。
4. 添加所有任务。
5. 添加所有运输任务。
6. 设置矩阵数据。
7. 进行基本检查和兼容性设置。

### 错误处理
当输入数据不符合要求时，会抛出InputException异常，并提供详细的错误信息，包括错误类型和位置。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant Parser as "输入解析器"
participant Input as "输入对象"
Client->>Parser : 提交JSON输入
Parser->>Parser : 验证JSON语法
alt 语法错误
Parser-->>Client : 返回语法错误
else 语法正确
Parser->>Parser : 验证根对象
Parser->>Parser : 验证vehicles字段
Parser->>Input : 创建Input对象
Parser->>Input : 设置几何信息
Parser->>Input : 添加车辆
Parser->>Input : 添加任务
Parser->>Input : 添加运输任务
Parser->>Input : 设置矩阵
Parser->>Input : 运行基本检查
alt 检查失败
Input-->>Client : 返回验证错误
else 检查通过
Input-->>Client : 返回成功
end
end
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [input.h](file://src/structures/vroom/input/input.h#L34-L223)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [input.h](file://src/structures/vroom/input/input.h#L34-L223)

## 完整JSON示例
以下是一个完整的vroom JSON输入示例，包含了所有可能的字段：

```json
{
  "vehicles": [
    {
      "id": 1,
      "profile": "car",
      "start": [2.3522, 48.8566],
      "end": [2.3522, 48.8566],
      "capacity": [10],
      "skills": [1, 2],
      "time_window": [28800, 64800],
      "costs": {
        "fixed": 100,
        "per_hour": 20,
        "per_km": 5
      },
      "max_tasks": 10,
      "max_travel_time": 36000,
      "max_distance": 200000,
      "speed_factor": 1.0,
      "type": "van",
      "breaks": [
        {
          "id": 1001,
          "time_windows": [[43200, 45000]],
          "service": 1800,
          "description": "Lunch break"
        }
      ]
    }
  ],
  "jobs": [
    {
      "id": 101,
      "location": [2.3522, 48.8566],
      "service": 900,
      "setup": 300,
      "delivery": [5],
      "skills": [1],
      "priority": 10,
      "time_windows": [[32400, 36000], [43200, 46800]],
      "description": "Deliver goods"
    }
  ],
  "shipments": [
    {
      "pickup": {
        "id": 201,
        "location": [2.3522, 48.8566],
        "service": 600
      },
      "delivery": {
        "id": 202,
        "location": [2.3522, 48.8566],
        "service": 600
      },
      "amount": [3],
      "skills": [1],
      "priority": 5
    }
  ],
  "matrices": {
    "car": {
      "durations": [
        [0, 1800, 2700],
        [1800, 0, 900],
        [2700, 900, 0]
      ],
      "distances": [
        [0, 15000, 22000],
        [15000, 0, 8000],
        [22000, 8000, 0]
      ]
    }
  }
}
```

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)

## 解析过程与错误处理
vroom的输入解析过程由`input_parser.cpp`文件中的`parse`函数实现，该函数使用rapidjson库进行JSON解析和验证。

### 解析步骤
1. **语法解析**: 使用rapidjson的Parse方法解析JSON字符串，如果语法错误则抛出异常。
2. **根对象验证**: 检查输入是否为JSON对象。
3. **车辆验证**: 检查vehicles字段是否存在且为非空数组。
4. **容量大小确定**: 根据第一辆车的容量确定问题的维度。
5. **车辆添加**: 遍历vehicles数组，使用`get_vehicle`函数解析每个车辆并添加到Input对象。
6. **任务添加**: 如果存在jobs字段，则遍历并使用`get_job`函数解析每个任务。
7. **运输任务添加**: 如果存在shipments字段，则遍历并解析每个运输任务。
8. **矩阵设置**: 如果存在matrices字段，则解析并设置各种矩阵。

### 错误处理机制
rapidjson库提供了详细的错误信息，包括错误类型和在输入字符串中的偏移量。vroom在捕获到解析错误时，会构造包含这些信息的错误消息。对于语义错误（如缺少必选字段、类型错误等），vroom会抛出自定义的InputException异常，并提供具体的错误描述。

### 验证规则
- 所有必选字段必须存在。
- 所有字段的类型必须正确。
- 数值必须在合理范围内（非负等）。
- 数组必须具有正确的大小和结构。
- ID必须唯一。
- 时间窗口的开始时间必须小于结束时间。

```mermaid
flowchart TD
Start["开始解析"] --> ParseSyntax["解析JSON语法"]
ParseSyntax --> SyntaxError{"语法错误?"}
SyntaxError --> |是| ReturnSyntaxError["返回语法错误"]
SyntaxError --> |否| ValidateRoot["验证根对象"]
ValidateRoot --> RootError{"根对象错误?"}
RootError --> |是| ReturnRootError["返回根对象错误"]
RootError --> |否| ValidateVehicles["验证vehicles字段"]
ValidateVehicles --> VehiclesError{"vehicles错误?"}
VehiclesError --> |是| ReturnVehiclesError["返回vehicles错误"]
VehiclesError --> |否| DetermineSize["确定容量大小"]
DetermineSize --> AddVehicles["添加车辆"]
AddVehicles --> AddJobs["添加任务"]
AddJobs --> AddShipments["添加运输任务"]
AddShipments --> SetMatrices["设置矩阵"]
SetMatrices --> RunChecks["运行基本检查"]
RunChecks --> CheckError{"检查失败?"}
CheckError --> |是| ReturnCheckError["返回检查错误"]
CheckError --> |否| Success["解析成功"]
style Start fill:#f9f,stroke:#333
style Success fill:#9f9,stroke:#333
style ReturnSyntaxError fill:#f96,stroke:#333
style ReturnRootError fill:#f96,stroke:#333
style ReturnVehiclesError fill:#f96,stroke:#333
style ReturnCheckError fill:#f96,stroke:#333
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)