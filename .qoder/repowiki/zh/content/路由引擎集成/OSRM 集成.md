# OSRM 集成

<cite>
**本文档中引用的文件**   
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp)
- [osrm_routed_wrapper.h](file://src/routing/osrm_routed_wrapper.h)
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp)
- [http_wrapper.h](file://src/routing/http_wrapper.h)
- [wrapper.h](file://src/routing/wrapper.h)
- [input.cpp](file://src/structures/vroom/input/input.cpp)
- [input.h](file://src/structures/vroom/input/input.h)
- [typedefs.h](file://src/structures/typedefs.h)
</cite>

## 目录
1. [简介](#简介)
2. [OSRM 集成架构](#osrm-集成架构)
3. [核心组件分析](#核心组件分析)
4. [工作流程](#工作流程)
5. [性能优化建议](#性能优化建议)
6. [错误处理](#错误处理)
7. [配置参数](#配置参数)
8. [结论](#结论)

## 简介
本文档详细介绍了vroom如何通过osrm_routed_wrapper与OSRM服务进行通信。文档涵盖了请求构造、响应解析、错误处理以及性能优化等方面的内容。

## OSRM 集成架构
vroom通过osrm_routed_wrapper与OSRM服务进行通信。该包装器继承自HttpWrapper，实现了与OSRM服务的HTTP通信。

```mermaid
classDiagram
class Wrapper {
+string profile
+virtual Matrices get_matrices(const vector<Location>& locs) const = 0
+Matrices get_sparse_matrices(const vector<Location>& locs, const vector<Vehicle>& vehicles, const vector<Job>& jobs, vector<string>& vehicles_geometry) const
+virtual void update_sparse_matrix(const vector<Location>& route_locs, Matrices& m, mutex& matrix_m, string& vehicle_geometry) const = 0
+virtual void add_geometry(Route& route) const = 0
+virtual ~Wrapper() = default
+static void check_unfound(const vector<Location>& locs, const vector<unsigned>& nb_unfound_from_loc, const vector<unsigned>& nb_unfound_to_loc)
}
class HttpWrapper {
-const Server _server
-const string _matrix_service
-const string _matrix_durations_key
-const string _matrix_distances_key
-const string _route_service
-const string _routing_args
+HttpWrapper(const string& profile, Server server, string matrix_service, string matrix_durations_key, string matrix_distances_key, string route_service, string routing_args)
+string run_query(const string& query) const
+static void parse_response(rapidjson : : Document& json_result, const string& json_content)
+virtual string build_query(const vector<Location>& locations, const string& service) const = 0
+virtual void check_response(const rapidjson : : Document& json_result, const vector<Location>& locs, const string& service) const = 0
+Matrices get_matrices(const vector<Location>& locs) const override
+void update_sparse_matrix(const vector<Location>& route_locs, Matrices& m, mutex& matrix_m, string& vehicle_geometry) const override
+virtual bool duration_value_is_null(const rapidjson : : Value& matrix_entry) const
+virtual bool distance_value_is_null(const rapidjson : : Value& matrix_entry) const
+virtual UserDuration get_duration_value(const rapidjson : : Value& matrix_entry) const
+virtual UserDistance get_distance_value(const rapidjson : : Value& matrix_entry) const
+virtual const rapidjson : : Value& get_legs(const rapidjson : : Value& result) const = 0
+virtual UserDuration get_leg_duration(const rapidjson : : Value& leg) const
+virtual UserDistance get_leg_distance(const rapidjson : : Value& leg) const
+virtual string get_geometry(rapidjson : : Value& result) const
+void add_geometry(Route& route) const override
}
class OsrmRoutedWrapper {
+OsrmRoutedWrapper(const string& profile, const Server& server)
+string build_query(const vector<Location>& locations, const string& service) const override
+void check_response(const rapidjson : : Document& json_result, const vector<Location>& locs, const string& service) const override
+const rapidjson : : Value& get_legs(const rapidjson : : Value& result) const override
}
Wrapper <|-- HttpWrapper
HttpWrapper <|-- OsrmRoutedWrapper
```

**图源**
- [wrapper.h](file://src/routing/wrapper.h#L25-L155)
- [http_wrapper.h](file://src/routing/http_wrapper.h#L19-L107)
- [osrm_routed_wrapper.h](file://src/routing/osrm_routed_wrapper.h#L16-L30)

## 核心组件分析

### OsrmRoutedWrapper 类
OsrmRoutedWrapper 类是 vroom 与 OSRM 服务通信的核心组件。它继承自 HttpWrapper，并实现了特定于 OSRM 的功能。

**组件源**
- [osrm_routed_wrapper.h](file://src/routing/osrm_routed_wrapper.h#L16-L30)
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L13-L23)

### HttpWrapper 类
HttpWrapper 类提供了与路由服务进行 HTTP 通信的基础功能。它是所有 HTTP 路由包装器的基类。

**组件源**
- [http_wrapper.h](file://src/routing/http_wrapper.h#L19-L107)
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp#L22-L36)

### Wrapper 类
Wrapper 类是所有路由包装器的抽象基类，定义了获取矩阵和更新稀疏矩阵等核心功能。

**组件源**
- [wrapper.h](file://src/routing/wrapper.h#L25-L155)

## 工作流程
当使用 `-r osrm` 参数时，vroom 会按照以下流程与 OSRM 服务通信：

1. 创建 OsrmRoutedWrapper 实例
2. 构造符合 OSRM API 规范的请求
3. 发送请求并接收响应
4. 解析返回的 JSON 格式距离/时间矩阵
5. 处理可能的网络错误或响应异常

```mermaid
sequenceDiagram
participant Vroom as Vroom
participant OsrmWrapper as OsrmRoutedWrapper
participant HttpWrapper as HttpWrapper
participant OSRM as OSRM服务
Vroom->>OsrmWrapper : 创建实例
OsrmWrapper->>HttpWrapper : 调用构造函数
HttpWrapper-->>OsrmWrapper : 初始化完成
OsrmWrapper->>OsrmWrapper : 构造查询
OsrmWrapper->>HttpWrapper : 调用run_query
HttpWrapper->>OSRM : 发送HTTP请求
OSRM-->>HttpWrapper : 返回JSON响应
HttpWrapper->>OsrmWrapper : 解析响应
OsrmWrapper->>Vroom : 返回距离/时间矩阵
```

**图源**
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L25-L99)
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp)

## 性能优化建议
为了提高性能，可以考虑以下优化建议：

1. **使用持久连接**：避免频繁建立和关闭连接的开销
2. **批量请求**：减少网络延迟，提高吞吐量
3. **缓存结果**：对于重复的查询，可以缓存结果以减少请求次数

```mermaid
flowchart TD
A[开始] --> B[检查缓存]
B --> C{缓存中存在?}
C --> |是| D[返回缓存结果]
C --> |否| E[构造请求]
E --> F[发送请求]
F --> G[接收响应]
G --> H[解析响应]
H --> I[缓存结果]
I --> J[返回结果]
D --> J
```

**图源**
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L25-L99)
- [http_wrapper.cpp](file://src/routing/http_wrapper.cpp)

## 错误处理
OsrmRoutedWrapper 提供了完善的错误处理机制，能够处理各种网络错误和响应异常。

```mermaid
flowchart TD
A[接收响应] --> B{响应码是否为"Ok"?}
B --> |否| C[检查错误类型]
C --> D{是否为"Could not find a matching segment"?}
D --> |是| E[抛出RoutingException]
D --> |否| F[抛出其他RoutingException]
B --> |是| G[解析响应数据]
```

**图源**
- [osrm_routed_wrapper.cpp](file://src/routing/osrm_routed_wrapper.cpp#L60-L75)

## 配置参数
使用 `-r osrm` 参数时，可以通过以下方式配置主机、端口和路径：

```mermaid
classDiagram
class Server {
+string host
+string port
+string path
+Server()
+Server(string host, string port)
+Server(string host, string port, string path)
}
class Input {
+Input(io : : Servers servers, ROUTER router, bool apply_TSPFix)
+void set_geometry(bool geometry)
+void add_routing_wrapper(const string& profile)
}
Server --> Input : 作为参数传递
```

**图源**
- [typedefs.h](file://src/structures/typedefs.h#L93-L108)
- [input.h](file://src/structures/vroom/input/input.h#L137-L139)
- [input.cpp](file://src/structures/vroom/input/input.cpp#L31-L33)

## 结论
vroom 通过 osrm_routed_wrapper 与 OSRM 服务进行高效通信，支持灵活的配置和强大的错误处理。通过合理的性能优化，可以进一步提高系统的响应速度和吞吐量。