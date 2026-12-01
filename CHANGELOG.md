# Changelog

## [0.2.2] - 2026-12-01

维护版：只收敛动效语言与文案，不新增能力。配置键、宿主 DOM 契约、点击热区逻辑均未改动。

### Changed

- **折叠 / 展开动效收敛到统一语法**：折叠改为 79ms 退场曲线 `cubic-bezier(0.32,0,0.67,0)`
  （= 进场 × 0.72）淡出并向「插件」行方向移动 4px，完全淡出后才收回占位；展开改为 110ms 进场曲线
  `cubic-bezier(0.23,1,0.32,1)`。全部只动 `opacity` 与 `transform`，零弹跳。
- **可打断**：折叠相位改挂在 `<html data-sf-phase>` 上（`folded` / `exit` / `reveal` / `open`），
  状态用 CSS `transition` 表达。展开途中再点折叠、折叠途中再点展开，都会在当前计算值上接着走，
  不再等上一次过渡播完。
- **行尾箭头跟随相位**：旋转从「查询行元素后再写属性」改成直接读 `data-sf-phase`，
  与分组同一时刻、同一曲线转动；折叠从 `exit` 起就转。去掉 `data-sf-folded` 属性
  （`data-sf-header` 保留，仅作排查标记）。
- **设置页开关**：滑块位移 110ms；底色从 `background-color` 过渡改成 `::before` 的 `opacity` 翻牌，
  不再对颜色属性做过渡；补按下态。
- **文案**：「收回延迟」非法值与钳制范围、`0` 的含义在三处说明里统一；
  「折叠插件入口」的说明按「移出分组的入口」数量动态写出折叠后侧栏实际剩几行。

### Added

- `prefers-reduced-motion: reduce` 分支（此前全仓 0 处）：折叠、箭头、开关的过渡时长归零，
  但状态仍可辨识——入口在 / 不在、箭头朝下 / 朝右、滑块在左 / 在右。
- 「恢复默认」改为两次点击生效，3 秒内不再点自动取消（一次点击会同时改折叠行为、折叠状态、
  入口列表三样东西，且没有撤销）。
- 侧栏没有其他插件入口时，设置页的折叠开关不再渲染（避免一个按下去没有反应的开关），只留一行说明。

### Docs

- README 中英按交付宪章第四节 12 段重写，首屏写明**维护模式**（只修宿主适配类问题，不加新能力）
  和一句话迁移建议；徽章补 npm 版本。
- 新增 `ROADMAP.md`：维护级清单（宿主 0.2.x 适配窗口、0.3.0 解除维护的判定条件、
  上游合入后的归档路径），含「明确不做」与风险登记。
- `package.json`：版本 `0.2.2`，`description` 重写为可验证细节（268 字符），补 `ROADMAP.md` 到 `files`。

### Validation

- `node --check client.js`、`node --check index.js` 通过；`node scripts/sanitize-check.mjs` 报
  `clean (0 hits)`。
- 离线 harness（假 React + 假 DOM，不入库）真跑模块工厂，26 项检查全绿：渲染出的样式表只含
  110ms / 79ms 两档与两条规定曲线、`display:none` 只在 `folded` 相位、`reveal` 相位禁过渡、
  三条 `prefers-reduced-motion` 覆盖、四组相位切换（folded → exit → folded、folded → reveal → open、
  exit 途中接 open、open 途中接 exit）与幂等性。
- 未做真实浏览器验收：布局、实际过渡观感、宿主插槽生命周期仍未在运行中的 DSH 上执行。

## [0.2.1] - 2026-11-29

### Verified

- Inspected the installed DSH **0.2.2-rc.5** packages under
  `/opt/homebrew/lib/node_modules/@deepseek-ai/dsh/node_modules/@deepseek-ai/`.
  `dsh-client-ui-sidebar/lib/client.js` still reads `sidebar.panellist` registrations
  as `{ options: { id, order, label } }` and subscribes to that slot.
  `dsh-cordis-client-runner/lib/client.js` still supplies `slots: ctx.get('slots')`;
  `dsh-client-ui-renderer/lib/client.js` implements `entriesOfSlot(key)` and `subscribe(key, fn)`.
