# 《1000亿分之一》UI 手册

> 适用版本：**V1.51**（2026-12-06）
> 本手册记录当前 UI 规范、页面结构和交互逻辑。以后修改任何页面布局、筛选栏、弹窗、移动端断点或分享选择页，**先读本手册，再动代码**。
> 代码基准：`G:\YOUX\1000yi\源文件\V1.51_源码`。如果版本已经升级，以新版本源码为准，但本手册的规则继续有效。

---

## 1. 修改 UI 的固定顺序

1. 先读本手册，再读 `人物卡加入说明.md`（只有加人物卡时才需要改人物数据）。
2. 从上一版本复制新目录，不覆盖旧版本。
3. 只在必要的文件里改，优先改 `assets/css/dlc-ui.css` 和 `assets/js/dlc-ui.js`；不要为了一个筛选栏去重写 7MB 的 `normal.html`。
4. 改完必须同步：
   - `normal.html`
   - `original.html`
   - `ur80.html`
   - `index.html` / `1000亿分之一.html`
   - 网页版目录
   - 安卓工程 `app/src/main/assets/web`
5. 做多视口回归（至少 390 / 412 / 360 / 320，桌面 713 或 1000）。
6. 版本号 +0.01，安卓 `versionCode` +10；三份 HTML 的 `?v=` 同步。
7. 重新打 APK / ZIP，核对哈希和包内资源。
8. **上传 GitHub 前必须再次询问用户**；未获明确同意，不能上传、不能改线上 `latest.json` / README / Release。

---

## 2. 页面与文件职责

| 文件/目录 | 职责 |
| --- | --- |
| `index.html`、`1000亿分之一.html` | 启动外壳、版本号 `VERSION` / `BUILD_CODE` |
| `ur80.html` | 三入口启动选择页（原版 / 无限领包 / 欧皇降临） |
| `normal.html` | 主游戏页，包含图鉴、合成、成就、商场、分享、选择人物/成就等全部主要 UI |
| `original.html` | 原版机制入口，UI 结构基本同 `normal.html` |
| `transfer.html` | 存档转移页 |
| `assets/css/dlc-ui.css` | DLC 内容包、图鉴控制栏、分享选择页、排序弹窗、移动端断点的共享覆盖层。**大多数 UI 修复都在这里。** |
| `assets/js/dlc-ui.js` | 注入图鉴控制栏、内容包切换、排序菜单、成就分类菜单、分享选择页 UI |
| `assets/js/v110-nav.js` | 底部导航与页面切换 |
| `使用说明.txt` | 玩家可见的版本说明，随版本更新 |

### 2.1 样式层级

- 基础页面布局在 `normal.html` 的内联 `<style>` 里。
- DLC/图鉴/分享页的覆盖样式在 `assets/css/dlc-ui.css`。
- 同一选择器在 `dlc-ui.css` 末尾的规则会覆盖前面的规则；移动端修复必须放在对应 `@media` 内，并注意书写顺序。
- 不要用 `!important` 解决普通布局问题；只有历史遗留的返回按钮、z-index、隐藏原始控制栏才使用。

---

## 3. 设计令牌与通用尺寸

### 3.1 颜色

浅色主题使用纸张/墨色/金色体系；深色主题通过 `html[data-theme="dark"]` 覆盖。DLC UI 另有：

```css
--dlc-ink:#241b2f;
--dlc-gold:#9a6a24;  --dlc-gold-bg:#f8ecd5;  --dlc-gold-line:#d6b87d;
--dlc-teal:#1f6d66;  --dlc-teal-bg:#e1f2ef;  --dlc-teal-line:#8fc8c1;
--dlc-violet:#65459d; --dlc-violet-bg:#eee7fa; --dlc-violet-line:#b39bda;
```

规则：

- 新组件优先复用现有变量和已有类，不要硬编码新的金色/紫色。
- 深色主题必须单独检查，不能只在浅色下验收。
- 文字与背景对比度按现有页面标准，不要用纯白字压在浅金背景上。

### 3.2 字体与字重

- 全局无衬线字体走 `--sans`，栈为 `Archive, system-ui, "PingFang SC", "Microsoft YaHei", sans-serif`。
- 标题使用现有 `800/850` 字重，正文 `500/600`，按钮 `700/750/800`。
- 不要为局部控件引入新字体；中英文混排沿用页面默认字体。

