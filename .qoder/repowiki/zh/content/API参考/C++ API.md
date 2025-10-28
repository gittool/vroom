# C++ API

<cite>
**本文档中引用的文件**   
- [input.h](file://src/structures/vroom/input/input.h)
- [solution.h](file://src/structures/vroom/solution/solution.h)
- [exception.h](file://src/utils/exception.h)
- [amount.h](file://src/structures/vroom/amount.h)
- [matrix.h](file://src/structures/generic/matrix.h)
- [eval.h](file://src/structures/vroom/eval.h)
- [libvroom.cpp](file://libvroom_examples/libvroom.cpp)
</cite>

## 目录
1. [简介](#简介)
2. [Input类接口](#input类接口)
3. [Solution类结构](#solution类结构)
4. [数据类型定义](#数据类型定义)
5. [完整C++示例](#完整c示例)
6. [异常处理与线程安全](#异常处理与线程安全)
7. [组件调用关系](#组件调用关系)

## 简介
vroom库提供了一个用于车辆路径规划问题的C++ API，主要通过Input和Solution两个核心类来实现。Input类用于构建和配置优化问题，包括添加车辆、任务和设置求解参数；Solution类则用于存储和访问求解结果。该API支持多种路由服务集成，能够处理复杂的约束条件，如时间窗、技能匹配和容量限制。

## Input类接口

Input类是vroom库的核心入口，用于定义车辆路径优化问题的所有参数。其构造函数接受三个主要参数：服务器配置、路由引擎类型和TSP修复标志。

**构造函数参数说明：**
- **servers**: 一个包含路由服务配置的无序映射，键为配置文件名（如"car"），值为Server结构体，包含主机、端口和路径信息。
- **router**: 路由引擎类型，枚举值包括OSRM、LIBOSRM、ORS和VALHALLA，用于指定使用的路由服务。
- **apply_TSPFix**: 布尔值，指示是否在求解过程中应用TSP修复优化。

Input类提供了丰富的公共方法来构建优化问题：

- **add_job(const Job& job)**: 添加单个任务到问题实例中。该方法会自动检查任务的有效性并更新内部数据结构。
- **add_vehicle(const Vehicle& vehicle)**: 添加车辆到问题实例中。每辆车可以有不同的起始点、终点、容量和成本参数。
- **add_shipment(const Job& pickup, const Job& delivery)**: 添加一个取送货对，确保取货任务在送货任务之前完成。
- **set_durations_matrix(const std::string& profile, Matrix<UserDuration>&& m)**: 为指定的配置文件设置持续时间矩阵，用于绕过外部路由服务调用。
- **set_distances_matrix(const std::string& profile, Matrix<UserDistance>&& m)**: 为指定的配置文件设置距离矩阵。
- **set_costs_matrix(const std::string& profile, Matrix<UserCost>&& m)**: 为指定的配置文件设置成本矩阵。
- **solve(unsigned exploration_level, unsigned nb_thread, const Timeout& timeout)**: 执行求解过程，返回Solution对象。参数包括探索级别、线程数和超时设置。

**Section sources**
- [input.h](file://src/structures/vroom/input/input.h#L37-L223)

## Solution类结构

Solution类用于封装求解结果，包含三个主要数据成员：

- **routes**: 路由列表，每个Route对象代表一辆车的完整行程，包含行程中的所有步骤（起始点、任务点、休息点、终点）。
- **unassigned**: 未分配的任务列表，包含由于容量、时间窗或其他约束而无法安排的任务。
- **summary**: 求解结果的汇总信息，包括总成本、总距离、总持续时间、服务时间、等待时间等关键指标。

Route结构体包含详细的行程信息：
- **vehicle**: 车辆ID
- **steps**: 行程步骤列表，每个Step包含任务类型、位置、到达时间、服务开始时间等
- **cost, duration, distance**: 该行程的成本、持续时间和距离
- **setup, service, waiting_time**: 设置时间、服务时间和等待时间
- **delivery, pickup**: 该行程的交付和取货量
- **profile**: 使用的路由配置文件
- **geometry**: 行程的几何形状（可选）

Summary结构体提供全局统计信息：
- **cost**: 总成本
- **routes**: 参与服务的车辆数量
- **unassigned**: 未分配的任务数量
- **delivery, pickup**: 总交付和取货量
- **duration, waiting_time, distance**: 总持续时间、等待时间和距离
- **computing_times**: 计算时间统计，包括加载、路由和求解时间

**Section sources**
- [solution.h](file://src/structures/vroom/solution/solution.h#L21-L29)
- [route.h](file://src/structures/vroom/solution/route.h#L19-L55)
- [summary.h](file://src/structures/vroom/solution/summary.h#L21-L44)

## 数据类型定义

vroom库定义了一系列类型来支持其功能，这些类型在数据传递和计算中起着关键作用：

- **Amount**: 表示多维容量的类，用于处理货物量、重量等多维约束。它支持向量操作，如加法、减法和比较。
- **Matrix<T>**: 通用矩阵模板类，用于存储和操作二维数据，如距离矩阵、持续时间矩阵和成本矩阵。它提供了子矩阵提取和数据访问功能。
- **Eval**: 评估结构体，包含成本、持续时间和距离三个字段，用于综合评估路径质量。支持算术运算和比较操作。
- **UserDuration, UserDistance, UserCost**: 用户定义的持续时间、距离和成本类型，通常为无符号整数，用于输入数据。
- **Duration, Distance, Cost**: 内部使用的有符号整数类型，用于精确计算，避免浮点数精度问题。

这些类型通过类型安全的接口进行数据传递，确保了计算的准确性和效率。例如，Matrix类用于存储路由服务返回的距离和时间数据，Amount类用于跟踪车辆的负载变化，Eval结构体用于比较不同路径的优劣。

**Section sources**
- [amount.h](file://src/structures/vroom/amount.h#L83-L154)
- [matrix.h](file://src/structures/generic/matrix.h#L21-L64)
- [eval.h](file://src/structures/vroom/eval.h#L21-L76)
- [typedefs.h](file://src/structures/typedefs.h#L21-L235)

## 完整C++示例

以下是一个完整的C++代码示例，展示了如何使用vroom库的API：

```cpp
void run_example_with_custom_matrix() {
  vroom::Input problem_instance;

  // 定义自定义矩阵并绕过OSRM调用
  vroom::Matrix<vroom::UserDuration> matrix_input(4);
  // ... 矩阵数据填充 ...

  problem_instance.set_durations_matrix("car", std::move(matrix_input));

  // 定义车辆
  vroom::Location v_start(0);
  vroom::Location v_end(3);
  vroom::Vehicle v(0, v_start, v_end);
  problem_instance.add_vehicle(v);

  // 定义任务
  std::vector<vroom::Job> jobs;
  jobs.emplace_back(1414, vroom::Location(1));
  jobs.emplace_back(1515, vroom::Location(2));

  for (const auto& j : jobs) {
    problem_instance.add_job(j);
  }

  // 求解
  auto sol = problem_instance.solve(vroom::DEFAULT_EXPLORATION_LEVEL,
                                   vroom::DEFAULT_THREADS_NUMBER);

  // 处理结果
  log_solution(sol, false);
}
```

此示例展示了从创建Input实例、设置自定义矩阵、添加车辆和任务、调用求解器到处理Solution结果的完整流程。通过使用自定义矩阵，可以绕过外部路由服务，适用于离线计算或测试场景。

**Section sources**
- [libvroom.cpp](file://libvroom_examples/libvroom.cpp#L228-L282)

## 异常处理与线程安全

vroom库通过exception.h头文件定义了一套异常处理机制，确保在错误发生时能够提供清晰的错误信息。主要异常类型包括：

- **Exception**: 基类异常，包含错误消息和错误代码。
- **InternalException**: 表示内部逻辑错误。
- **InputException**: 表示输入数据无效或不一致。
- **RoutingException**: 表示与路由服务通信时发生的错误。

这些异常继承自std::exception，可以在try-catch块中捕获和处理。例如，在调用solve方法时，可能会抛出RoutingException，如果路由服务不可用或返回无效数据。

关于线程安全，vroom库的Input类实例不是线程安全的，即同一个Input对象不应在多个线程中同时使用。然而，solve方法支持多线程求解，通过nb_thread参数指定使用的线程数。Solution对象是求解过程的结果，一旦创建就是只读的，因此在多个线程间共享是安全的。对于需要并发处理多个独立问题的场景，建议为每个线程创建独立的Input实例。

**Section sources**
- [exception.h](file://src/utils/exception.h#L21-L48)

## 组件调用关系

Input类与路由模块的交互主要通过以下机制实现：

1. 在调用solve方法时，Input类首先检查是否已提供自定义矩阵。如果没有，则根据配置的服务器和路由引擎类型，通过相应的Wrapper类（如OSRMWrapper、ValhallaWrapper）向外部路由服务发送请求获取路径数据。

2. routing::Wrapper接口定义了获取距离、持续时间和几何形状的方法。Input类通过add_routing_wrapper方法为每个配置文件添加相应的Wrapper实例。

3. 当需要路径数据时，Input类调用Wrapper的matrix方法，传入位置索引列表，获取子矩阵。这些数据随后被存储在_durations_matrices和_distances_matrices成员变量中。

4. 在求解过程中，算法使用这些矩阵数据来计算路径成本和验证约束。例如，在插入新任务时，会查询相关位置之间的持续时间来评估对总行程时间的影响。

5. 如果启用了几何形状报告（set_geometry(true)），Wrapper还会返回路径的几何形状，这些数据最终包含在Solution对象的Route::geometry字段中。

这种设计实现了路由服务的抽象化，使得vroom库可以轻松集成不同的路由引擎，同时保持核心算法的独立性。

**Section sources**
- [input.h](file://src/structures/vroom/input/input.h#L97-L98)
- [wrapper.h](file://src/routing/wrapper.h#L21-L50)
- [osrm_routed_wrapper.h](file://src/routing/osrm_routed_wrapper.h#L21-L40)