- The sidebar bundle retains `hHd-Xa_root`, `hHd-Xa_collapsed`, `hHd-Xa_fading`,
  `hHd-Xa_railIn`, `hHd-Xa_panelList`, `hHd-Xa_panelEntry` and `hHd-Xa_panelRow`.
  `PanelRow` now wraps its accessible button in a panel-entry div with an optional Unpin button.
  `FIXED_PANEL_ID` remains `plugins`; `dsh-client-ui-plugin-manager/lib/client.js`
  still registers that Plugins row. The layout bundle retains `shell.overlay` and
  `data-sidebar-collapsed`; sidebar wide content carries `data-sidebar-scrollport`.
- Native `PanelMoreMenu` renders `sidebar.panellist.actions` and owns separate,
  in-memory pin choices (`src/client/panel-pins.ts`). It overlaps with folding in
  purpose, but no pin API is exposed by the layout service. Keep its controls and
  state intact: expanding our fold cannot restore a natively unpinned row.

### Fixed

- Replace the broken panel-list direct-child button selectors with slot-label-based
  matching of wrapped panel buttons. Hide the entire wrapper so an orphan Unpin
  control is not left behind. Restore the Plugins chevron to the 30px click zone by
  clearing that row's now-unused native Unpin padding.
- Scope folding and click matching to wide scrollport content, excluding fading,
  settled rail and collapsed drawer states. A timer finding no visible header now
  leaves fold state alone. CSS-module suffixes and `aria-label` remain a documented
  fallback because there is no public row DOM/id contract; no new translated-text
  matching, host pin mutation or More click handler was added.

### Changed

- Version `0.2.1`; engines: Node `>=20`, DSH `>=0.2.2-rc.1 <0.3.0`.
- Updated both READMEs with the inspected DOM fallback and independent More pin state.

### Validation limits

- `node --check client.js` and `node --check index.js` passed. A DOM-only fixture
  using the installed class map passed 15 selector/handler checks, including
  More isolation, hot-zone clicks, attribute cleanup and fade/rail/drawer exclusions.
- These are installed-build inspection and isolated harness results, not a live DSH
  smoke test. Headless Chrome crashed before producing fixture results; browser
  layout, transitions, real slot lifecycle and auto-collapse timing remain unexecuted.

## [0.2.0] - 2026-11-11

### Added

- **自动收回**：展开分组后自己收回去，三个触发条件——
  ① `autoCollapseDelayMs`（默认 `5000` 毫秒）内无操作；② 点开分组里任意入口立即收回；③ 指针离开侧栏（可选，默认关）。
  展开期间 `pointermove` / `keydown` 都会重置计时（先清后设）；收起、卸载、切到图标轨道时一律清掉计时器。
- 设置页新增「折叠行为 / Fold behaviour」分区：自动收回开关、收回延迟（毫秒，1000–30000，0 = 不收）、
  点击入口后立即收回、指针移出收回，以及「恢复默认」。
- Host Config 新增 4 个 `volatile()` 键：`autoCollapse` / `autoCollapseDelayMs` / `collapseOnEntryClick` / `collapseOnPointerLeave`。

### Changed

- 设置页信息层级重排为三段：折叠总开关 / 折叠行为 / 收进分组的入口，每段一行说明 + 控件。
- `client.js` 与 `index.js` 在两个工作副本（发布源与本地 dev 副本）之间逐字一致，仅包名字符串不同。

### Fixed