### 3.3 间距、圆角、层级

| 项目 | 规范 |
| --- | --- |
| 内容区左右内边距 | 16px（分享选择页） |
| 分享页内容列 | `width:min(100%,480px)`，居中 |
| 分享预览列 | `width:min(100%,640px)` |
| 卡片网格 | 2 列，`gap:12px`（图鉴）；选择页按各自 `gap` |
| 筛选行桌面间距 | `gap:8px` |
| 筛选行手机间距 | `gap:4px` |
| 排序按钮高度 | 40px |
| 分类按钮高度 | 36px |
| 成就页签按钮高度 | 34px（外层 40px 左右） |
| 胶囊圆角 | 99px / 999px |
| 弹窗/底部面板圆角 | 顶部 24px（底部面板）、桌面 22px |
| 弹窗层级 | `z-index:2147483647`（遮罩与弹层都使用最高层级） |

---

## 4. 页面骨架

### 4.1 欧气分享选择页

选择人物 / 选择成就使用全屏覆盖层：

```html
<div class="sh-pickwrap" id="shCardPicker">
  <div class="sh-pickpage">
    <button class="sh-pickback" id="shcpBack">‹ 返回</button>
    <div class="sh-pickscroll">
      <section class="binder sh-pickbinder">...</section>
    </div>
    <div class="sh-pickfoot">...</div>
  </div>
</div>
```

规则：

- `.sh-pickpage` 宽 `min(100%,480px)`，高度 100%，内容在 `.sh-pickscroll` 内滚动。
- `.sh-pickscroll` 顶部留 `58px + safe-area-inset-top`，底部留 `100px + safe-area-inset-bottom`，避免被返回按钮和底部操作条压住。
- 底部操作条 `.sh-pickfoot` 固定在页面下方，宽 `min(calc(100% - 24px),456px)`；包含已选数量、清空、取消、完成。
- 选择状态不能被筛选/排序重置；切换筛选只改变列表，不丢已选。

### 4.2 页面级返回按钮

选择人物、选择成就、年龄段等二级页面的返回按钮：

- 贴当前内容列左上，不钉在浏览器视口最左边。
- 桌面：`left:16px; top:14px` 左右。
- 手机（`max-width:760px`）：`left:20px; top:16px`，并叠加 safe-area。
- 按钮高度 34px，圆角胶囊；深色主题使用深色半透明底。
- 不要改成 `position:fixed`；它相对页面容器定位。

---

## 5. 筛选栏规范（重点）

### 5.1 图鉴 / 合成页的基准布局

图鉴页的控制栏由 `dlc-ui.js` 注入，结构是：

```html
<div class="dlc-filters2">
  <button class="dlc-sort">排序方式</button>
  <div class="dlc-rarities">
    <div class="tier-filter" id="tierFilter">
      <button class="rarity N">N</button>
      ...
      <button class="rarity UR">UR</button>
    </div>
  </div>
</div>
```

基准规则：

- `.dlc-filters2`：`display:flex; align-items:center; justify-content:space-between; gap:8px;`
- 排序按钮在左；稀有度组在右。
- `.tier-filter`：`display:flex; gap:8px;`，5 个稀有度胶囊保持紧凑，不拉伸。
- **这是所有“选择人物 / 选择成就”筛选栏的参考实现。**

### 5.2 欧气分享 → 选择人物

结构：

```html
<div class="dlc-filters2">
  <button class="dlc-sort" id="shcpSortBtn">排序方式</button>
  <div class="dlc-rarities">
    <div class="tier-filter" id="shcpGrades">...</div>
  </div>
</div>
```

手机端（`max-width:520px`）必须满足：

```css
.sh-pickbinder .dlc-filters2{
  flex-wrap:nowrap;
  gap:4px;
  align-items:center;
}
.sh-pickbinder .dlc-filters2 .dlc-rarities{
  width:auto;
  flex:1 1 auto;
  min-width:0;
  overflow:visible;
}
.sh-pickbinder .dlc-rarities .tier-filter{
  flex:0 0 auto;
  margin-left:auto;
  justify-content:flex-end;
  flex-wrap:nowrap;
  gap:4px;
  width:max-content;
}
```

含义：

