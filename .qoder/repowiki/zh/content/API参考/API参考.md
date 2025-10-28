# API参考

<cite>
**本文档中引用的文件**   
- [input.h](file://src/structures/vroom/input/input.h)
- [solution.h](file://src/structures/vroom/solution/solution.h)
- [input_parser.cpp](file://src/utils/input_parser.cpp)
- [output_json.cpp](file://src/utils/output_json.cpp)
- [route.h](file://src/structures/vroom/solution/route.h)
- [step.h](file://src/structures/vroom/solution/step.h)
- [summary.h](file://src/structures/vroom/solution/summary.h)
- [violations.h](file://src/structures/vroom/solution/violations.h)
- [computing_times.h](file://src/structures/vroom/solution/computing_times.h)
</cite>

## 目录
1. [简介](#简介)
2. [C++ API参考](#c-api参考)
3. [JSON API参考](#json-api参考)
4. [数据验证](#数据验证)
5. [完整示例](#完整示例)

## 简介
vroom是一个用于解决车辆路径问题（VRP）的开源库，提供C++库接口和JSON输入/输出格式。本API参考文档详细描述了vroom的核心功能，包括Input和Solution类的公共方法、构造函数和数据成员，以及JSON API的完整模式。文档还解释了使用rapidjson库进行数据验证的过程，并提供了输入和输出的完整示例。

## C++ API参考

### Input类
Input类是vroom库的核心类，用于构建和配置车辆路径问题实例。它包含车辆、任务、货物和矩阵等数据结构。

#### 构造函数
```cpp
Input(io::Servers servers = {}, ROUTER router = ROUTER::OSRM, bool apply_TSPFix = false);
```
创建一个新的Input实例，可选地指定服务器、路由器和TSP修复标志。

#### 公共方法
- `void add_job(const Job& job)`：添加一个任务到问题实例。
- `void add_shipment(const Job& pickup, const Job& delivery)`：添加一个货物（包含取货和送货任务）到问题实例。
- `void add_vehicle(const Vehicle& vehicle)`：添加一个车辆到问题实例。
- `void set_durations_matrix(const std::string& profile, Matrix<UserDuration>&& m)`：为指定的配置文件设置持续时间矩阵。
- `void set_distances_matrix(const std::string& profile, Matrix<UserDistance>&& m)`：为指定的配置文件设置距离矩阵。
- `void set_costs_matrix(const std::string& profile, Matrix<UserCost>&& m)`：为指定的配置文件设置成本矩阵。
- `void set_geometry(bool geometry)`：设置是否生成几何数据。
- `Solution solve(unsigned exploration_level, unsigned nb_thread, const Timeout& timeout = Timeout(), const std::vector<HeuristicParameters>& h_param = std::vector<HeuristicParameters>())`：求解问题并返回解决方案。
- `Solution check(unsigned nb_thread)`：检查问题实例的有效性并返回解决方案。

#### 数据成员
- `std::vector<Job> jobs`：问题实例中的任务列表。
- `std::vector<Vehicle> vehicles`：问题实例中的车辆列表。
- `std::unordered_map<Id, Index> job_id_to_rank`：任务ID到其在jobs向量中索引的映射。
- `std::unordered_map<Id, Index> pickup_id_to_rank`：取货任务ID到其在jobs向量中索引的映射。
- `std::unordered_map<Id, Index> delivery_id_to_rank`：送货任务ID到其在jobs向量中索引的映射。
- `std::vector<std::vector<Index>> compatible_vehicles_for_job`：每个任务的兼容车辆列表。

**Section sources**
- [input.h](file://src/structures/vroom/input/input.h#L34-L223)

### Solution类
Solution类表示车辆路径问题的解决方案，包含路线、摘要和未分配任务等信息。

#### 构造函数
```cpp
Solution(const Amount& zero_amount, std::vector<Route>&& routes, std::vector<Job>&& unassigned);
```
使用零数量、路线和未分配任务创建一个新的Solution实例。

#### 数据成员
- `Summary summary`：解决方案的摘要信息。
- `std::vector<Route> routes`：车辆的路线列表。
- `std::vector<Job> unassigned`：未分配的任务列表。

**Section sources**
- [solution.h](file://src/structures/vroom/solution/solution.h#L21-L29)

### Route类
Route类表示单个车辆的路线，包含步骤、成本、持续时间等信息。

#### 构造函数
```cpp
Route(Id vehicle, std::vector<Step>&& steps, UserCost cost, UserDuration duration, UserDistance distance, UserDuration setup, UserDuration service, UserDuration waiting_time, Priority priority, Amount delivery, Amount pickup, std::string profile, std::string description, Violations&& violations = Violations(0, 0));
```
使用车辆ID、步骤、成本等参数创建一个新的Route实例。

#### 数据成员
- `Id vehicle`：车辆的ID。
- `std::vector<Step> steps`：路线中的步骤列表。
- `UserCost cost`：路线的总成本。
- `UserDuration duration`：路线的总持续时间。
- `UserDistance distance`：路线的总距离。
- `UserDuration setup`：路线的总设置时间。
- `UserDuration service`：路线的总服务时间。
- `UserDuration waiting_time`：路线的总等待时间。
- `Priority priority`：路线的优先级。
- `Amount delivery`：路线的交付数量。
- `Amount pickup`：路线的取货数量。
- `std::string profile`：路线的配置文件。
- `std::string description`：路线的描述。
- `Violations violations`：路线的违规信息。
- `std::string geometry`：路线的几何数据（如折线编码）。

**Section sources**
- [route.h](file://src/structures/vroom/solution/route.h#L19-L55)

### Step类
Step类表示路线中的单个步骤，可以是开始、结束、任务或休息。

#### 构造函数
```cpp
Step(STEP_TYPE type, Location location, Amount load);
Step(const Job& job, UserDuration setup, UserDuration service, Amount load);
Step(const Break& b, Amount load);
```
根据步骤类型创建一个新的Step实例。

#### 数据成员
- `const STEP_TYPE step_type`：步骤的类型（开始、结束、任务、休息）。
- `const std::optional<JOB_TYPE> job_type`：任务类型（单个任务、取货、送货）。
- `const std::optional<Location> location`：步骤的位置。
- `const Id id`：步骤的ID。
- `UserDuration setup`：步骤的设置时间。
- `UserDuration service`：步骤的服务时间。
- `const Amount load`：步骤的负载。
- `const std::string description`：步骤的描述。
- `UserDuration arrival`：到达时间。
- `UserDuration duration`：持续时间。
- `UserDuration waiting_time`：等待时间。
- `UserDistance distance`：距离。
- `Violations violations`：违规信息。

**Section sources**
- [step.h](file://src/structures/vroom/solution/step.h#L21-L50)

### Summary类
Summary类表示解决方案的摘要信息，包括总成本、路线数、未分配任务数等。

#### 构造函数
```cpp
Summary(unsigned routes, unsigned unassigned, const Amount& zero_amount);
```
使用路线数、未分配任务数和零数量创建一个新的Summary实例。

#### 数据成员
- `UserCost cost`：总成本。
- `const unsigned routes`：路线数。
- `const unsigned unassigned`：未分配任务数。
- `Amount delivery`：总交付数量。
- `Amount pickup`：总取货数量。
- `UserDuration setup`：总设置时间。
- `UserDuration service`：总服务时间。
- `Priority priority`：总优先级。
- `UserDuration duration`：总持续时间。
- `UserDuration waiting_time`：总等待时间。
- `UserDistance distance`：总距离。
- `ComputingTimes computing_times`：计算时间。
- `Violations violations`：违规信息。

**Section sources**
- [summary.h](file://src/structures/vroom/solution/summary.h#L21-L44)

### Violations类
Violations类表示解决方案中的违规信息，包括延迟、超载等。

#### 构造函数
```cpp
Violations(UserDuration lead_time, UserDuration delay, std::unordered_set<VIOLATION>&& types = std::unordered_set<VIOLATION>());
```
使用提前时间、延迟时间和违规类型创建一个新的Violations实例。

#### 数据成员
- `UserDuration lead_time`：提前时间。
- `UserDuration delay`：延迟时间。
- `std::unordered_set<VIOLATION> types`：违规类型集合。

**Section sources**
- [violations.h](file://src/structures/vroom/solution/violations.h#L21-L37)

### ComputingTimes类
ComputingTimes类表示计算时间，包括加载、求解和路由时间。

#### 构造函数
```cpp
ComputingTimes();
```
创建一个新的ComputingTimes实例。

#### 数据成员
- `UserDuration loading`：加载时间（毫秒）。
- `UserDuration solving`：求解时间（毫秒）。
- `UserDuration routing`：路由时间（毫秒）。

**Section sources**
- [computing_times.h](file://src/structures/vroom/solution/computing_times.h#L21-L28)

## JSON API参考

### 输入JSON模式
输入JSON对象包含车辆、任务、货物和矩阵等信息。

#### 根对象
- `vehicles`：车辆数组。
- `jobs`：任务数组。
- `shipments`：货物数组。
- `matrices`：矩阵对象。
- `matrix`：持续时间矩阵（用于向后兼容）。

#### 车辆对象
- `id`：车辆的ID（必需）。
- `profile`：车辆的配置文件（可选，默认为"default"）。
- `start`：车辆的起始位置（可选）。
- `start_index`：车辆起始位置的索引（可选）。
- `end`：车辆的结束位置（可选）。
- `end_index`：车辆结束位置的索引（可选）。
- `capacity`：车辆的容量（可选）。
- `skills`：车辆的技能（可选）。
- `time_window`：车辆的时间窗口（可选）。
- `breaks`：车辆的休息列表（可选）。
- `description`：车辆的描述（可选）。
- `costs`：车辆的成本（可选）。
- `speed_factor`：车辆的速度因子（可选，默认为1.0）。
- `max_tasks`：车辆的最大任务数（可选）。
- `max_travel_time`：车辆的最大行驶时间（可选）。
- `max_distance`：车辆的最大行驶距离（可选）。
- `steps`：车辆的初始步骤列表（可选）。
- `type`：车辆的类型（可选）。

#### 任务对象
- `id`：任务的ID（必需）。
- `location`：任务的位置（必需）。
- `location_index`：任务位置的索引（可选）。
- `service`：任务的服务时间（可选，默认为0）。
- `setup`：任务的设置时间（可选，默认为0）。
- `delivery`：任务的交付数量（可选）。
- `pickup`：任务的取货数量（可选）。
- `skills`：任务的技能（可选）。
- `priority`：任务的优先级（可选，默认为0）。
- `time_windows`：任务的时间窗口列表（可选）。
- `description`：任务的描述（可选）。
- `setup_per_type`：按车辆类型划分的设置时间（可选）。
- `service_per_type`：按车辆类型划分的服务时间（可选）。

#### 货物对象
- `pickup`：取货任务对象（必需）。
- `delivery`：送货任务对象（必需）。
- `amount`：货物的数量（可选，用于向后兼容）。
- `skills`：货物的技能（可选）。
- `priority`：货物的优先级（可选，默认为0）。

#### 矩阵对象
- `durations`：持续时间矩阵。
- `distances`：距离矩阵。
- `costs`：成本矩阵。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)

### 输出JSON模式
输出JSON对象包含代码、摘要、未分配任务和路线等信息。

#### 根对象
- `code`：状态码（0表示成功）。
- `summary`：解决方案的摘要。
- `unassigned`：未分配的任务列表。
- `routes`：路线列表。

#### 摘要对象
- `cost`：总成本。
- `routes`：路线数。
- `unassigned`：未分配任务数。
- `delivery`：总交付数量。
- `pickup`：总取货数量。
- `setup`：总设置时间。
- `service`：总服务时间。
- `duration`：总持续时间。
- `waiting_time`：总等待时间。
- `priority`：总优先级。
- `distance`：总距离（如果请求）。
- `violations`：违规信息列表。
- `computing_times`：计算时间。

#### 未分配任务对象
- `id`：任务的ID。
- `location`：任务的位置（如果提供）。
- `location_index`：任务位置的索引（如果提供）。
- `type`：任务的类型（"job"、"pickup"、"delivery"）。
- `description`：任务的描述（如果提供）。

#### 路线对象
- `vehicle`：车辆的ID。
- `cost`：路线的总成本。
- `description`：路线的描述（如果提供）。
- `delivery`：路线的交付数量。
- `pickup`：路线的取货数量。
- `setup`：路线的总设置时间。
- `service`：路线的总服务时间。
- `duration`：路线的总持续时间。
- `waiting_time`：路线的总等待时间。
- `priority`：路线的优先级。
- `distance`：路线的总距离（如果请求）。
- `steps`：路线中的步骤列表。
- `violations`：路线的违规信息列表。
- `geometry`：路线的几何数据（如果请求）。

#### 步骤对象
- `type`：步骤的类型（"start"、"end"、"job"、"pickup"、"delivery"、"break"）。
- `location`：步骤的位置（如果提供）。
- `location_index`：步骤位置的索引（如果提供）。
- `id`：步骤的ID（如果是任务或休息）。
- `description`：步骤的描述（如果提供）。
- `setup`：步骤的设置时间。
- `service`：步骤的服务时间。
- `waiting_time`：步骤的等待时间。
- `load`：步骤的负载。
- `arrival`：到达时间。
- `duration`：持续时间。
- `violations`：步骤的违规信息列表。
- `distance`：距离（如果请求）。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)

## 数据验证
vroom使用rapidjson库解析和验证输入JSON数据。数据验证过程包括检查JSON对象的结构、类型和值的有效性。

### 输入验证
输入验证在`vroom::io::parse`函数中执行，该函数检查输入JSON对象的结构和值。验证过程包括：
- 检查根对象是否为JSON对象。
- 检查车辆数组是否存在且不为空。
- 检查每个车辆对象的ID是否存在且为无符号整数。
- 检查每个任务对象的ID是否存在且为无符号整数。
- 检查每个货物对象的取货和送货任务是否存在。
- 验证位置坐标是否为数字数组。
- 验证时间窗口是否为包含两个无符号整数的数组。
- 验证矩阵是否为方阵且所有元素为无符号整数。

如果输入数据无效，`parse`函数会抛出`InputException`异常，其中包含错误消息和解析错误的偏移量。

### 输出生成
输出JSON对象在`vroom::io::to_json`函数中生成。该函数将Solution对象转换为rapidjson::Document对象，然后使用rapidjson::Writer将其序列化为JSON字符串。输出生成过程包括：
- 将Solution对象的摘要、未分配任务和路线转换为JSON对象。
- 将Route对象的步骤、成本、持续时间等信息转换为JSON数组和对象。
- 将Step对象的类型、位置、ID等信息转换为JSON属性。
- 如果请求，包含距离和几何数据。

生成的JSON字符串可以通过标准输出或文件输出。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)

## 完整示例

### 输入JSON示例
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
      "time_window": [32400, 43200]
    }
  ],
  "jobs": [
    {
      "id": 1,
      "location": [2.3522, 48.8566],
      "service": 300,
      "delivery": [5],
      "time_windows": [[36000, 39600]]
    },
    {
      "id": 2,
      "location": [2.3522, 48.8566],
      "service": 300,
      "pickup": [3],
      "time_windows": [[39600, 43200]]
    }
  ],
  "shipments": [
    {
      "pickup": {
        "id": 3,
        "location": [2.3522, 48.8566],
        "service": 300
      },
      "delivery": {
        "id": 4,
        "location": [2.3522, 48.8566],
        "service": 300
      },
      "amount": [2],
      "priority": 10
    }
  ],
  "matrices": {
    "car": {
      "durations": [
        [0, 300, 600],
        [300, 0, 300],
        [600, 300, 0]
      ],
      "distances": [
        [0, 2000, 4000],
        [2000, 0, 2000],
        [4000, 2000, 0]
      ]
    }
  }
}
```

### 输出JSON示例
```json
{
  "code": 0,
  "summary": {
    "cost": 1200,
    "routes": 1,
    "unassigned": 0,
    "delivery": [5],
    "pickup": [3],
    "setup": 0,
    "service": 900,
    "duration": 2100,
    "waiting_time": 0,
    "priority": 10,
    "distance": 6000,
    "violations": [],
    "computing_times": {
      "loading": 10,
      "solving": 100,
      "routing": 5
    }
  },
  "unassigned": [],
  "routes": [
    {
      "vehicle": 1,
      "cost": 1200,
      "delivery": [5],
      "pickup": [3],
      "setup": 0,
      "service": 900,
      "duration": 2100,
      "waiting_time": 0,
      "priority": 10,
      "distance": 6000,
      "steps": [
        {
          "type": "start",
          "location": [2.3522, 48.8566],
          "setup": 0,
          "service": 0,
          "waiting_time": 0,
          "load": [0],
          "arrival": 32400,
          "duration": 0,
          "violations": []
        },
        {
          "type": "job",
          "location": [2.3522, 48.8566],
          "id": 1,
          "setup": 0,
          "service": 300,
          "waiting_time": 0,
          "load": [5],
          "arrival": 32400,
          "duration": 300,
          "violations": []
        },
        {
          "type": "pickup",
          "location": [2.3522, 48.8566],
          "id": 3,
          "setup": 0,
          "service": 300,
          "waiting_time": 0,
          "load": [7],
          "arrival": 32700,
          "duration": 300,
          "violations": []
        },
        {
          "type": "delivery",
          "location": [2.3522, 48.8566],
          "id": 4,
          "setup": 0,
          "service": 300,
          "waiting_time": 0,
          "load": [5],
          "arrival": 33000,
          "duration": 300,
          "violations": []
        },
        {
          "type": "job",
          "location": [2.3522, 48.8566],
          "id": 2,
          "setup": 0,
          "service": 300,
          "waiting_time": 0,
          "load": [2],
          "arrival": 33300,
          "duration": 300,
          "violations": []
        },
        {
          "type": "end",
          "location": [2.3522, 48.8566],
          "setup": 0,
          "service": 0,
          "waiting_time": 0,
          "load": [2],
          "arrival": 33600,
          "duration": 0,
          "violations": []
        }
      ],
      "violations": [],
      "geometry": "abc123"
    }
  ]
}
```

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)