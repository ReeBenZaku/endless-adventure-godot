# 《无尽的进度条（Progress Quest）》C++ &amp; Godot 复刻开发文档

## 1. 项目背景与学习目标
* **项目目标**：使用 **Godot 4** 制作图形界面，使用 **纯 C++17（通过 GDExtension）** 实现核心逻辑，复刻经典零操作挂机 RPG《Progress Quest（无尽的进度条）》。
* **开发者背景**：编程零基础，希望通过实战项目扎实掌握 C++ 基础语法、数据结构、面向对象设计与工程架构。
* **AI 协作规范（启发式导师模式）**：
  * 严禁“饭来张口”：不直接提供完整可复制的业务源码（环境配置文件模板如 `SConstruct`、`.gdextension` 除外）。
  * 以**拆解步骤、提供设计思路、列出 C++ 自查关键词、提出思考题**为主。
  * 开发者编写代码或遇到编译/运行报错后，由导师进行 Code Review 并引导自行修复。

---

## 2. 整体架构：三层解耦

为避免 C++ 核心逻辑被游戏引擎 API 绑架，项目严格划分为三层：

| 层级 | 目录 | 技术栈 | 职责 | 依赖约束 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 核心逻辑层** | `src/core/` | 纯 C++17 | 角色属性、状态机、任务队列、背包、装备生成、成长与存档 | **零引擎依赖**（严禁 `#include` 任何 Godot 头文件） |
| **2. 桥接层** | `src/bridge/` | C++ (GDExtension) | 继承 Godot `Node`，持有核心层实例，将状态与接口暴露给 Godot | 依赖 `src/core/` 与 `godot-cpp` |
| **3. 表现层** | `project/` | Godot 4 + 极少量 GDScript | 负责界面布局与渲染，每帧驱动桥接层并刷新 UI 控件 | 仅调用 `src/bridge/` 暴露的接口 |

&gt; **架构检验标准**：核心层（`src/core/`）脱离 Godot 后，应当能直接编译为一个独立的纯控制台程序运行。

---

## 3. 推荐目录结构

```text
ProgressQuestCpp/
├── godot-cpp/                  # Godot 官方 C++ 绑定库
├── src/
│   ├── core/                   # 纯 C++ 核心逻辑（主要编写区域）
│   │   ├── Hero.h / .cpp       # 角色属性、建号与 Roll 点历史
│   │   ├── ProgressMeter.h     # 通用进度条抽象（任务/经验/主线/支线）
│   │   ├── TaskSystem.h / .cpp # 定时器驱动与状态机
│   │   ├── Inventory.h / .cpp  # 背包、负重与装备槽位
│   │   ├── DataTables.h / .cpp # 静态词库（种族、职业、怪物、装备与词缀）
│   │   └── SaveSystem.h / .cpp # 本地存档序列化与反序列化
│   └── bridge/                 # GDExtension 胶水层
│       ├── register_types.h / .cpp
│       └── PQGameNode.h / .cpp
├── project/                    # Godot 4 工程目录
│   ├── project.godot
│   ├── pq_extension.gdextension
│   └── scenes/                 # 建号界面、主游戏界面等 .tscn
└── SConstruct                  # SCons 编译脚本
```

---

## 4. 分阶段开发路线

### 阶段 0：打通编译管线（Hello GDExtension）
* **目标**：在 Windows + Visual Studio 环境下配置好 `godot-cpp` 与 `SCons`，成功编译出 `.dll`，让 Godot 识别自定义 C++ 节点 `PQGameNode` 并调用测试方法。
* **核心知识点**：`.h` 与 `.cpp` 分离编译、动态链接库（`.dll`）、`ClassDB::bind_method`。
* **验收标准**：Godot 场景挂载 `PQGameNode`，运行时能打印 C++ 返回的测试数据。

### 阶段 1：角色数据与建号 Roll 点
* **目标**：在 `src/core/` 实现角色属性模型与建号逻辑（对应原版 `TNewGuyForm`）。
* **功能清单**：
  * 定义六维属性（STR, CON, DEX, INT, WIS, CHA）、种族、职业、等级、HP/MP 上限。
  * 实现 3d6 随机 Roll 点（每个属性投掷 3 个 6 面骰，范围 3~18）并计算总分。
  * 实现 **Reroll（重随）** 与 **Unroll（回退历史）** 功能。