- 排序按钮占左侧自然宽度。
- `.dlc-rarities` 吃掉剩余空间，但自身不强制换行。
- `.tier-filter` 用 `margin-left:auto` 推到右边，同时保持图鉴页的 4px 紧凑间距。
- **不要用 `justify-content:space-between` 直接拉 5 个胶囊**：会把 N/R/SR/SSR/UR 拉得间距过大，视觉松散。
- **不要给 `.dlc-rarities` 设 `width:100%`**：会把稀有度组挤到下一行。
- **不要给 `.dlc-rarities` 设 `overflow:hidden`**：右上角数量小标 `.as-n` 会被裁掉；保持 `overflow:visible`。

窄屏补充：

- `max-width:380px`：排序按钮 `padding:0 8px; font-size:12px`；稀有度胶囊 `padding:.5em .65em; font-size:10.5px`；间距 3px。
- `max-width:360px`：顶部说明 `.dlc-scope .txt` 允许换行，避免 320 宽被截断。
- `max-width:340px`：成就页签、分类、排序控件再缩小一级。

### 5.3 选择成就

结构：

```html
<div class="dlc-control-row ach-filter-row">
  <div class="dlc-state wide binder-state" id="shapTabs">
    <button data-tab="all">全部</button>
    <button data-tab="doing">进行中</button>
    <button data-tab="done">已达成</button>
  </div>
  <div class="trophy-right">
    <button class="dlc-cat" id="shapCatBtn">全部分类</button>
    <div class="ach-sort-control">
      <button class="dlc-sort" id="shapSort">稀有度</button>
      <button class="ach-sort-dir" id="shapSortDir"></button>
    </div>
  </div>
</div>
```

手机端规则：

```css
.sh-pickbinder .ach-filter-row{
  flex-wrap:nowrap;
  gap:4px;
  align-items:center;
}
.sh-pickbinder .ach-filter-row #shapTabs{
  flex:0 1 auto;
  min-width:0;
  overflow:visible;
}
.sh-pickbinder .ach-filter-row .trophy-right{
  width:auto;
  margin-left:auto;
  flex:none;
  gap:4px;
}
```

含义：

- 左侧页签 `全部 / 进行中 / 已达成` 保持一行。
- 右侧“全部分类 + 稀有度排序”贴右，与卡片区右边缘对齐。
- `.trophy-right` 不要 `width:100%`；否则会被挤到下一行。
- 成就排序按钮 `.ach-sort-control .dlc-sort` 是透明、无边框、34px 高的文字按钮；箭头由独立的 `.ach-sort-dir` 提供，不要把箭头塞回文字按钮里。

---

## 6. 弹窗与菜单

### 6.1 排序菜单（人物/图鉴）

`openSortMenu(anchor, selectId)` 根据 `window.innerWidth <= 520` 决定形态：

- 手机：`.dlc-sheet.sort` 底部面板，`.dlc-sheet-scrim` 遮罩，带拖拽把手 `.grab`。
- 桌面：`.dlc-pop.sort` 浮层，锚定在按钮下方；左右和上下都至少留 12px 视口安全边距。
- 关闭方式：点遮罩、点右上角关闭、选择某一项后关闭。
- 选项来自隐藏的原生 `<select>`，不要另造一份数据源。

### 6.2 成就排序菜单

- `openAchSortMenu(anchor, opts)` 总是使用 `.dlc-pop.ach-sort-pop`，不因手机变成底部面板。
- 宽度 248px；右边缘对齐触发按钮，`left` 由 JS 计算并夹在视口内。
- 选项只有“稀有度 / 完成率”；下方显示当前排序和升/降序。
- `aria-expanded` 必须随打开/关闭切换。

### 6.3 分类菜单

- 桌面：`.cat-pop` 浮层。
- 手机：`.cat-sheet` 底部面板，全宽、最大高度 92vh。
- 选中项显示勾选/单选状态；点击遮罩关闭。
- 分类菜单不要覆盖底部安全区操作条；弹层层级使用最高级。

### 6.4 通用要求

- 所有遮罩/弹层 z-index 使用 `2147483647`，不要和页面内容抢层级。
- 弹窗打开时不能让背景滚动穿透。
- 关闭后焦点回到触发按钮，`aria-expanded` 复原。
- 桌面浮层必须夹在视口内；不能出现弹窗左/右被裁切。

---

## 7. 人物选择页逻辑

