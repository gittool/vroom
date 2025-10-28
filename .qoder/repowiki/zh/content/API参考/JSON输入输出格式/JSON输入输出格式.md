# JSON输入输出格式

<cite>
**本文档中引用的文件**   
- [input_parser.cpp](file://src/utils/input_parser.cpp)
- [output_json.cpp](file://src/utils/output_json.cpp)
- [input.h](file://src/structures/vroom/input/input.h)
- [solution.h](file://src/structures/vroom/solution/solution.h)
- [vehicle.h](file://src/structures/vroom/vehicle.h)
- [job.h](file://src/structures/vroom/job.h)
- [route.h](file://src/structures/vroom/solution/route.h)
- [step.h](file://src/structures/vroom/solution/step.h)
- [time_window.h](file://src/structures/vroom/time_window.h)
- [location.h](file://src/structures/vroom/location.h)
- [amount.h](file://src/structures/vroom/amount.h)
- [summary.h](file://src/structures/vroom/solution/summary.h)
</cite>

## 目录
1. [输入JSON结构](#输入json结构)
2. [输出JSON结构](#输出json结构)
3. [完整示例](#完整示例)
4. [验证与错误处理](#验证与错误处理)

## 输入JSON结构

输入JSON的解析逻辑主要在`input_parser.cpp`中实现，定义了车辆、任务、货物和矩阵等顶级字段的结构。

### 顶级字段
输入JSON必须包含以下顶级字段：
- `vehicles`：车辆数组，必填
- `jobs`：任务数组，可选
- `shipments`：货物数组，可选
- `matrices`：矩阵对象，可选
- `matrix`：矩阵数组（已弃用），可选

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L300-L350)

### 车辆结构
车辆对象包含以下字段：
- `id`：车辆ID，必填，无符号64位整数
- `profile`：配置文件名称，可选，字符串，默认为"default"
- `start`：起始位置坐标，可选，包含经度和纬度的数组
- `start_index`：起始位置索引，可选，无符号整数
- `end`：结束位置坐标，可选，包含经度和纬度的数组
- `end_index`：结束位置索引，可选，无符号整数
- `capacity`：容量，可选，无符号整数数组
- `skills`：技能，可选，无符号整数数组
- `time_window`：时间窗口，可选，包含开始和结束时间的数组
- `breaks`：休息，可选，休息对象数组
- `description`：描述，可选，字符串
- `costs`：成本，可选，包含`fixed`、`per_hour`、`per_km`的对象
- `speed_factor`：速度因子，可选，浮点数，默认为1.0
- `max_tasks`：最大任务数，可选，无符号整数
- `max_travel_time`：最大行驶时间，可选，无符号整数
- `max_distance`：最大行驶距离，可选，无符号整数
- `steps`：步骤，可选，步骤对象数组
- `type`：类型，可选，字符串

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L200-L290)
- [vehicle.h](file://src/structures/vroom/vehicle.h#L30-L150)

### 任务结构
任务对象包含以下字段：
- `id`：任务ID，必填，无符号64位整数
- `location`：位置坐标，必填，包含经度和纬度的数组
- `location_index`：位置索引，可选，无符号整数
- `service`：服务时间，可选，无符号整数，默认为0
- `setup`：准备时间，可选，无符号整数，默认为0
- `delivery`：交付量，可选，无符号整数数组
- `pickup`：取件量，可选，无符号整数数组
- `skills`：技能，可选，无符号整数数组
- `priority`：优先级，可选，无符号整数，默认为0
- `time_windows`：时间窗口，可选，包含多个时间窗口对象的数组
- `description`：描述，可选，字符串
- `setup_per_type`：按类型划分的准备时间，可选，对象
- `service_per_type`：按类型划分的服务时间，可选，对象

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L150-L190)
- [job.h](file://src/structures/vroom/job.h#L20-L70)

### 货物结构
货物对象包含以下字段：
- `id`：货物ID，必填
- `pickup`：取件任务，必填，任务对象
- `delivery`：交付任务，必填，任务对象
- `amount`：数量，可选，无符号整数数组（用于向后兼容）
- `skills`：技能，可选，无符号整数数组
- `priority`：优先级，可选，无符号整数

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L290-L300)

### 矩阵结构
矩阵对象包含以配置文件名称为键的对象，每个对象包含：
- `durations`：持续时间矩阵，二维无符号整数数组
- `distances`：距离矩阵，二维无符号整数数组
- `costs`：成本矩阵，二维无符号整数数组

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L340-L350)

## 输出JSON结构

输出JSON的序列化过程在`output_json.cpp`中实现，包含路线、步骤、摘要和未分配任务等字段。

### 顶级字段
输出JSON包含以下顶级字段：
- `code`：状态码，整数，0表示成功
- `summary`：摘要对象
- `unassigned`：未分配任务数组
- `routes`：路线数组

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L50-L70)

### 摘要结构
摘要对象包含以下字段：
- `cost`：总成本，整数
- `routes`：路线数量，整数
- `unassigned`：未分配任务数量，整数
- `delivery`：总交付量，无符号整数数组
- `pickup`：总取件量，无符号整数数组
- `setup`：总准备时间，无符号整数
- `service`：总服务时间，无符号整数
- `duration`：总持续时间，无符号整数
- `waiting_time`：总等待时间，无符号整数
- `priority`：总优先级，无符号整数
- `distance`：总距离，无符号整数（当`report_distances`为true时）
- `violations`：违规数组
- `computing_times`：计算时间对象

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L150-L180)
- [summary.h](file://src/structures/vroom/solution/summary.h#L20-L40)

### 路线结构
路线对象包含以下字段：
- `vehicle`：车辆ID，整数
- `cost`：路线成本，整数
- `description`：描述，字符串
- `delivery`：路线交付量，无符号整数数组
- `pickup`：路线取件量，无符号整数数组
- `setup`：路线准备时间，无符号整数
- `service`：路线服务时间，无符号整数
- `duration`：路线持续时间，无符号整数
- `waiting_time`：路线等待时间，无符号整数
- `priority`：路线优先级，无符号整数
- `distance`：路线距离，无符号整数（当`report_distances`为true时）
- `steps`：步骤数组
- `violations`：违规数组
- `geometry`：几何形状，字符串（包含编码的路线几何）

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L200-L230)
- [route.h](file://src/structures/vroom/solution/route.h#L20-L55)

### 步骤结构
步骤对象包含以下字段：
- `type`：类型，字符串（"start"、"end"、"job"、"pickup"、"delivery"、"break"）
- `description`：描述，字符串
- `location`：位置坐标，包含经度和纬度的数组
- `location_index`：位置索引，无符号整数
- `id`：ID，整数（对于任务和休息步骤）
- `job`：任务ID，整数（已弃用，使用`id`）
- `setup`：准备时间，无符号整数
- `service`：服务时间，无符号整数
- `waiting_time`：等待时间，无符号整数
- `load`：负载，无符号整数数组
- `arrival`：到达时间，无符号整数
- `duration`：持续时间，无符号整数
- `distance`：距离，无符号整数（当`report_distances`为true时）
- `violations`：违规数组

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L250-L290)
- [step.h](file://src/structures/vroom/solution/step.h#L20-L45)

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
      "time_window": [32400, 61200],
      "breaks": [
        {
          "id": 100,
          "time_windows": [[43200, 45000]],
          "service": 1800
        }
      ]
    }
  ],
  "jobs": [
    {
      "id": 10,
      "location": [2.3530, 48.8570],
      "service": 900,
      "delivery": [5],
      "time_windows": [[36000, 43200]]
    }
  ],
  "shipments": [
    {
      "pickup": {
        "id": 20,
        "location": [2.3540, 48.8580],
        "service": 600
      },
      "delivery": {
        "id": 21,
        "location": [2.3550, 48.8590],
        "service": 600
      },
      "amount": [3]
    }
  ],
  "matrices": {
    "car": {
      "durations": [
        [0, 300, 400, 500],
        [300, 0, 200, 350],
        [400, 200, 0, 250],
        [500, 350, 250, 0]
      ],
      "distances": [
        [0, 2500, 3200, 4100],
        [2500, 0, 1800, 2900],
        [3200, 1800, 0, 2100],
        [4100, 2900, 2100, 0]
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
    "cost": 1500,
    "routes": 1,
    "unassigned": 0,
    "delivery": [8],
    "pickup": [3],
    "setup": 0,
    "service": 2100,
    "duration": 3000,
    "waiting_time": 0,
    "priority": 0,
    "distance": 6700,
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
      "cost": 1500,
      "delivery": [8],
      "pickup": [3],
      "setup": 0,
      "service": 2100,
      "duration": 3000,
      "waiting_time": 0,
      "priority": 0,
      "distance": 6700,
      "steps": [
        {
          "type": "start",
          "location": [2.3522, 48.8566],
          "arrival": 32400,
          "duration": 0
        },
        {
          "type": "job",
          "id": 10,
          "location": [2.3530, 48.8570],
          "arrival": 32700,
          "service": 900,
          "duration": 300,
          "load": [5]
        },
        {
          "type": "pickup",
          "id": 20,
          "location": [2.3540, 48.8580],
          "arrival": 33300,
          "service": 600,
          "duration": 300,
          "load": [8]
        },
        {
          "type": "delivery",
          "id": 21,
          "location": [2.3550, 48.8590],
          "arrival": 34150,
          "service": 600,
          "duration": 250,
          "load": [5]
        },
        {
          "type": "break",
          "id": 100,
          "location": [2.3550, 48.8590],
          "arrival": 43200,
          "service": 1800,
          "duration": 0
        },
        {
          "type": "end",
          "location": [2.3522, 48.8566],
          "arrival": 45700,
          "duration": 500
        }
      ],
      "violations": [],
      "geometry": "encoded_polyline_string"
    }
  ]
}
```

## 验证与错误处理

### RapidJSON验证规则
RapidJSON库在解析过程中执行以下验证规则：
- 检查JSON语法有效性
- 验证数据类型（数组、对象、数字、字符串等）
- 检查必填字段是否存在
- 验证数值范围和格式

### 错误处理机制
当输入JSON无效时，系统会抛出`InputException`异常，包含详细的错误信息：
- 语法错误：提供错误类型和偏移量
- 类型错误：指出无效的字段值类型
- 必填字段缺失：标识缺失的必填字段
- 数值范围错误：说明超出有效范围的值

错误响应包含以下字段：
- `code`：错误代码，非零整数
- `error`：错误描述，字符串

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L300-L320)
- [output_json.cpp](file://src/utils/output_json.cpp#L90-L110)