* **核心知识点**：`struct` vs `class`、`std::string`、现代随机数 `&lt;random&gt;`（`std::mt19937`）、`std::stack` / `std::vector`、边界防崩溃检查。
* **验收标准**：在 Godot 建号界面点击重随/回退，六维属性与总分正确变化且空栈不崩溃。

### 阶段 2：定时器与任务状态机
* **目标**：实现核心的“自动推进”机制（对应原版 `Timer1`、`fTask`、`fQueue`）。
* **功能清单**：
  * 定义 `Task` 结构（描述文本、任务类型、总耗时、当前进度）与任务队列。
  * 提供 `tick(double delta_seconds)` 接口，由 Godot 的 `_process(delta)` 每帧驱动。
  * 实现进度满 100% 后的结算与状态流转（如：前往猎场 -&gt; 击杀怪物 -&gt; 返回城镇 -&gt; 循环）。
* **核心知识点**：`enum class`、`std::queue`、`switch-case` 状态机、帧时间累加与溢出结转处理。
* **验收标准**：游戏运行后，底部进度条自动读满、切换状态文案并无限循环。

### 阶段 3：词库、背包与装备生成
* **目标**：跑通“打怪掉宝 -&gt; 负重满回城 -&gt; 卖垃圾换钱 -&gt; 买更好装备”的核心闭环。
* **功能清单**：
  * 建立静态词库表（先用少量测试数据跑通，后期再扩充）。
  * 背包系统：记录“战利品名称 -&gt; 数量”，计算当前负重与基于 `STR` 的最大负重。
  * 装备槽位：武器、盾牌、防具等，支持“词缀 + 基底”组合命名与品质强弱比较。
* **核心知识点**：`std::map` / `std::unordered_map` vs `std::vector`、`const` 引用传参、字符串拼接。
* **验收标准**：打怪后背包与负重条上涨，满负重自动回城卖空并升级最弱槽位装备。

### 阶段 4：主线、支线、升级与法术
* **目标**：补齐所有成长反馈与四条进度条的联动。
* **功能清单**：
  * 抽离通用的 `ProgressMeter` 结构，复用于任务条、经验条、支线条和主线条。
  * **经验与升级**：杀怪加经验，满级后提升等级、随机增加六维属性、解锁或升级随机法术。
  * **支线 (`QuestBar`) &amp; 主线 (`PlotBar`)**：杀怪推进支线，满后奖励装备并开启新支线；主线满后进入下一幕（序幕 -&gt; 第一幕 -&gt; 第二幕...）。
* **核心知识点**：代码复用与封装（`private` / `public`）、大数值防溢出（`int64_t`）。
* **验收标准**：四条进度条联动运转，角色可正常升级、习得法术并推进章节。

### 阶段 5：本地存档与读档
* **目标**：实现角色进度持久化，重启游戏不丢失状态。
* **功能清单**：
  * 将 `Hero`、属性、装备、背包、法术、主支线进度序列化为文本格式（如 `key=value` 或 JSON）写入本地文件。
  * 实现读档反序列化，以及文件不存在或格式损坏时的错误处理。
* **核心知识点**：`std::ofstream` / `std::ifstream`、文本序列化原理（理解为何不能对含 `std::string`/`std::vector` 的对象直接二进制 `fwrite`）。
* **验收标准**：关闭 Godot 重开后，读取存档能完整还原关闭前的全部状态。

---

## 5. Godot 端 UI 控件对照表

主界面使用 `HBoxContainer` 嵌套三个 `VBoxContainer` 拼出经典三栏布局，底部挂载状态栏：

* **左侧栏**：`Tree` / `ItemList`（角色特征、六维属性、法术列表） + `ProgressBar`（经验条 `ExpBar`）
* **中间栏**：`Tree`（装备栏 `Equips`、背包 `Inventory`） + `ProgressBar`（负重条 `EncumBar`）
* **右侧栏**：`ItemList`（主线 `Plots`、支线 `Quests`） + 两个 `ProgressBar`（`PlotBar`、`QuestBar`）
* **底部栏**：`Label`（当前动作文案） + `ProgressBar`（动作进度条 `TaskBar`）