- 数据来源：当前内容包 + 当前排序 + 当前稀有度/状态筛选。
- 顶部状态：
  - `全部 / 收藏 / 已选`
  - 说明文字显示当前内容包与数量，例如“最多选择 6 张 · 点卡面切换”。
- 卡片：
  - 2 列网格；卡面比例 `52.38%`（宽高比约 84:44）。
  - 选中态 `.sh-bcard.as-picked`：金色内描边 + 左上角勾选圆点。
  - 再点一次取消；最多 6 张；第 7 张不进入选中态。
- 底部：
  - `已选 N / 6`，使用等宽数字。
  - `清空 / 取消 / 完成`；完成才把选择写回分享卡。
  - 清空只清当前选择，不删收藏。
- 筛选/排序只改变列表，不改变已选集合；切走再回来保持已选。
- 年龄段二级页 `#shAgePick` 使用独立返回按钮 `#shAgeBack`，不要复用主返回按钮的显隐逻辑。

## 8. 成就选择页逻辑

- 顶部：
  - `全部 / 进行中 / 已达成` 三页签。
  - 右侧 `全部分类` + `稀有度/完成率` 排序 + 升降序。
- 卡片：
  - 复用 `.ach-card`；选中态 `.ach-card.sh-achpicked`，右上角勾选。
  - 最多 6 个；已选数量显示在底部或顶部状态文本。
- 完成度/分类文案必须与成就数据一致；不要在前端写死数量。
- 隐藏成就 S 系列不计入 UI 总数，按现有 `ACH_DATA` / `ACH.stats` 规则显示。
- 选择成就页的排序弹窗是桌面式浮层，即使在手机上也不要误改成底部面板。

## 9. 图鉴 / 合成页

- 图鉴页由 `dlc-ui.js` 注入 `#dlcBinderUi`，原始 `.binder-controls` 被 `dlc-ui.css` 隐藏。
- 顶部：
  - 图鉴 / 合成 分段按钮 `.dlc-seg`
  - 右侧内容包切换 `.dlc-switch`
- 第二行：收录数量 / 收藏数量 + `全部 / 已收藏`
- 第三行：`.dlc-filters2` 排序 + 稀有度
- 卡片区：`.binder-list` 2 列网格；不要改 `.binder-card` 的容器查询尺寸。
- 合成页复用同一套控制栏；不要复制出第二套筛选 ID。

## 10. 内容包与统计文案

- 内容包分为：`全部内容`（仅图鉴）、`原版内容`、`DLC 电影包`。
- 图鉴、分享选择人物、商店：原版内容不显示持有卡数；DLC 电影包独立显示卡数。
- 成就页、选择成就：显示完成度 `已完成 / 总数 个`，不是卡牌张数。
- 商场内容包切换处不显示“原版内容 / DLC 电影包 · N 个货架”的统计文字。
- 统计数量必须来自当前存档和当前内容包，不能写死。

## 11. 响应式断点

| 断点 | 用途 |
| --- | --- |
| `max-width:760px` | 页面返回按钮 20px、分享页顶部 padding 增加 |
| `max-width:520px` | 分享选择页筛选栏单行、排序菜单变底部面板 |
| `max-width:380px` | 排序按钮/稀有度胶囊/成就控件缩小 |
| `max-width:360px` | 分享页顶部说明允许换行 |
| `max-width:340px` | 成就页签和右侧控件进一步压缩 |

规则：

- 新增断点前先检查现有断点能否覆盖；不要为单个机型加 410/411/413 之类碎片断点。
- 手机端筛选栏的验收是“单行 + 右边缘对齐”，不是“看起来差不多”。
- 320 宽是最低验收宽度；不能出现横向滚动。

## 12. 主题与可访问性

- 浅色/深色都必须检查：`html[data-theme="dark"]`。
- 不要只改浅色下的白色背景；深色下要用现有半透明层级。
- 所有图标按钮要有 `aria-label`；排序/分类按钮要有 `aria-expanded`。
- 键盘焦点保留 `:focus-visible` 金色描边。
- 文字不能只靠颜色表达状态；选中态同时使用背景/边框/勾选。

## 13. V1.51 专项记录：分享筛选右对齐

### 13.1 问题

- V1.50 已经让筛选行单行，但稀有度组仍停在左侧，右侧留出一大块空白。
- 用户提供的参照是「图鉴 / 合成」页：排序按钮靠左，稀有度组在右侧紧凑排列。
- 用户明确要求“直接把图鉴/合成那页复制过去修改”。

