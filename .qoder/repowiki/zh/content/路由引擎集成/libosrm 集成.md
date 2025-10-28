# libosrm 集成

<cite>
**本文档中引用的文件**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h)
- [libosrm_wrapper.cpp](file://src/routing/libosrm_wrapper.cpp)
- [wrapper.h](file://src/routing/wrapper.h)
- [input.h](file://src/structures/vroom/input/input.h)
- [solution.h](file://src/structures/vroom/solution/solution.h)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考量](#性能考量)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本文档详细说明了 VROOM 如何通过 `libosrm_wrapper` 模块直接集成并调用 libosrm C++ 库进行本地路由计算，而非依赖 HTTP 请求。该集成方式显著降低了延迟并提升了吞吐量，适用于对性能要求较高的场景。文档涵盖初始化流程、内存管理机制、查询请求构建与距离/时间信息提取方法，并对比了其与 OSRM HTTP 服务在性能和部署复杂性上的差异，同时提供配置与调用示例。

## 项目结构
VROOM 的项目结构清晰地划分了不同功能模块，其中与 libosrm 集成相关的代码主要位于 `src/routing` 目录下。`libosrm_wrapper.h` 和 `libosrm_wrapper.cpp` 文件实现了对 libosrm C++ 库的封装，而 `wrapper.h` 定义了通用的路由接口。

```mermaid
graph TB
subgraph "Routing"
libosrm_wrapper["libosrm_wrapper.h/cpp"]
wrapper["wrapper.h"]
end
subgraph "Structures"
input["input.h"]
solution["solution.h"]
end
libosrm_wrapper --> wrapper : "继承"
input --> libosrm_wrapper : "使用"
solution --> libosrm_wrapper : "使用"
```

**图示来源**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h#L20-L42)
- [wrapper.h](file://src/routing/wrapper.h#L25-L155)

**本节来源**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h#L1-L48)
- [wrapper.h](file://src/routing/wrapper.h#L1-L160)

## 核心组件
`LibosrmWrapper` 类是实现 libosrm 集成的核心组件，它继承自抽象基类 `Wrapper`，并实现了具体的路由功能。该类通过直接链接 libosrm C++ 库，避免了网络通信开销，从而实现了高效的本地路由计算。

**本节来源**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h#L20-L42)
- [libosrm_wrapper.cpp](file://src/routing/libosrm_wrapper.cpp#L33-L35)

## 架构概述
`LibosrmWrapper` 的架构设计遵循了面向对象的原则，通过封装 libosrm 的 API，提供了简洁的接口供上层模块调用。其主要功能包括获取完整的距离/时间矩阵、更新稀疏矩阵以及添加路径几何信息。

```mermaid
classDiagram
class Wrapper {
+string profile
+virtual Matrices get_matrices(locs)
+virtual void update_sparse_matrix(route_locs, m, matrix_m, vehicle_geometry)
+virtual void add_geometry(route)
+~Wrapper()
}
class LibosrmWrapper {
-osrm : : EngineConfig _config
-const osrm : : OSRM _osrm
+LibosrmWrapper(profile)
+Matrices get_matrices(locs) override
+void update_sparse_matrix(route_locs, m, matrix_m, vehicle_geometry) override
+void add_geometry(route) override
}
Wrapper <|-- LibosrmWrapper
```

**图示来源**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h#L20-L42)
- [wrapper.h](file://src/routing/wrapper.h#L25-L155)

## 详细组件分析

### LibosrmWrapper 分析
`LibosrmWrapper` 类通过 `_osrm` 实例与 libosrm 引擎进行交互。其构造函数接收配置文件名，并初始化 `osrm::EngineConfig` 和 `osrm::OSRM` 对象。`get_matrices` 方法用于获取完整的距离/时间矩阵，`update_sparse_matrix` 用于更新稀疏矩阵，而 `add_geometry` 则用于为路径添加几何信息。

#### 对象导向组件
```mermaid
classDiagram
class LibosrmWrapper {
-osrm : : EngineConfig _config
-const osrm : : OSRM _osrm
+LibosrmWrapper(profile)
+Matrices get_matrices(locs)
+void update_sparse_matrix(route_locs, m, matrix_m, vehicle_geometry)
+void add_geometry(route)
}
```

**图示来源**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h#L20-L42)
- [libosrm_wrapper.cpp](file://src/routing/libosrm_wrapper.cpp#L33-L35)

#### API/服务组件
```mermaid
sequenceDiagram
participant Client as "客户端"
participant Input as "Input"
participant Wrapper as "LibosrmWrapper"
participant OSRM as "libosrm C++ 库"
Client->>Input : 调用 solve()
Input->>Wrapper : get_matrices()
Wrapper->>OSRM : Table(params, result)
OSRM-->>Wrapper : 返回结果
Wrapper-->>Input : 返回矩阵
Input->>Client : 返回解决方案
```

**图示来源**  
- [libosrm_wrapper.cpp](file://src/routing/libosrm_wrapper.cpp#L90-L130)
- [input.h](file://src/structures/vroom/input/input.h#L1193-L1271)

#### 复杂逻辑组件
```mermaid
flowchart TD
Start([开始]) --> GetMatrices["调用 get_matrices"]
GetMatrices --> SetParams["设置 TableParameters"]
SetParams --> CallOSRM["调用 _osrm.Table()"]
CallOSRM --> CheckStatus{"状态是否为 Error?"}
CheckStatus --> |是| ThrowError["抛出异常"]
CheckStatus --> |否| ExtractData["提取 durations 和 distances"]
ExtractData --> BuildMatrix["构建 Matrices 对象"]
BuildMatrix --> CheckUnfound["调用 check_unfound"]
CheckUnfound --> ReturnMatrix["返回矩阵"]
ThrowError --> ReturnMatrix
```

**图示来源**  
- [libosrm_wrapper.cpp](file://src/routing/libosrm_wrapper.cpp#L90-L130)
- [wrapper.h](file://src/routing/wrapper.h#L138-L155)

**本节来源**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h#L20-L42)
- [libosrm_wrapper.cpp](file://src/routing/libosrm_wrapper.cpp#L33-L210)

## 依赖分析
`LibosrmWrapper` 依赖于 libosrm C++ 库的头文件和共享库，必须在编译时正确链接。此外，它还依赖于 VROOM 内部的 `Location`、`Matrices` 和 `Route` 等数据结构。

```mermaid
graph TD
LibosrmWrapper --> OSRM["libosrm C++ 库"]
LibosrmWrapper --> Location["Location"]
LibosrmWrapper --> Matrices["Matrices"]
LibosrmWrapper --> Route["Route"]
```

**图示来源**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h#L1-L48)
- [wrapper.h](file://src/routing/wrapper.h#L25-L155)

**本节来源**  
- [libosrm_wrapper.h](file://src/routing/libosrm_wrapper.h#L1-L48)
- [wrapper.h](file://src/routing/wrapper.h#L1-L160)

## 性能考量
通过直接链接 libosrm C++ 库，`LibosrmWrapper` 避免了 HTTP 请求的网络延迟和序列化开销，从而实现了更低的延迟和更高的吞吐量。然而，这种方式要求系统预编译并安装 libosrm，增加了部署的复杂性。

## 故障排除指南
当路由计算失败时，`LibosrmWrapper` 会抛出 `RoutingException` 异常。常见的错误包括无法找到匹配的路段（"Could not find a matching segment"）和无效的坐标。开发者应检查输入的坐标是否有效，并确保 libosrm 数据集已正确加载。

**本节来源**  
- [libosrm_wrapper.cpp](file://src/routing/libosrm_wrapper.cpp#L60-L80)
- [wrapper.h](file://src/routing/wrapper.h#L138-L155)

## 结论
`libosrm_wrapper` 模块为 VROOM 提供了一种高效、低延迟的本地路由计算方案。通过直接集成 libosrm C++ 库，它显著提升了性能，适用于对响应时间要求较高的应用场景。尽管部署复杂性有所增加，但其性能优势使其成为高性能路由计算的理想选择。