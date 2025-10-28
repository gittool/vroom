# matrices字段格式

<cite>
**本文档中引用的文件**  
- [input_parser.cpp](file://src/utils/input_parser.cpp)
- [matrices.h](file://src/structures/vroom/matrices.h)
- [wrapper.h](file://src/routing/wrapper.h)
- [input.h](file://src/structures/vroom/input/input.h)
- [matrix.h](file://src/structures/generic/matrix.h)
- [typedefs.h](file://src/structures/typedefs.h)
</cite>

## 目录
1. [简介](#简介)
2. [数据结构要求](#数据结构要求)
3. [矩阵类型详解](#矩阵类型详解)
4. [配置文件映射机制](#配置文件映射机制)
5. [向后兼容处理](#向后兼容处理)
6. [路由模块集成](#路由模块集成)
7. [完整示例](#完整示例)

## 简介
本文档详细说明vroom优化引擎中`matrices`对象的JSON输入格式及其使用方式。基于`input_parser.cpp`中`get_matrix`函数的实现，解释自定义矩阵如何替代外部路由计算，并提供多模式距离时间矩阵的完整示例。

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L517-L539)
- [typedefs.h](file://src/structures/typedefs.h#L56)

## 数据结构要求
`matrices`对象中的每个矩阵必须满足严格的方阵约束和数值类型限制：

- **方阵约束**：所有矩阵必须是N×N的正方形矩阵，其中N为位置总数
- **维度一致性**：durations、distances和costs矩阵在相同profile下必须具有相同维度
- **数值类型**：所有矩阵元素必须为非负整数（uint类型）
- **索引对应**：矩阵行和列索引对应于locations数组中的位置顺序

矩阵数据通过`get_matrix`模板函数解析，该函数执行严格的验证检查：
1. 验证输入是否为数组类型
2. 检查每行长度是否等于矩阵大小
3. 确保所有元素均为无符号整数

```mermaid
flowchart TD
Start["开始解析矩阵"] --> CheckArray["检查是否为数组"]
CheckArray --> |否| ThrowError1["抛出Invalid matrix异常"]
CheckArray --> |是| GetSize["获取矩阵大小N"]
GetSize --> LoopI["遍历i从0到N-1"]
LoopI --> CheckRow["检查第i行是否为数组且长度为N"]
CheckRow --> |否| ThrowError2["抛出Unexpected matrix line length异常"]
CheckRow --> |是| LoopJ["遍历j从0到N-1"]
LoopJ --> CheckElement["检查元素[i][j]是否为无符号整数"]
CheckElement --> |否| ThrowError3["抛出Invalid matrix entry异常"]
CheckElement --> |是| StoreValue["存储matrix[i][j] = value"]
StoreValue --> ContinueJ["j++"]
ContinueJ --> |j<N| LoopJ
ContinueJ --> |j>=N| ContinueI["i++"]
ContinueI --> |i<N| LoopI
ContinueI --> |i>=N| ReturnMatrix["返回Matrix<T>对象"]
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L517-L539)
- [matrix.h](file://src/structures/generic/matrix.h#L18-L59)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L517-L539)
- [matrix.h](file://src/structures/generic/matrix.h#L18-L59)

## 矩阵类型详解
`matrices`对象支持三种类型的矩阵，每种对应不同的优化目标：

### durations矩阵
存储位置间的预计行驶时间（单位：秒），用于时间敏感型优化。

**数据格式要求：**
- 元素类型：UserDuration（uint32_t）
- 对角线元素：应为0（同一位置间时间为0）
- 对称性：可为非对称矩阵（考虑单行道等因素）

### distances矩阵
存储位置间的实际行驶距离（单位：米），用于距离敏感型优化。

**数据格式要求：**
- 元素类型：UserDistance（uint32_t）
- 单位一致性：所有值必须统一使用米作为单位
- 精度要求：整数表示，不支持小数

### costs矩阵
存储位置间的综合成本，用于复杂成本模型优化。

**数据格式要求：**
- 元素类型：UserCost（uint32_t）
- 成本计算：当提供自定义成本矩阵时，车辆的per_hour值必须为默认值
- 优先级：若同时提供durations和costs矩阵，以costs为准

```mermaid
classDiagram
class Matrix~T~ {
+size_t n
+vector~T~ data
+T* operator[](size_t i)
+const T* operator[](size_t i) const
+size_t size() const
+Matrix~T~ get_sub_matrix(vector~Index~& indices) const
}
class Matrices {
+Matrix~UserDuration~ durations
+Matrix~UserDistance~ distances
+Matrices(size_t n)
}
Matrix~UserDuration~ <|-- durations_matrix : "实例化"
Matrix~UserDistance~ <|-- distances_matrix : "实例化"
Matrix~UserCost~ <|-- costs_matrix : "实例化"
Matrices "1" *-- "1" durations_matrix : 包含
Matrices "1" *-- "1" distances_matrix : 包含
```

**Diagram sources**
- [matrices.h](file://src/structures/vroom/matrices.h#L14-L19)
- [matrix.h](file://src/structures/generic/matrix.h#L18-L59)

**Section sources**
- [matrices.h](file://src/structures/vroom/matrices.h#L14-L19)
- [typedefs.h](file://src/structures/typedefs.h#L56)

## 配置文件映射机制
`matrices`对象采用profile-based映射机制，实现多模式路由支持：

### profile与矩阵的映射
每个矩阵集合通过profile名称进行标识，与车辆的profile属性相匹配：
- **car**：汽车模式矩阵
- **bike**：自行车模式矩阵  
- **foot**：步行模式矩阵

当车辆未指定profile时，默认使用`DEFAULT_PROFILE`（值为"car"）。

### 默认配置回退逻辑
系统遵循以下优先级顺序确定使用的矩阵：
1. 查找与车辆profile完全匹配的矩阵
2. 若未找到，使用`DEFAULT_PROFILE`对应的矩阵
3. 若仍不存在，则调用外部路由引擎动态计算

```mermaid
sequenceDiagram
participant Vehicle as 车辆
participant Input as 输入解析器
participant Matrix as 矩阵存储
Vehicle->>Input : 提交包含profile的请求
Input->>Matrix : 查询profile匹配的矩阵
alt 找到匹配矩阵
Matrix-->>Input : 返回对应矩阵
Input-->>Vehicle : 使用自定义矩阵
else 未找到匹配
Matrix-->>Input : 无匹配结果
Input->>Matrix : 查询DEFAULT_PROFILE("car")矩阵
alt 找到默认矩阵
Matrix-->>Input : 返回默认矩阵
Input-->>Vehicle : 使用默认矩阵
else 未找到默认矩阵
Matrix-->>Input : 无结果
Input->>Routing : 调用外部路由引擎计算
end
end
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [wrapper.h](file://src/routing/wrapper.h#L30)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [typedefs.h](file://src/structures/typedefs.h#L56)

## 向后兼容处理
为保持与旧版本的兼容性，系统实现了以下兼容机制：

### 旧版matrix字段处理
当输入JSON中存在`matrix`字段但不存在`matrices`对象时：
- 系统将`matrix`字段解释为`matrices.DEFAULT_PROFILE.durations`
- 自动映射到默认汽车模式的时间矩阵
- 仅支持时间矩阵，不支持距离或成本矩阵

### 兼容性检查规则
- 若同时存在`matrices`和`matrix`字段，优先使用`matrices`
- `matrix`字段必须是有效的方阵且元素为无符号整数
- 使用`matrix`字段时，无法指定其他profile或矩阵类型

```mermaid
flowchart TD
Start["解析输入JSON"] --> HasMatrices["检查是否存在matrices对象"]
HasMatrices --> |是| ProcessMatrices["处理matrices对象"]
HasMatrices --> |否| HasMatrix["检查是否存在matrix字段"]
HasMatrix --> |是| ValidateMatrix["验证matrix字段有效性"]
ValidateMatrix --> IsArray["检查是否为数组"]
IsArray --> |否| ThrowError["抛出Invalid matrix异常"]
IsArray --> |是| CheckSquare["检查是否为方阵"]
CheckSquare --> |否| ThrowError
CheckSquare --> |是| CheckValues["检查元素是否为无符号整数"]
CheckValues --> |否| ThrowError
CheckValues --> |是| MapToDefault["映射到matrices.car.durations"]
MapToDefault --> ProcessMatrices
ProcessMatrices --> End["完成矩阵解析"]
```

**Diagram sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [input.h](file://src/structures/vroom/input/input.h#L154-L160)

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [input.h](file://src/structures/vroom/input/input.h#L154-L160)

## 路由模块集成
自定义矩阵通过路由模块的调用机制替代外部路由引擎计算：

### 替代机制
当为特定profile提供了完整的durations和distances矩阵时：
- 系统跳过对外部路由服务（如OSRM、Valhalla）的HTTP调用
- 直接使用预计算的矩阵数据进行优化计算
- 显著减少网络延迟和API调用成本

### 接口调用流程
1. `Input::set_durations_matrix()`设置时间矩阵
2. `Input::set_distances_matrix()`设置距离矩阵
3. `Input::set_costs_matrix()`设置成本矩阵（可选）
4. 在求解时，`CostWrapper`类优先使用自定义矩阵

```mermaid
graph TB
subgraph "输入层"
A[JSON输入] --> B[InputParser]
end
subgraph "数据层"
B --> C{存在matrices?}
C --> |是| D[解析自定义矩阵]
C --> |否| E[检查matrix字段]
E --> |存在| F[映射到默认矩阵]
E --> |不存在| G[标记需外部计算]
end
subgraph "路由层"
D --> H[存储到_durations_matrices]
D --> I[存储到_distances_matrices]
F --> H
F --> I
G --> J[调用RoutingWrapper]
J --> K[OSRM/Valhalla等]
K --> L[获取实际路线数据]
L --> H
L --> I
end
subgraph "优化层"
H --> M[CostWrapper]
I --> M
M --> N[VRP求解器]
end
```

**Diagram sources**
- [input.h](file://src/structures/vroom/input/input.h#L154-L160)
- [wrapper.h](file://src/routing/wrapper.h#L30)
- [cost_wrapper.h](file://src/structures/vroom/cost_wrapper.h#L45-L50)

**Section sources**
- [input.h](file://src/structures/vroom/input/input.h#L154-L160)
- [wrapper.h](file://src/routing/wrapper.h#L30)

## 完整示例
以下是一个包含多模式（car/bike）距离时间矩阵的完整JSON示例：

```json
{
  "vehicles": [
    {
      "id": 0,
      "profile": "car",
      "start": [2.3526, 48.8604],
      "end": [2.3526, 48.8604]
    },
    {
      "id": 1,
      "profile": "bike",
      "start": [2.3526, 48.8604],
      "end": [2.3526, 48.8604]
    }
  ],
  "jobs": [
    {
      "id": 1,
      "location": [2.3522, 48.8658]
    },
    {
      "id": 2,
      "location": [2.3605, 48.8584]
    }
  ],
  "matrices": {
    "car": {
      "durations": [
        [0, 300, 450],
        [300, 0, 600],
        [450, 600, 0]
      ],
      "distances": [
        [0, 2500, 3800],
        [2500, 0, 5200],
        [3800, 5200, 0]
      ]
    },
    "bike": {
      "durations": [
        [0, 600, 900],
        [600, 0, 1200],
        [900, 1200, 0]
      ],
      "distances": [
        [0, 2500, 3800],
        [2500, 0, 5200],
        [3800, 5200, 0]
      ]
    }
  }
}
```

此示例展示了：
- 两个车辆分别使用car和bike profile
- 为每个profile提供了完整的durations和distances矩阵
- 3×3方阵对应起始点和两个任务点
- 所有数值均为非负整数，符合格式要求

**Section sources**
- [input_parser.cpp](file://src/utils/input_parser.cpp#L541-L687)
- [libvroom.cpp](file://libvroom_examples/libvroom.cpp#L228-L282)