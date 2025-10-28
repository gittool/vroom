# unassigned部分

<cite>
**本文档中引用的文件**   
- [solution.h](file://src/structures/vroom/solution/solution.h)
- [job.h](file://src/structures/vroom/job.h)
- [location.h](file://src/structures/vroom/location.h)
- [output_json.cpp](file://src/utils/output_json.cpp)
- [typedefs.h](file://src/structures/typedefs.h)
</cite>

## 目录
1. [简介](#简介)
2. [unassigned数组的生成机制](#unassigned数组的生成机制)
3. [输出格式详解](#输出格式详解)
4. [业务含义与诊断价值](#业务含义与诊断价值)
5. [典型场景示例](#典型场景示例)
6. [与routes部分的互补关系](#与routes部分的互补关系)

## 简介
`unassigned` 数组是VROOM求解器输出JSON中的关键组成部分，用于列出所有因各种约束条件而未能被分配到任何车辆路线中的任务。该列表为用户提供了关于问题建模合理性的重要反馈信息，帮助识别潜在的建模缺陷或资源配置不足的问题。

**Section sources**
- [solution.h](file://src/structures/vroom/solution/solution.h#L21-L29)

## unassigned数组的生成机制
`unassigned` 数组来源于 `Solution` 结构体中的 `unassigned` 成员变量，其类型为 `std::vector<Job>`。在求解过程中，当某个任务由于容量、时间窗、技能匹配或其他约束无法被插入任何可行路线时，该任务将被移出所有候选路线并加入此列表。最终，该列表作为求解结果的一部分被序列化输出。

序列化逻辑实现在 `output_json.cpp` 文件中的 `to_json(const Solution&, bool)` 函数中，通过遍历 `sol.unassigned` 向量，将每个未分配任务转换为对应的JSON对象。

**Section sources**
- [solution.h](file://src/structures/vroom/solution/solution.h#L21-L29)
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)

## 输出格式详解
每个 `unassigned` 数组中的元素代表一个未分配的任务，包含以下字段：

- **id**: 任务的唯一标识符（`Id` 类型）。
- **location**: 当任务位置包含坐标信息时，以 `[经度, 纬度]` 的数组形式输出。
- **location_index**: 当任务位置包含用户指定的索引时，输出该索引值。
- **type**: 任务类型，字符串形式，可能值为 `"job"`（普通任务）、`"pickup"`（取货）或 `"delivery"`（送货）。
- **description**: 任务的可选描述信息（如果非空）。

这些字段的生成逻辑在 `output_json.cpp` 的 `to_json` 函数中实现，根据 `Job` 对象的属性进行条件性添加。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)
- [job.h](file://src/structures/vroom/job.h#L21-L74)
- [location.h](file://src/structures/vroom/location.h#L18-L54)
- [typedefs.h](file://src/structures/typedefs.h#L112-L112)

## 业务含义与诊断价值
`unassigned` 列表反映的是求解器因以下一种或多种约束而无法纳入任何路线的任务集合：
- **容量约束**：车辆载重或体积不足以承载任务需求。
- **时间窗约束**：任务的时间窗口与所有可能路线的时间安排冲突。
- **技能匹配**：没有车辆具备执行该任务所需的特定技能。
- **最大任务数限制**：路线已达到最大允许任务数量。
- **优先级与前置约束**：高优先级任务或存在前置依赖的任务无法满足顺序要求。

该列表是诊断问题建模合理性的重要依据。例如，大量任务未分配可能表明车辆资源不足、时间窗设置过严或技能配置错误，从而指导用户调整输入参数或优化模型设计。

**Section sources**
- [typedefs.h](file://src/structures/typedefs.h#L179-L189)
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)

## 典型场景示例
假设一个配送场景中，某取货任务因所需技能（如冷藏）未被任何车辆配置而无法分配，其在 `unassigned` 数组中的输出可能如下：
```json
{
  "id": 101,
  "location": [2.3522, 48.8566],
  "type": "pickup",
  "description": "取货-生鲜食品"
}
```
此输出明确指出了问题所在，便于用户快速定位并修正车辆技能配置。

**Section sources**
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)

## 与routes部分的互补关系
`unassigned` 部分与 `routes` 部分共同构成了完整的求解结果。`routes` 列出了所有已成功规划的任务及其执行顺序，而 `unassigned` 则补充了未能规划的任务信息。两者结合，使得用户能够全面了解求解器的分配情况：既能看到成功的路线安排，也能识别出失败的任务，从而进行整体评估和优化。这种互补关系确保了输出结果的完整性和诊断的全面性。

**Section sources**
- [solution.h](file://src/structures/vroom/solution/solution.h#L21-L29)
- [output_json.cpp](file://src/utils/output_json.cpp#L75-L134)