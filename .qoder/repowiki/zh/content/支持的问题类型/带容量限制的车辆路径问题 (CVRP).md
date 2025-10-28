# 带容量限制的车辆路径问题 (CVRP)

<cite>
**本文档引用的文件**
- [cvrp.h](file://src/problems/cvrp/cvrp.h)
- [cvrp.cpp](file://src/problems/cvrp/cvrp.cpp)
- [vrp.h](file://src/problems/vrp.h)
- [vehicle.h](file://src/structures/vroom/vehicle.h)
- [job.h](file://src/structures/vroom/job.h)
</cite>

## 目录
1. [引言](#引言)
2. [CVRP核心约束与业务场景](#cvrp核心约束与业务场景)
3. [CVRP类实现分析](#cvrp类实现分析)
4. [求解方法与启发式算法](#求解方法与启发式算法)
5. [JSON输入格式与容量验证](#json输入格式与容量验证)
6. [与基础VRP类的交互关系](#与基础vrp类的交互关系)
7. [结论](#结论)

## 引言
带容量限制的车辆路径问题（Capacitated Vehicle Routing Problem, CVRP）是物流配送领域中的核心优化问题。它在基础车辆路径问题（VRP）的基础上增加了车辆载重限制这一关键约束，更贴近实际业务需求。本文档深入分析vroom项目中CVRP的实现机制，重点阐述其如何通过同质与异质车辆配置支持复杂的多车辆协同配送场景，并详细解析其求解流程与技术架构。

**Section sources**
- [cvrp.h](file://src/problems/cvrp/cvrp.h#L1-L35)

## CVRP核心约束与业务场景
CVRP的核心约束在于车辆的载重能力限制。每辆车都有一个固定的容量（capacity），在规划配送路线时，必须确保车辆在任何时刻的载货量都不超过其最大容量。这一约束在快递配送、货物运输等实际业务中至关重要。例如，在快递场景中，一辆货车的车厢空间有限，必须合理规划其配送顺序，避免因超载而无法完成所有配送任务。同样，在货物运输中，卡车的载重量是硬性指标，超载不仅违法，还会增加运输风险和成本。

多车辆协同配送是CVRP的另一大特点。系统需要调度多辆具有不同容量、成本和特性的车辆，共同完成所有配送任务。这要求算法不仅要考虑单条路线的最优性，还要从全局角度优化车辆的分配和路线规划，以实现整体成本最低或效率最高。

**Section sources**
- [vehicle.h](file://src/structures/vroom/vehicle.h#L53-L53)
- [job.h](file://src/structures/vroom/job.h#L27-L27)

## CVRP类实现分析
在vroom的代码实现中，`CVRP`类继承自抽象的`VRP`基类，位于`src/problems/cvrp/cvrp.h`文件中。该类通过两个关键的静态成员变量来支持不同类型的车辆配置：

```mermaid
classDiagram
class CVRP {
+static const std : : vector<HeuristicParameters> homogeneous_parameters
+static const std : : vector<HeuristicParameters> heterogeneous_parameters
+CVRP(const Input& input)
+solve(...) override
}
class VRP {
+virtual ~VRP()
+virtual Solution solve(...) = 0
}
CVRP --|> VRP : 继承
```

**Diagram sources**
- [cvrp.h](file://src/problems/cvrp/cvrp.h#L16-L30)
- [vrp.h](file://src/problems/vrp.h#L179-L277)

- **homogeneous_parameters**: 这个静态成员变量存储了一组启发式参数，专门用于处理**同质车辆**场景。当所有车辆在位置、成本等方面具有同质性（即`_input.has_homogeneous_locations()`返回true）时，求解器会优先使用这组参数。它定义了在车辆特性相似的情况下，如何高效地进行路径搜索和优化。

- **heterogeneous_parameters**: 与此相对，这个静态成员变量则用于**异质车辆**场景。当车辆在位置、成本或配置上存在显著差异时，求解器会采用这组更为复杂的参数。它通过`HEURISTIC::DYNAMIC`等动态启发式策略，更好地适应车辆间的差异，从而找到更优的全局解。

这两个参数集合的定义位于`cvrp.cpp`文件中，它们本质上是不同启发式算法配置的预设集合，为求解器在不同场景下提供了最佳的搜索策略。

**Section sources**
- [cvrp.h](file://src/problems/cvrp/cvrp.h#L18-L19)
- [cvrp.cpp](file://src/problems/cvrp/cvrp.cpp#L35-L139)

## 求解方法与启发式算法
`CVRP`类的`solve`方法是整个求解过程的核心入口。其工作流程如下：

1.  **特殊情况处理**：首先，方法会检查是否为一个简单的旅行商问题（TSP）场景，即只有一个车辆且无其他复杂约束。如果是，则直接调用`TSP`类的求解器，避免不必要的复杂计算。

2.  **调用基类求解器**：对于标准的CVRP问题，`solve`方法会调用其父类`VRP`中定义的模板化求解函数。这个调用的关键在于传递了`homogeneous_parameters`和`heterogeneous_parameters`这两个参数集合。

```mermaid
sequenceDiagram
participant 用户 as 用户/系统
participant CVRP as CVRP类
participant VRP as VRP基类
participant 启发式 as 启发式算法
participant 局部搜索 as 局部搜索算法
用户->>CVRP : 调用solve方法
CVRP->>CVRP : 检查是否为TSP
alt 是TSP
CVRP->>CVRP : 调用TSP求解器
CVRP-->>用户 : 返回TSP解
else 不是TSP
CVRP->>VRP : 调用模板solve函数
VRP->>VRP : 根据输入选择参数集
VRP->>启发式 : 执行启发式算法
启发式->>局部搜索 : 生成初始解
局部搜索->>局部搜索 : 执行局部搜索优化
局部搜索-->>VRP : 返回优化后的解
VRP-->>CVRP : 返回最终解
CVRP-->>用户 : 返回最终解
end
```

**Diagram sources**
- [cvrp.cpp](file://src/problems/cvrp/cvrp.cpp#L144-L176)
- [vrp.h](file://src/problems/vrp.h#L185-L264)

`VRP`基类的`solve`模板方法会根据输入的同质性判断，自动选择使用`homogeneous_parameters`还是`heterogeneous_parameters`。然后，它会并行地使用这些参数集运行多次搜索（`nb_searches`），每次搜索都包含两个阶段：
- **启发式阶段 (Heuristic)**：快速构建一个可行的初始解。
- **局部搜索阶段 (Local Search)**：对初始解进行精细化优化，以寻找更优的解。

这种多线程、多参数集的搜索策略极大地提高了找到高质量解的概率。

**Section sources**
- [cvrp.cpp](file://src/problems/cvrp/cvrp.cpp#L144-L176)
- [vrp.h](file://src/problems/vrp.h#L185-L264)

## JSON输入格式与容量验证
在vroom的JSON输入格式中，CVRP的特性通过特定字段体现：

- **vehicle.capacity**: 该字段定义了车辆的容量，是一个数组，支持多维度的容量限制（如重量、体积）。例如，`"capacity": [10]`表示车辆最大可载重10单位。
- **job.delivery**: 该字段定义了配送任务的货物量，同样是一个数组。例如，`"delivery": [3]`表示该任务需要配送3单位的货物。

在求解过程中，系统会通过`RawRoute`类的`is_valid_addition_for_capacity`等方法来验证容量约束。每当一个任务被尝试加入某条路线时，系统会计算加入该任务后路线的总载货量，并与车辆的`capacity`进行比较。如果加入后会导致超载，则该操作被视为无效，不会被采纳。这种验证机制贯穿于启发式构建和局部搜索的每一步，确保了最终解的可行性。

**Section sources**
- [vehicle.h](file://src/structures/vroom/vehicle.h#L53-L53)
- [job.h](file://src/structures/vroom/job.h#L27-L27)
- [raw_route.cpp](file://src/structures/vroom/raw_route.cpp#L160-L168)

## 与基础VRP类的交互关系
`CVRP`类与`VRP`基类构成了典型的模板方法（Template Method）设计模式。`VRP`类定义了一个高层次的求解算法骨架，其中包含初始化、多线程调度、启发式与局部搜索的调用流程，但将具体的启发式参数选择和问题特定的求解逻辑（如`solve`方法的重写）留给子类来实现。

`CVRP`作为`VRP`的具体实现，主要职责是：
1.  提供适用于CVRP问题的特定启发式参数（`homogeneous_parameters`和`heterogeneous_parameters`）。
2.  实现`solve`方法，处理CVRP特有的逻辑（如TSP特例判断）。
3.  利用`VRP`提供的通用求解框架，完成复杂的优化计算。

这种设计实现了代码的高度复用和良好的扩展性。未来若要实现其他类型的VRP（如带时间窗的VRPTW），只需创建新的子类并提供相应的参数和逻辑即可。

**Section sources**
- [cvrp.h](file://src/problems/cvrp/cvrp.h#L16-L30)
- [vrp.h](file://src/problems/vrp.h#L179-L277)

## 结论
vroom项目中的CVRP实现是一个结构清晰、设计精巧的解决方案。它通过`homogeneous_parameters`和`heterogeneous_parameters`两个静态成员巧妙地支持了同质与异质车辆的配置，利用继承和模板方法模式与`VRP`基类紧密协作。其求解流程结合了高效的启发式算法和精细的局部搜索，并通过严格的容量验证确保了解的可行性。这一实现为快递配送、货物运输等实际业务场景提供了强大的技术支持，能够有效解决复杂的多车辆协同配送优化问题。