- **修好 0.1.0 的包名不一致（装不上的根因）**：`package.json` 已是 `dsh-sidebar-fold-native`，
  但 `cordis.patch.yml` 的 `insert.name`、`index.js` 的 `export const name`、`client.js` 的模块 `id` 与 `PKG_ID`
  还是旧的 `@veritaswiki/dsh-sidebar-fold`。Loader 按包名解析模块，四处不一致会让插件装上后加载失败；
  本版四处统一为 `dsh-sidebar-fold-native`。

## [0.1.0] - 2026-11-11

First public release.

> Version note: earlier iterations used internal sequence numbers (the sections below). The public series restarts here at 0.1.0; internal numbers are not carried over.


本项目遵循 [Keep a Changelog](https://keepachangelog.com/) 与 [语义化版本](https://semver.org/)。

## [Unreleased]

## [1.1.0] - 2026-11-10

运行时行为与 1.0.0 完全一致（`client.js` / `index.js` 除包名字符串外逐字未变）；本版是打包与发布层。

### Changed

- 包名改为 `@veritaswiki/dsh-sidebar-fold`：`package.json` 的 `name`、`index.js` 的 `name` 导出、
  `client.js` 的模块 id 与 `PKG_ID`、`cordis.patch.yml` 的 `insert.name` 四处逐字一致。
  原因：npm 上不带 scope 的 `dsh-sidebar-fold` 已被其他作者占用。
- `@deepseek-ai/schemastery` 从 `dependencies` 移到 `peerDependencies`，范围写成 `>=3.19.0-0`（带显式预发布分支），
  否则 harness 的 rc 版本会被静默排除。

### Added

- `publishConfig: { "access": "public", "provenance": true }`，为后续 npm 发布准备（本版尚未发包）。
- `assets/icon-180.png`：由 `icon.svg` 渲染的 180×180 位图（awesome 条目只收位图）。
- `engines.node: ">=20"`，与 CI 使用的 Node 版本对齐。
- `files` 补 `README.en.md`、`CHANGELOG.md`、`LICENSE`、`assets/icon-180.png`。
- `scripts/sanitize-check.mjs` 扩展 needle：私钥、本机 home 路径、私有包前缀（拼接写法，避免本文件自报家门）、Tailscale 100.x 段、
  内网网关名、云厂商标识、API key 与 GitHub token 前缀。
- README（中英）补 badge 行与「已知限制 / Known limitations」：依赖宿主侧栏 DOM 结构、失效时 fail-open、
  只处理展示层、图标轨道（rail）态不折叠。

## [1.0.0] - 2026-11-10

首个公开版本。

### Added

- 「插件」行行尾箭头：点击折叠 / 展开插件入口分组；折叠后侧栏只留「插件」「更多」两行。
- `设置 → 左侧插件入口` 配置页：折叠总开关、「收进分组的入口」逐项开关，以及「全部收进 / 全部移出」。
- 插件管理详情页复用同一个配置页（`plugins.bundle.config`）。
- 状态双写：Host Config（`folded` / `excluded`，`volatile()`）+ `localStorage`（首帧防闪烁与只读兜底）。
- 侧栏收成图标轨道时自动跳过折叠与点击接管。
- `locale/zh.json`、`locale/en.json` 提供插件名与描述。

### Changed

- 公开包名统一为 `dsh-sidebar-fold`：`package.json` 的 `name`、`index.js` 的 `name` 导出、
  `client.js` 的模块 id 与 `PKG_ID`、`cordis.patch.yml` 的 `insert.name` 全部逐字一致。
- 依赖 `@deepseek-ai/schemastery` 由 DSH 自带，不再随包 vendored `node_modules`。
- 补齐开源元数据：`license`、`keywords`、`repository`、`homepage`、`bugs`、`engines.dsh`。

### Notes

- 折叠选择器按 DSH 0.2.2-rc.1 实测（`[class*="_panelList"] > button[aria-label]`）。
  宿主 DOM 结构变化时 **fail-open**：最坏情况是不再隐藏入口，不报错、不挡点击、不损坏配置。
- 只折叠展示，不改变任何插件本身。
