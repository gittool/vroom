# 旅行商问题 (TSP)

<cite>
**本文档中引用的文件**
- [tsp.h](file://src/problems/tsp/tsp.h)
- [tsp.cpp](file://src/problems/tsp/tsp.cpp)
- [vrp.h](file://src/problems/vrp.h)
- [input.h](file://src/structures/vroom/input/input.h)
- [job.h](file://src/structures/vroom/job.h)
</cite>

## 目录
1. [引言](#引言)
2. [TSP业务场景与数学模型](#tsp业务场景与数学模型)
3. [TSP类继承与方法重写](#tsp类继承与方法重写)
4. [关键成员变量详解](#关键成员变量详解)
5. [输入JSON结构示例](#输入json结构示例)
6. [求解方法调用流程](#求解方法调用流程)
7. [对称与非对称距离矩阵处理](#对称与非对称距离矩阵处理)
8. [边界条件处理](#边界条件处理)

## 引言
本文档详细介绍了vroom项目中旅行商问题（TSP）的实现。TSP是车辆路径问题（VRP）的一个特例，其中单车辆需要访问所有任务点并返回起点。文档将深入分析TSP的业务场景、数学模型、类继承关系、关键成员变量以及求解流程。

## TSP业务场景与数学模型
旅行商问题（TSP）是一个经典的组合优化问题，其目标是找到访问所有城市并返回起点的最短路径。在vroom项目中，TSP被用作VRP的一个特例，适用于单车辆访问所有任务点的场景。

TSP的数学模型可以描述为：
- **目标函数**：最小化总成本（距离或时间）
- **约束条件**：
  - 每个任务点必须被访问一次且仅一次
  - 路径必须形成一个闭合回路（从起点出发并返回起点）
  - 单车辆约束：只有一个车辆参与路径规划

在vroom中，TSP问题通过继承VRP基类实现，利用了VRP框架的通用功能，同时针对TSP的特殊性进行了优化。

**Section sources**
- [tsp.h](file://src/problems/tsp/tsp.h#L22-L51)
- [vrp.h](file://src/problems/vrp.h#L179-L277)

## TSP类继承与方法重写
TSP类继承自VRP基类，实现了TSP问题的特定求解逻辑。通过继承机制，TSP复用了VRP的通用功能，同时重写了关键方法以适应TSP的特殊需求。

```mermaid
classDiagram
class VRP {
+const Input& _input
+VRP(const Input& input)
+virtual ~VRP()
+virtual Solution solve(unsigned, unsigned, unsigned, const Timeout&, const std : : vector<HeuristicParameters>&) const = 0
}
class TSP {
+const Index _vehicle_rank
+const std : : vector<Index> _job_ranks
+bool _is_symmetric
+const bool _has_start
+Index _start
+const bool _has_end
+Index _end
+Matrix<UserCost> _matrix
+Matrix<UserCost> _symmetrized_matrix
+bool _round_trip
+UserCost cost(const std : : list<Index>& tour) const
+UserCost symmetrized_cost(const std : : list<Index>& tour) const
+TSP(const Input& input, std : : vector<Index>&& job_ranks, Index vehicle_rank)
+std : : vector<Index> raw_solve(unsigned nb_threads, const Timeout& timeout) const
+Solution solve(unsigned, unsigned, unsigned nb_threads, const Timeout& timeout, const std : : vector<HeuristicParameters>&) const override
}
TSP --|> VRP : 继承
```

**Diagram sources**
- [tsp.h](file://src/problems/tsp/tsp.h#L22-L51)
- [vrp.h](file://src/problems/vrp.h#L179-L277)

### 继承关系
TSP类通过`public VRP`继承方式，继承了VRP基类的所有公共和保护成员。这种设计允许TSP复用VRP的通用功能，如输入数据管理、求解框架等。

### 方法重写
TSP类重写了`solve`方法，实现了TSP问题的特定求解逻辑：

```mermaid
sequenceDiagram
participant Client as "客户端"
participant TSP as "TSP类"
participant VRP as "VRP基类"
Client->>TSP : solve()
TSP->>TSP : raw_solve()
TSP->>TSP : set_route()
TSP->>VRP : format_solution()
VRP-->>TSP : Solution
TSP-->>Client : Solution
```

**Diagram sources**
- [tsp.h](file://src/problems/tsp/tsp.h#L46-L50)
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L300-L307)

**Section sources**
- [tsp.h](file://src/problems/tsp/tsp.h#L22-L51)
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L300-L307)

## 关键成员变量详解
TSP类定义了多个关键成员变量，用于存储和管理TSP问题的求解状态。

### _matrix
`_matrix`成员变量存储了TSP求解用的距离矩阵。这个矩阵包含了所有任务点之间的成本（距离或时间）信息。

```mermaid
flowchart TD
A[任务点集合] --> B[构建距离矩阵]
B --> C[初始化_matrix]
C --> D[应用成本计算]
D --> E[_matrix完成]
```

**Diagram sources**
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L78-L95)

### _job_ranks
`_job_ranks`成员变量存储了任务点在输入数据中的索引映射。这个映射关系用于将矩阵中的索引转换回原始任务点的索引。

```mermaid
flowchart TD
A[矩阵索引] --> B[_job_ranks映射]
B --> C[原始任务点索引]
```

**Diagram sources**
- [tsp.h](file://src/problems/tsp/tsp.h#L26-L26)

### _round_trip
`_round_trip`成员变量标识是否为环形路径。当车辆的起点和终点相同时，该变量为true，表示需要返回起点。

```mermaid
flowchart TD
A[起点] --> B{起点==终点?}
B --> |是| C[_round_trip=true]
B --> |否| D[_round_trip=false]
```

**Diagram sources**
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L148-L149)

**Section sources**
- [tsp.h](file://src/problems/tsp/tsp.h#L22-L34)
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L40-L154)

## 输入JSON结构示例
TSP问题的输入通过JSON格式提供，包含车辆定义、任务点列表和对称性配置。

```json
{
  "vehicles": [
    {
      "id": 0,
      "start": [2.35044, 48.71764],
      "end": [2.35044, 48.71764],
      "profile": "car"
    }
  ],
  "jobs": [
    {
      "id": 1,
      "location": [1.98935, 48.701]
    },
    {
      "id": 2,
      "location": [2.03655, 48.61128]
    },
    {
      "id": 3,
      "location": [2.28325, 48.5958]
    }
  ],
  "matrices": {
    "car": {
      "durations": [
        [0, 2104, 197, 1299],
        [2103, 0, 2255, 3152],
        [197, 2256, 0, 1102],
        [1299, 3153, 1102, 0]
      ]
    }
  }
}
```

**Section sources**
- [input.h](file://src/structures/vroom/input/input.h#L126-L130)
- [job.h](file://src/structures/vroom/job.h#L22-L23)

## 求解方法调用流程
TSP的求解流程分为两个主要方法：`raw_solve`和`solve`。

```mermaid
sequenceDiagram
participant Client as "客户端"
participant TSP as "TSP类"
participant Christofides as "Christofides算法"
participant LocalSearch as "局部搜索"
Client->>TSP : solve()
TSP->>TSP : raw_solve()
TSP->>Christofides : 初始解生成
Christofides-->>TSP : 初始解
TSP->>LocalSearch : 对称局部搜索
LocalSearch-->>TSP : 优化解
alt 非对称矩阵
TSP->>LocalSearch : 非对称局部搜索
LocalSearch-->>TSP : 最终解
end
TSP->>TSP : 处理开环路径
TSP->>TSP : 移除起点/终点
TSP->>TSP : 索引转换
TSP-->>Client : 解决方案
```

**Diagram sources**
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L156-L307)

### raw_solve方法
`raw_solve`方法执行TSP问题的核心求解过程：

1. 应用Christofides启发式算法生成初始解
2. 在对称问题上执行局部搜索优化
3. 对于非对称问题，在原始成本矩阵上执行额外的局部搜索
4. 处理开环路径的特殊情况
5. 返回任务点索引序列

### solve方法
`solve`方法是TSP类的公共接口，负责将`raw_solve`的结果转换为标准的解决方案格式：

```cpp
Solution solve(unsigned,
               unsigned,
               unsigned nb_threads,
               const Timeout& timeout,
               const std::vector<HeuristicParameters>&) const override;
```

该方法调用`raw_solve`获取路径，然后使用`utils::format_solution`将结果格式化为标准的Solution对象。

**Section sources**
- [tsp.h](file://src/problems/tsp/tsp.h#L43-L50)
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L156-L307)

## 对称与非对称距离矩阵处理
TSP类能够处理对称和非对称两种距离矩阵，通过不同的处理策略来优化求解效果。

### 对称矩阵处理
当距离矩阵对称时，TSP直接在对称矩阵上执行局部搜索：

```mermaid
flowchart TD
A[对称矩阵] --> B[Christofides算法]
B --> C[对称局部搜索]
C --> D[最优解]
```

### 非对称矩阵处理
对于非对称矩阵，TSP采用两阶段优化策略：

```mermaid
flowchart TD
A[非对称矩阵] --> B[生成对称化矩阵]
B --> C[Christofides算法]
C --> D[对称局部搜索]
D --> E[选择最优方向]
E --> F[非对称局部搜索]
F --> G[最优解]
```

对称化策略根据问题类型选择不同的函数：
- 当只有起点或只有终点时，使用最大值函数
- 其他情况下，使用最小值函数

```cpp
const auto sym_f =
  sym_with_max
    ? [](const UserCost& c1, const UserCost& c2) { return std::max(c1, c2); }
    : [](const UserCost& c1, const UserCost& c2) { return std::min(c1, c2); };
```

**Section sources**
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L130-L146)
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L156-L228)

## 边界条件处理
TSP类通过_start和_end索引处理各种边界条件，确保求解的正确性。

### 起点和终点处理
TSP通过以下成员变量管理起点和终点：

- `_has_start`：标识是否存在起点
- `_has_end`：标识是否存在终点
- `_start`：起点在矩阵中的索引
- `_end`：终点在矩阵中的索引

```mermaid
flowchart TD
A[车辆配置] --> B{是否有起点?}
B --> |是| C[设置_start索引]
B --> |否| D[_has_start=false]
A --> E{是否有终点?}
E --> |是| F[设置_end索引]
E --> |否| G[_has_end=false]
```

### 开环路径处理
对于开环路径（起点和终点不同），TSP采用特殊策略：

1. 如果只有起点，将到起点的边成本设为0
2. 如果只有终点，将从终点出发的边成本设为0
3. 如果既有起点又有终点，强制路径以起点开始、终点结束

```cpp
if (!_round_trip) {
  if (_has_start && !_has_end) {
    for (Index i = 0; i < _matrix.size(); ++i) {
      if (i != _start) {
        _matrix[i][_start] = 0;
      }
    }
  }
  // ... 其他情况处理
}
```

**Section sources**
- [tsp.h](file://src/problems/tsp/tsp.h#L28-L31)
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L62-L64)
- [tsp.cpp](file://src/problems/tsp/tsp.cpp#L135-L146)