# dsh-sidebar-fold — 左侧插件折叠

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node >= 20](https://img.shields.io/badge/node-%3E%3D20-339933.svg)](https://nodejs.org/en/download)
[![DSH 0.2.x](https://img.shields.io/badge/dsh-0.2.x-5A67D8.svg)](#兼容性)
[![npm version](https://img.shields.io/npm/v/dsh-sidebar-fold-native.svg)](https://www.npmjs.com/package/dsh-sidebar-fold-native)

把 DSH 左侧栏里的插件入口折叠进「插件」这一行的分组里：行尾一个小箭头展开，**展开后没人管就自己收回**；设置页里逐项决定哪些入口进分组、多久收回。

**只折叠展示，不改变任何插件本身。**

> **维护模式（自 0.2.2 起）**：本仓只修宿主适配类问题——DSH 版本升级导致的 DOM 变化、失效、报错。
> 不再新增能力：不加折叠形态、不加主题定制、不加配置项。
>
> **迁移建议**：如果你只需要「把插件入口折叠起来」这一件事，可以换上游 [drscrewdriver/dsh-sidebar-fold](https://github.com/drscrewdriver/dsh-sidebar-fold)，它的用户基数更大、适配面更广。
> 本仓保留的差异只有三点：**自动收回**（展开后按延迟自己收回）、**逐项开关**（每个入口单独决定进不进分组）、**图标轨道不接管**（侧栏收成图标轨道时完全不干预）。

## 这是什么

- 它把官方「插件」这一行变成折叠分组的标题行：点行尾箭头折叠或展开分组，点行内其他位置仍然是正常的打开插件页。
- 没移出任何入口时，折叠后侧栏只留「插件」「更多」两行；展开后按「折叠行为」的设置自己收回。
- 设置页 `设置 → 左侧插件入口` 里逐项开关决定哪些入口进分组、自动收回多久、收回的三个触发条件。

**它不做什么**：不注入、不改写、不代理任何插件；不新增侧栏入口；不弹菜单；不接管宿主的固定（pin）与「更多」菜单；不改任何插件的行为和数据。它只做三件事——生成一小段 `<style>`、在 document 捕获阶段截住「插件」行右侧 30px 热区的点击、展开后跑一个负责自动收回的 `setTimeout`。

## 30 秒上手

**方式 A：让 Agent 用 `plugin_manager` 安装（推荐）**

在 DSH 里说「装 `dsh-sidebar-fold-native`」，Agent 会调：

- `action: "install_bundle"`，`target` 填安装 spec：
  - 已 clone 到本地：`file:/abs/path/to/dsh-sidebar-fold`
  - 或仓库：`github:veritaswiki/dsh-sidebar-fold`
- 装完 `action: "set_bundle"` 启用。

**方式 B：手动挂到 profile**

1. 把仓库放在任意目录（下面记作 `/abs/path/to/dsh-sidebar-fold`）。
2. 编辑 profile 的 `package.json`（`~/.dsh/profiles/<profile>/package.json`）：
   - `dependencies` 里加 `"dsh-sidebar-fold-native": "link:/abs/path/to/dsh-sidebar-fold"`
   - `dsh.profile.bundles` 数组里加 `"dsh-sidebar-fold-native"`
3. 在 profile 目录安装依赖（DSH 下次启动时也会自行安装）。

装完即生效，默认就是折叠态。npm 上的包名是 `dsh-sidebar-fold-native`：不带 scope 的 `dsh-sidebar-fold` 已被别的作者占用，仓库名保持不变。

## 它如何工作

**宿主接口**：客户端包（`dsh.client`，web，`immediately`）注入 `@deepseek-ai/dsh-client-ui-sidebar` 与 `@deepseek-ai/dsh-client-ui-settings`，只向 `sidebar.panellist` 插槽读取入口清单（`id` / `order` / `label`），向 `shell.overlay` 挂一个无渲染引擎，向 `settings.section` 与 `plugins.bundle.config` 挂同一个设置页。不引用任何 Harness Client 包的运行时导出。

**数据**：折叠状态、移出分组的入口列表、四项折叠行为，双写到 Host Config（profile 的 Cordis 配置，权威来源，跨端口跨浏览器）与 `localStorage`（首帧防闪烁的只读兜底）。

**UI**：引擎生成一小段 `<style>`，按 `<html data-sf-phase>` 的相位隐藏分组内的入口行；「插件」行右侧 30px 热区在 document 捕获阶段被截住，只切换折叠、不触发面板跳转；展开后跑一个 `setTimeout` 负责自动收回，任何指针 / 键盘操作先清后设。

## 配置

`index.js` 的 Schemastery `Config`（全部 `volatile()`，热更新不重启插件）：

| 键 | 类型 | 默认 | 后果 |
| --- | --- | --- | --- |
| `folded` | boolean | `true` | 当前折叠状态；装完默认折叠 |
| `excluded` | string[] | `[]` | 不参与折叠的入口 id；列在这里的入口始终单独显示 |
| `autoCollapse` | boolean | `true` | 关掉后展开不再自动收回，需手动点箭头 |
| `autoCollapseDelayMs` | number | `5000` | 无操作多少毫秒后收回；`0` = 不自动收 |
| `collapseOnEntryClick` | boolean | `true` | 点开分组里任意入口后立即收回 |
| `collapseOnPointerLeave` | boolean | `false` | 指针离开侧栏区域时收回 |

**非法值行为**：`autoCollapseDelayMs` 统一走 `normalizeBehavior()`——非数字回退默认 `5000`；`≤0` 归零（不自动收）；其余夹到 `1000–30000` 并取整。`excluded` 里非字符串的项被丢弃。`folded` 非布尔值回退 `true`。写入前全部归一化，Host Config 里不会留下越界值。

## 指令与界面

本插件**没有斜杠指令**，全部通过界面完成。

| 位置 | 元素 | 行为 |
| --- | --- | --- |
| 侧栏「插件」行 · 右端 30px | 行尾箭头 ⌄ / › | 折叠或展开分组；方向与分组同步旋转；点行内其他位置照常打开插件页 |
| 设置弹窗左栏 | 本插件的独立图标 | 与「通用设置」的默认齿轮区分开 |
| 设置弹窗 `左侧插件入口` | 折叠总开关 | 折叠 / 展开；可反复切换 |
| 同上 · 折叠行为 | 自动收回、收回延迟、点击入口后立即收回、指针移出侧栏时收回 | 四项独立开关；关掉自动收回后延迟输入框转为禁用 |
| 同上 · 折叠行为 | 恢复默认 | 复位折叠行为、折叠状态与入口列表；**点两次才生效**，3 秒内不再点就自动取消 |
| 同上 · 收进分组的入口 | 每行一个开关 + 全部收进 / 全部移出 | 逐项决定谁进分组；侧栏还没有其他入口时只显示一行说明，不出现无效开关 |
| 插件管理 · 本插件详情 | 同一张设置页 | 与设置弹窗里是同一份配置、同一套措辞 |

## 交互与动效

遵循同系列插件共用的交付宪章第二节的动效语法：进场 `cubic-bezier(0.23,1,0.32,1)` 110ms，退场 `cubic-bezier(0.32,0,0.67,0)` 79ms（= 进场 × 0.72），只动 `transform` 与 `opacity`，零弹跳，状态用 `transition` 表达以便中途打断。

- **折叠 / 展开**：分组内的入口淡出并朝「插件」行方向移动 4px（79ms），淡出结束才收回占位；展开时先落起点再淡入（110ms）。箭头与分组用同一相位、同一曲线旋转。
- **展开中再点**：相位直接切到目标，`transition` 从当前计算值接着走，不等上一次播完。
- **设置页开关**：滑块位移与底色翻牌都是 110ms，底色用 `::before` 的 `opacity` 过渡，不动 `background-color`。
- **减少动态**：`@media (prefers-reduced-motion: reduce)` 下所有折叠 / 开关过渡时长归零，但状态照样区分得出来——入口要么在、要么不在，箭头要么朝下、要么朝右，滑块要么在左、要么在右。

## 已知限制与失败行为

- **依赖宿主侧栏 DOM。** 折叠靠 `_root` / `_collapsed` / `_fading` / `_panelList` / `_panelEntry` / `_panelRow` 这些 CSS-module 后缀与行标题（`aria-label`）定位，宿主没有公开的行级 DOM / id 契约；0.2.1 起另有一条 `[data-sidebar-scrollport]` 稳定标记作为宽内容的边界。宿主改 DOM 后折叠可能失效。
- **失效是 fail-open 的**：最坏情况是不再隐藏入口（或箭头也不显示），不报错、不挡点击、不损坏配置。所有读取都包在 try/catch 里，失败即退回「不折叠」。
- **折叠时占位是一次收起的**：淡出结束后才把高度让出来，所以侧栏会紧一下，但不会出现「内容已经消失、行还在占位」的空档，也不会连跳两次。（动效语法不允许动 `height`，尺寸回收只能是这一步。）
- **图标轨道（rail）态不折叠**：行宽小于 80px 时既不折叠也不接管点击，图标本身就是紧凑形态。
- **原生「更多」保留独立固定状态**：只影响已挂载的面板行，不接管「更多」及其菜单、不调用宿主固定回调；展开分组不会找回已在「更多」里取消固定的入口。
- **按行标题匹配**：两个入口标题完全相同会把它们一起折叠（罕见）。
- **热区与宿主重叠**：右端 30px 与宿主原本的点击区域重叠，靠 document 捕获阶段处理；自定义主题改了行内布局可能偏移。
- **自动收回只认 `pointermove` 与 `keydown`**：纯触屏、且不产生指针移动时计时器不会重置（仍会按延迟收回）。「指针离开侧栏」用侧栏容器矩形判断，主题把容器改得过大或过小都可能偏。

## 兼容性

| 项 | 区间 / 要求 |
| --- | --- |
| DSH | `>=0.2.2-rc.1 <0.3.0`（`engines.dsh`）；选择器按 0.2.2-rc 系列实测 |
| Node | `>=20` |
| 平台 | 仅 web 客户端（`dsh.client.platform: "web"`）；宿主侧只用到 `@deepseek-ai/schemastery`（DSH 自带） |
| 浏览器 | 需要 `:has()` 与 `transition`；`prefers-reduced-motion` 被尊重 |

宿主 0.3.0 的适配计划与「何时解除维护」的判定条件写在 [ROADMAP.md](ROADMAP.md)。

## 更新计划

见 [ROADMAP.md](ROADMAP.md)。当前版本 `0.2.2` 属于维护版：只做宿主适配与动效收敛，不加新能力。

## 卸载与回滚

- **卸载**：`plugin_manager` 的 `remove_bundle`，或从 profile 的 `package.json` 里删掉 `dependencies` 与 `dsh.profile.bundles` 两条后重装依赖。
- **卸载后**：注入的 `<style>` 与 `<html data-sf-phase>` 标记随组件卸载一起消失，「插件」行恢复成普通行，插件入口全部照常显示。
- **回滚到上一版**：把 profile 里的依赖版本固定回 `0.2.1` 即可；折叠配置（`folded` / `excluded` / 四个行为键）键名未变，无需迁移。

## License

MIT © 2026 veritaswiki