### 13.2 处理

- 不替换分享页 HTML 结构；分享页的卡片点击、6/6 多选、完成回写逻辑都绑定在原结构上，整段复制 DOM 会冲掉这些事件。
- 复用图鉴页的布局规则：
  - 排序按钮左；
  - `.dlc-rarities` 占剩余宽度；
  - `.tier-filter` 用 `margin-left:auto; justify-content:flex-end; width:max-content` 贴右；
  - 保持 4px 紧凑间距，不用 `space-between` 拉散。
- 仅改 `assets/css/dlc-ui.css`；`dlc-ui.js`、成就数据、存档、抽卡逻辑不变。

### 13.3 关键测量

| 视口 | 筛选行宽 | 排序按钮宽 | 稀有度组右边缘 | 结果 |
| --- | --- | --- | --- | --- |
| 390×844 人物 | 358 | 133.1 | 374 | 与卡片区/页签对齐 |
| 412×915 人物 | 380 | 133.1 | 396 | 与卡片区对齐 |
| 360×800 人物 | 328 | 104 | 344 | 单行、无溢出 |
| 320×700 人物 | 288 | 104 | 304 | 单行、顶部说明换行 |
| 390×844 成就 | 358 | — | 374 | 页签 170，右侧 181.2 |
| 412×915 成就 | 380 | — | 396 | 页签与右侧控件同排 |

### 13.4 验收断言

- 筛选行 `sameTop === true`
- `noWrap === true`
- `allInside === true`
- 稀有度组右边缘 = 卡片区右边缘 = 顶部页签右边缘
- 排序菜单 / 成就排序弹窗 / 分类菜单均在视口内
- 注入 6 张卡后仍为 `6/6`
- `JS_ERRORS = []`

### 13.5 版本与包

- 版本：V1.51
- 安卓：`versionCode 1510 / versionName 1.51`
- APK：`1000yi-v1.51.apk`，17,117,782 字节，SHA-256 `EFD7ACC14676D05E9898AE0A7292339B1EE7449F87BD39CA7862A61F28A8E7D7`
- ZIP：`1000yi-pc-web-v1.51.zip`，16,507,396 字节，SHA-256 `5A161EE02A06926B51D5673041C4137EC0D5E8D56112A73F790426AAEFFAE1A4`
- ZIP 内 17 个网页资源与 `V1.51_网页版` 逐字节一致。

## 14. UI 修改检查清单

### 改之前

- [ ] 读本手册
- [ ] 确认当前版本号，准备 +1
- [ ] 确认这次只改 UI，还是也涉及数据/存档
- [ ] 找到现有同类组件，优先复用类名和结构

### 改之后

- [ ] 390×844：人物、成就筛选行单行且右对齐
- [ ] 412×915：同上
- [ ] 360×800：同上，无横向滚动
- [ ] 320×700：同上，顶部说明可换行
- [ ] 桌面 713×446 或 1000×900：筛选行不挤、不溢出
- [ ] 暗色主题通过
- [ ] `original.html` 通过
- [ ] 排序/分类/内容包弹窗都在视口内
- [ ] 选卡 6/6、清空、取消、完成均正常
- [ ] `JS_ERRORS = []`
- [ ] 三份 HTML 同步、`?v=` 同步
- [ ] APK / ZIP 包内资源与网页版一致

### 绝对不要

- 不要在 `.sh-pickbinder .dlc-filters2` 上恢复 `flex-wrap:wrap`
- 不要给 `.dlc-rarities` 设 `width:100%`
- 不要在 `.tier-filter` 上用 `justify-content:space-between`
- 不要给 `.dlc-rarities` 设 `overflow:hidden`
- 不要把 `.ach-sort-control .dlc-sort` 改回带边框/白底的独立按钮
- 不要把页面返回按钮钉到视口最左侧
- 不要只改浅色主题就交付
- 不要在未询问用户前上传 GitHub

---

## 15. 相关文档

- 版本规则：`版本更新规则.md`
- 人物卡规则：`人物卡加入说明.md`
- 发布包：`发布版本\V1.51`
- V1.51 发布说明：`发布版本\V1.51\RELEASE_V1.51.md`
- 根目录 README：`README_V1.51.md`
