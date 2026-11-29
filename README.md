# dsh-sidebar-fold — 左侧插件折叠

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node >= 20](https://img.shields.io/badge/node-%3E%3D20-339933.svg)](https://nodejs.org/en/download)
<!-- npm 徽章：等首次发包后再开，位置留在这里。
[![npm version](https://img.shields.io/npm/v/dsh-sidebar-fold-native.svg)](https://www.npmjs.com/package/dsh-sidebar-fold-native)
-->

把 DSH 左侧栏里的插件入口折叠进「插件」这一行的分组里：行尾一个小箭头展开，**展开后没人管就自己收回去**；设置页里逐项决定哪些入口进分组、多久收回。

**只折叠展示，不改变任何插件本身。**

## 功能

- **行尾箭头折叠 / 展开** —— 官方「插件」行最右侧多一个小箭头（▾ / ▸），点它就是展开 / 折叠分组；点行内其他位置仍然照常打开插件页。折叠后侧栏只留「插件」「更多」两行。
- **自动收回** —— 展开后按「折叠行为」的设置自己收回去，三条触发：① N 毫秒无操作（默认 5000ms，1000–30000 可调，0 = 不自动收）；② 点开分组里任意入口（立即收回，不等超时）；③ 指针离开侧栏（可选，默认关）。展开期间移动指针或敲键盘都会重新计时。
- **设置页逐项开关** —— `设置 → 左侧插件入口` 里有折叠总开关、折叠行为四项、以及「收进分组的入口」列表：逐项开关决定哪些入口参与折叠、哪些始终单独显示，另有「全部收进 / 全部移出」和「恢复默认」。
- **插件详情页复用同一页** —— 在插件管理里点开 `dsh-sidebar-fold-native`，看到的是同一个配置页。
- **图标轨道不折叠** —— 侧栏收成图标轨道（rail）时不折叠、不接管点击，图标本身就是紧凑形态。
- 默认折叠，装完即生效。

## 它做了什么、不做什么

只做三件事：

1. 生成一小段 `<style>`，隐藏分组内的入口行；
2. 在 document 捕获阶段截住「插件」行右侧 30px 热区的点击，只切换折叠，不触发面板跳转；
3. 展开后跑一个 `setTimeout` 负责自动收回，任何指针/键盘操作先清后设，收起、卸载、切图标轨道一律清掉。

不注入、不改写、不代理任何插件；不新增侧栏入口；不弹菜单。卸载后那段 `<style>` 随之消失。颜色 / 字号 / 分割线只取自宿主主题 token（`--dsw-alias-*`），不硬编码色值，也不引用任何 Harness Client 包。

## 安装

本插件是 DSH（Cordis）bundle，两种装法。

### 方式 A：让 Agent 用 `plugin_manager` 安装（推荐）

在 DSH 里对 Agent 说「装 `dsh-sidebar-fold-native`」，它会调 `plugin_manager`：

- `action: "install_bundle"`，`target` 填安装 spec：
  - 已 clone 到本地：`file:/abs/path/to/dsh-sidebar-fold`
  - 或 GitHub 上的仓库：`github:veritaswiki/dsh-sidebar-fold`
- 装完 `action: "set_bundle"` 启用。

> npm 上的包名是 `dsh-sidebar-fold-native`：不带 scope 的 `dsh-sidebar-fold` 已被别的作者占用，仓库名保持不变。

### 方式 B：手动挂到 profile

1. 把仓库放在任意目录（下面记作 `/abs/path/to/dsh-sidebar-fold`）。
2. 编辑 profile 的 `package.json`（`~/.dsh/profiles/<profile>/package.json`）：
   - `dependencies` 里加 `"dsh-sidebar-fold-native": "link:/abs/path/to/dsh-sidebar-fold"`
   - `dsh.profile.bundles` 数组里加 `"dsh-sidebar-fold-native"`
3. 在 profile 目录安装依赖（DSH 下次启动时也会自行安装）。

### 依赖说明

`index.js` 需要 `@deepseek-ai/schemastery`（Host 侧 Config 校验）。**DSH 自带这个包，正常安装不需要另装**；`package.json` 把它写在 `peerDependencies`（范围 `>=3.19.0-0`，带显式预发布分支，否则会静默排除 harness 的 rc 版本）。本仓库不带 `node_modules`。

## 版本耦合与 fail-open

- 折叠依赖 DSH 侧栏把面板行渲染成 `[class*="_panelList"] > button[aria-label="…"]`，并依赖外层 `_root` / `_collapsed` / `data-sidebar-collapsed` 标记侧栏形态。这套选择器按 **DSH 0.2.2-rc.1** 实测；`package.json` 的 `engines.dsh` 记为 `>=0.2.2-rc.1`。
- **fail-open**：DSH 升级若改掉上述 DOM 结构，最坏情况是**折叠不再隐藏**（箭头仍在，或连箭头也不显示），**不会报错、不会挡住点击、不会损坏任何配置**。所有读取都用 try/catch 包住，失败即退回默认行为（不折叠）。
- 升级后若发现折叠失效，适配点只有 `client.js` 里的 `SIDEBAR_SCOPE` 常量与 `foldRules()` / `chevronRules()` 两个函数。

## 配置

`index.js` 的 Schemastery `Config`（全部 `volatile()`，热更新不重启插件）：

| 键 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `folded` | boolean | `true` | 当前是否收起；装完默认就是收起态 |
| `excluded` | string[] | `[]` | 不参与折叠的入口 id（设置页里逐项关掉的那些） |
| `autoCollapse` | boolean | `true` | 展开后是否自动收回 |
| `autoCollapseDelayMs` | number | `5000` | 无操作多少毫秒后收回；`0` = 不自动收，其余夹在 1000–30000 |
| `collapseOnEntryClick` | boolean | `true` | 点开分组里任意入口后立即收回 |
| `collapseOnPointerLeave` | boolean | `false` | 指针离开侧栏区域时收回（容易误收，默认关） |

## 持久化

折叠状态与「移出分组的入口」列表**双写**：

| 位置 | 角色 |
| --- | --- |
| Host Config（profile 的 Cordis 配置，字段 `folded` / `excluded` / `autoCollapse` / `autoCollapseDelayMs` / `collapseOnEntryClick` / `collapseOnPointerLeave`） | 权威来源，跨端口、跨浏览器同步 |
| `localStorage`（`dsh.sidebar-fold.folded` / `.excluded` / `.behavior`） | 首帧防闪烁；Host Config 不可用时的只读兜底 |

读取时优先 Host Config，写入时两边同时写。Host Config 用 `volatile()` 声明，热更新不重启插件。

注意：`localStorage` 跟页面来源（端口）走，换端口等于换来源，那份缓存会回默认折叠——但 Host Config 那份仍然生效。

## 文件

| 文件 | 作用 |
| --- | --- |
| `package.json` | bundle 清单：`dsh.bundle.patch` + `dsh.client`（web，立即加载） |
| `cordis.patch.yml` | 插入 `sidebar-fold` Loader 行（`insert.name` 必须等于包名） |
| `index.js` | Host 侧：声明 volatile `Config`、关掉自动生成的通用表单 |
| `client.js` | 客户端全部逻辑：折叠引擎、行尾箭头、设置页 |
| `locale/zh.json`、`locale/en.json` | 插件管理页标题与描述 |
| `icon.svg` | 插件图标 |

## 已知限制

- **依赖宿主侧栏 DOM。** 静态检查已安装的 **DSH 0.2.2-rc.5** 构建，确认展开内容的 `[data-sidebar-scrollport]` 标记及 `_root`、`_collapsed`、`_fading`、`_panelList`、`_panelEntry`、`_panelRow` 类名后缀。标题与顺序来自 `sidebar.panellist`；宿主没有公开行级 DOM/id 契约，CSS-module 子串与 `aria-label` 仍是兜底定位。折叠隐藏整行 wrapper（含取消固定按钮），宿主改 DOM 后可能失效。
- **失效是 fail-open 的**，不是崩溃：最坏情况只是不再隐藏入口（或箭头也不显示），不报错、不挡点击、不损坏配置；所有读取都包在 try/catch 里，失败即退回「不折叠」。
- **只处理展示层。** 不注入、不改写、不代理任何插件，不新增侧栏入口，不弹菜单；卸载后那段 `<style>` 随之消失，插件本身的行为一点不受影响。
- **图标轨道（rail）态不折叠。** 侧栏收成图标轨道时既不折叠也不接管点击，行宽小于 80px 时直接跳过，图标本身就是紧凑形态。
- **原生「更多」保留独立固定状态。** 本插件只隐藏已挂载的面板行，不接管「更多」及菜单、不调用宿主固定回调。展开分组不会找回已在「更多」里取消固定的入口，需先在那里重新固定；宿主淡出、轨道与隐藏抽屉状态跳过。两者用途重叠，但不共享状态。
- 分组按「行标题」（`aria-label`）匹配；两个入口标题完全相同会把它们一起收起（罕见）。
- 「插件」行右侧 30px 是折叠热区，与宿主原本的点击区域重叠，靠 document 捕获阶段处理；若自定义主题改动了行内布局，热区可能偏。
- 设置页里的顺序 = 侧栏插槽的 `order`。
- **自动收回依赖指针/键盘事件。** 展开后只认 `pointermove` 与 `keydown`；只用触屏、且不产生指针移动时，计时器不会被重置（仍会按延迟收回）。「指针离开侧栏」用侧栏容器矩形判断，自定义主题若把侧栏容器改得过大/过小，这条可能偏。

## 开发与检查

```bash
node --check index.js
node --check client.js
node scripts/sanitize-check.mjs
```

`scripts/sanitize-check.mjs` 是脱敏门禁：本机绝对路径、私有包前缀、回环地址一律不许出现，命中即退出码 1。CI 只跑这三步（语法检查 + 脱敏门禁），不发布 npm。

## License

MIT © 2026 veritaswiki
