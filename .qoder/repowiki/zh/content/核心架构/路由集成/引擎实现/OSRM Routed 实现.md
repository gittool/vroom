# OSRM Routed 实现

<cite>
**Referenced Files in This Document**   
- [osrm_routed_wrapper.h](file://src/routing/osrm_routed_wrapper.h)
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp)
- [http_wrapper.h](file://src/routing/http_wrapper.h)
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp)
- [typedefs.h](file://src/structures/typedefs.h)
- [location.h](file://src/structures/vroom/location.h)
- [wrapper.h](file://src/routing/wrapper.h)
- [input.cpp](file://src/structures/vroom/input/input.cpp)
</cite>

## 目录
1. [引言](#引言)
2. [核心组件分析](#核心组件分析)
3. [请求构建机制](#请求构建机制)
4. [响应解析与矩阵转换](#响应解析与矩阵转换)
5. [与通用HTTP包装器的集成](#与通用http包装器的集成)
6. [错误处理策略](#错误处理策略)
7. [多线程环境下的连接复用](#多线程环境下的连接复用)
8. [在VRP求解中的影响](#在vrp求解中的影响)
9. [结论](#结论)

## 引言

`OsrmRoutedWrapper` 是 VROOM 项目中用于与 OSRM (Open Source Routing Machine) 服务进行交互的核心组件。它是一个专门的 HTTP 包装器，负责构建符合 OSRM v5 API 规范的 HTTP 请求，发送请求，解析响应，并将获取的路径信息（如持续时间、距离）转换为 VROOM 内部使用的矩阵表示。该组件是 VROOM 能够进行精确路径成本计算和生成详细路线几何信息的关键。

本文档将深入分析 `osrm_routed_wrapper.h` 和 `osrm_routed_wrapper.cpp` 的实现细节，详细阐述其请求构建、响应解析、错误处理以及与多线程环境的交互机制。

**Section sources**
- [osrm_routed_wrapper.h](file://src/routing/osrm_routed_wrapper.h#L1-L35)
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L1-L100)

## 核心组件分析

`OsrmRoutedWrapper` 类继承自 `HttpWrapper` 基类，通过重写虚方法来实现 OSRM 特定的协议。其核心功能围绕着 `table/v1/{profile}` 和 `route/v1/{profile}` 两个 API 端点展开。

该类的构造函数通过调用基类 `HttpWrapper` 的构造函数，初始化了与 OSRM 服务通信所需的关键参数，包括服务器地址、路径、以及用于 `route` 服务的查询参数。这体现了其作为 `HttpWrapper` 特化实现的设计模式。

**Section sources**
- [osrm_routed_wrapper.h](file://src/routing/osrm_routed_wrapper.h#L16-L30)
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L13-L23)
- [http_wrapper.h](file://src/routing/http_wrapper.h#L19-L107)

## 请求构建机制

`OsrmRoutedWrapper` 通过重写 `build_query` 方法来构建符合 OSRM v5 API 规范的 HTTP 请求。该方法的实现逻辑清晰，主要步骤如下：

1.  **初始化请求行**：构建以 `GET /` 开头的 HTTP 请求行，并拼接服务器路径、服务名称（`table` 或 `route`）和 API 版本 `v1`。
2.  **选择配置文件 (Profile)**：将传入的 `profile` 参数（如 `car`）作为路径的一部分，用于指定路由计算的模式（如驾车、骑行、步行）。
3.  **序列化坐标**：遍历 `locations` 向量，将每个 `Location` 对象的经度（`lon()`）和纬度（`lat()`）以 `{lon},{lat};` 的格式拼接，并用分号分隔。这是 OSRM API 要求的坐标序列化格式。
4.  **生成查询参数**：
    *   **Snapping Radius (吸附半径)**：构建一个名为 `radiuses` 的查询参数，为每个坐标点指定一个默认的吸附半径（`DEFAULT_OSRM_SNAPPING_RADIUS`），以处理坐标点不完全在道路上的情况。
    *   **服务特定参数**：
        *   对于 `route` 服务，附加在构造函数中定义的 `_routing_args`，如 `alternatives=false&steps=false&overview=full`，以控制返回路线的详细程度。
        *   对于 `table` 服务，使用 `?annotations=duration,distance` 来请求返回持续时间和距离的注释。
5.  **完成 HTTP 请求**：将 `radiuses` 参数附加到查询字符串中，并添加标准的 HTTP 头部（如 `Host`, `Accept`, `Connection`），最终形成一个完整的、可直接发送的 HTTP 请求字符串。

```mermaid
flowchart TD
Start([开始构建查询]) --> InitRequest["初始化请求行<br/>GET /{path}/{service}/v1/{profile}/"]
InitRequest --> SerializeCoords["序列化坐标<br/>遍历 locations<br/>添加 {lon},{lat};"]
SerializeCoords --> BuildRadius["构建 radiuses 参数<br/>为每个点添加 {radius};"]
BuildRadius --> CheckService{"服务类型?"}
CheckService --> |route| AddRouteArgs["添加路由参数<br/>&{_routing_args}"]
CheckService --> |table| AddTableArgs["添加表格参数<br/>&annotations=duration,distance"]
AddRouteArgs --> AddRadius["附加 radiuses 参数"]
AddTableArgs --> AddRadius
AddRadius --> AddHeaders["添加 HTTP 头部<br/>Host, Accept, Connection"]
AddHeaders --> End([返回完整查询字符串])
```

**Diagram sources**
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L25-L62)

**Section sources**
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L25-L62)
- [typedefs.h](file://src/structures/typedefs.h#L58-L58)

## 响应解析与矩阵转换

`OsrmRoutedWrapper` 本身不直接解析响应，而是依赖其基类 `HttpWrapper` 的 `get_matrices` 方法。`get_matrices` 方法负责发送由 `build_query` 构建的请求，接收 JSON 响应，并将其解析为 VROOM 内部的 `Matrices` 结构。

`Matrices` 结构包含两个二维矩阵：`durations`（持续时间矩阵）和 `distances`（距离矩阵）。`get_matrices` 方法的流程如下：
1.  调用 `build_query` 获取请求字符串。
2.  调用 `run_query` 发送请求并获取 JSON 响应字符串。
3.  使用 `rapidjson::Document` 解析 JSON 字符串。
4.  调用 `check_response` 验证响应的有效性。
5.  从 JSON 结果中提取 `durations` 和 `distances` 数组。
6.  遍历这些数组，将 `null` 值（表示无路径）或有效数值填充到 `Matrices` 对象中。
7.  调用 `check_unfound` 方法检查是否存在大量无法找到路径的点，并抛出异常。

`OsrmRoutedWrapper` 重写了 `check_response` 方法，专门处理 OSRM 返回的 JSON 响应。它检查 `code` 字段是否为 `"Ok"`。如果不是，则根据 `message` 字段的内容进行判断：如果是 `"Could not find a matching segment for coordinate"` 错误，则提取出错的坐标索引，并抛出一个包含具体位置信息的 `RoutingException`；否则，直接抛出原始错误消息。

```mermaid
sequenceDiagram
participant Client as "VROOM 求解器"
participant Wrapper as "OsrmRoutedWrapper"
participant HttpWrapper as "HttpWrapper"
participant OSRM as "OSRM 服务"
Client->>Wrapper : get_matrices(locations)
Wrapper->>HttpWrapper : get_matrices(locations)
HttpWrapper->>Wrapper : build_query(locations, "table")
Wrapper-->>HttpWrapper : GET /table/v1/car/... HTTP/1.1
HttpWrapper->>OSRM : 发送 HTTP 请求
OSRM-->>HttpWrapper : 返回 JSON 响应
HttpWrapper->>Wrapper : check_response(json_result, locations)
Wrapper-->>HttpWrapper : 验证响应 (code == "Ok")
HttpWrapper->>HttpWrapper : 提取 durations/distances 数组
HttpWrapper->>HttpWrapper : 构建 Matrices 对象
HttpWrapper-->>Client : 返回 Matrices
```

**Diagram sources**
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp#L128-L179)
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L64-L87)

**Section sources**
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp#L128-L179)
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L64-L87)
- [matrices.h](file://src/structures/vroom/matrices.h#L14-L19)

## 与通用HTTP包装器的集成

`OsrmRoutedWrapper` 是 `HttpWrapper` 基类的一个具体实现，体现了面向对象的继承和多态设计。`HttpWrapper` 定义了一个抽象接口，包含 `build_query`、`check_response` 和 `get_legs` 等纯虚方法。`OsrmRoutedWrapper` 通过重写这些方法，提供了 OSRM 特定的实现。

这种设计允许 VROOM 的核心逻辑（如 `Input` 类）通过 `Wrapper` 接口与不同的路由引擎（如 OSRM, ORS, Valhalla）进行交互，而无需关心底层实现的细节。当需要获取路径信息时，核心逻辑只需调用 `Wrapper` 的 `get_matrices` 或 `update_sparse_matrix` 方法，具体的请求构建和响应解析工作由实际的包装器（如 `OsrmRoutedWrapper`）完成。

**Section sources**
- [http_wrapper.h](file://src/routing/http_wrapper.h#L19-L107)
- [wrapper.h](file://src/routing/wrapper.h#L25-L155)

## 错误处理策略

`OsrmRoutedWrapper` 实现了分层的错误处理策略：

1.  **HTTP 层**：由 `HttpWrapper` 基类处理。`parse_response` 方法会检查 JSON 解析错误，如果失败则抛出 `RoutingException`。
2.  **API 响应层**：由 `OsrmRoutedWrapper` 的 `check_response` 方法处理。它检查 OSRM 返回的 `code` 字段，区分成功（`"Ok"`）和各种错误情况。
3.  **语义错误层**：`check_response` 方法对特定的错误消息（如 `NoSegment`）进行解析，提取出错的坐标索引，并生成一个包含人类可读位置信息的异常消息，极大地提高了调试的便利性。
4.  **路径缺失检查**：`HttpWrapper` 的 `check_unfound` 方法在构建矩阵后，会统计每个位置作为起点或终点时无法找到路径的次数。如果某个位置的失败次数过多，会抛出一个明确的异常，提示用户检查该位置的坐标。

这种策略确保了错误能够被及时捕获，并以清晰的方式反馈给用户。

**Section sources**
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L64-L87)
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp#L128-L179)
- [wrapper.h](file://src/routing/wrapper.h#L125-L154)

## 多线程环境下的连接复用

`OsrmRoutedWrapper` 本身并不直接管理连接池，而是通过其 `HttpWrapper` 基类和 `Input` 类的协作来实现高效的多线程操作。

1.  **`update_sparse_matrix` 方法**：该方法用于为单个车辆的路线请求几何信息。它被设计为线程安全的，因为它接受一个 `std::mutex& matrix_m` 作为参数，用于保护对共享矩阵 `m` 的写入操作。
2.  **`get_sparse_matrices` 方法**：`Wrapper` 基类的 `get_sparse_matrices` 方法会为每个符合条件的车辆创建一个独立的线程。每个线程调用 `update_sparse_matrix` 来并行获取其路线的路径信息。
3.  **连接复用**：虽然每个 `OsrmRoutedWrapper` 实例在 `build_query` 中指定了 `Connection: close`，意味着每次请求后会关闭连接，但由于请求是并行发起的，多个连接可以同时存在，从而实现了并发访问。真正的连接复用（如 HTTP Keep-Alive）需要更复杂的连接池管理，但当前的并行请求机制已经能有效利用多核 CPU 的性能。

**Section sources**
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp#L181-L205)
- [wrapper.h](file://src/routing/wrapper.h#L32-L108)
- [input.cpp](file://src/structures/vroom/input/input.cpp#L1193-L1271)

## 在VRP求解中的影响

`OsrmRoutedWrapper` 在 VRP (Vehicle Routing Problem) 求解过程中扮演着至关重要的角色：

1.  **成本计算**：求解器在评估不同路线方案的优劣时，需要精确的路径成本。`get_matrices` 方法提供的 `durations` 矩阵是计算总服务时间、判断时间窗约束是否满足的基础。
2.  **路线生成**：在求解完成后，如果用户请求路线几何信息（`_geometry` 为 true），`Input` 类的 `solve` 方法会调用 `add_geometry` 方法。该方法最终会调用 `OsrmRoutedWrapper` 的 `add_geometry` 实现，通过 `route` 服务获取详细的路线坐标，并将其填充到解决方案中。
3.  **可行性验证**：`check_response` 和 `check_unfound` 方法确保了输入的位置是可路由的。如果某个位置无法找到路径，求解过程会提前终止并报错，避免了在无效数据上进行无意义的计算。

```mermaid
graph TD
A[VRP 求解] --> B[调用 get_matrices]
B --> C[OsrmRoutedWrapper 构建 table 请求]
C --> D[获取 durations/distances 矩阵]
D --> E[求解器使用矩阵进行优化]
E --> F[求解完成]
F --> G{请求几何信息?}
G --> |是| H[调用 add_geometry]
H --> I[OsrmRoutedWrapper 构建 route 请求]
I --> J[获取路线几何]
J --> K[填充到解决方案]
G --> |否| L[返回无几何的解决方案]
```

**Diagram sources**
- [input.cpp](file://src/structures/vroom/input/input.cpp#L1193-L1271)

**Section sources**
- [input.cpp](file://src/structures/vroom/input/input.cpp#L1193-L1271)

## 结论

`OsrmRoutedWrapper` 是一个设计精良、职责明确的组件。它通过继承 `HttpWrapper` 基类，实现了与 OSRM 服务的无缝集成。其核心功能——构建符合规范的 HTTP 请求和解析 JSON 响应——被清晰地封装在 `build_query` 和 `check_response` 方法中。通过与多线程机制的结合，它能够高效地为 VROOM 的 VRP 求解提供精确的路径成本和详细的路线几何信息。其健壮的错误处理策略也确保了系统的稳定性和用户体验。