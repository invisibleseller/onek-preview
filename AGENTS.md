# OneK Nature Reserve — 网站设计方案仓库

> 本文件供 AI 编程助手（Codex / Claude 等）阅读。修改本仓库前请先读完。
> This file is for AI coding agents (Codex / Claude etc.). Read before making changes.

## 这个仓库是什么

OneK 私人自然保护区（哥斯达黎加南部，oneknaturereserve.org）新网站的**设计方案原型**。
通过 GitHub Pages 发布，在线地址：https://invisibleseller.github.io/onek-preview/

## 文件结构

| 文件 | 说明 |
|---|---|
| `index.html` | 方案总览页：顶部标签切换八个方案（iframe 加载），CONCEPTS 数组定义标签列表 |
| `classic.html` | 方案一 · 经典雅致：深色雨林风正式首页，中英双语切换（右上角） |
| `cinematic.html` | 方案二 · 沉浸影院：全屏滚动纪录片式，每屏一只动物特写 |
| `archive.html` | 方案三 · 野外档案馆：亮色大字排版，物种索引悬停浮图 |
| `nightpatrol.html` | 方案四 · 夜巡：鼠标/手指是头灯，黑暗中找动物的互动游戏 |
| `explore.html` | 方案五 · 探索雨林：SVG 插画场景 + 热点，点击揭晓动物卡片 |
| `biopulse.html` | 方案六 · 生命信号：实时生态雷达与动态物种信号面板 |
| `canopy.html` | 方案七 · 垂直雨林：从树冠到林下层的沉浸式纵向探索 |
| `soundhunt.html` | 方案八 · 声音寻踪：在丛林河流地图中通过空间声音寻找隐藏动物 |

## 修改规则（重要）

1. **每个 .html 都是完全自包含的单文件**：CSS、JS 内联，图片全部以 base64 data URL 内嵌。不要把样式或脚本拆成独立文件，不要引用外部图片 URL。
2. **不要动 base64 图片数据**（`data:image/jpeg;base64,...` 的超长字符串），除非任务就是换图。改文字、样式、逻辑时绕开它们。
3. **双语结构**：页面用 `class="zh-only"` / `class="en-only"` 区分中英文内容，`<html data-lang="zh">` 控制显示。改文案时中英文都要改。
4. 新增方案页时，把文件名加进 `index.html` 里的 `CONCEPTS` 数组，标签才会出现。
5. 推送到 `main` 分支后 GitHub Pages 会在 1-2 分钟内自动发布，无需其他部署操作。
6. 改动请保持小而聚焦：一次任务一个目的，方便回滚。

## 项目背景（写文案时用）

- 保护区 2018 年建立，位于哥斯达黎加南部原始雨林
- 已记录 180+ 种鸟类、40+ 种哺乳动物（美洲狮、虎猫等）、大量两爬和昆虫
- 有红外相机监测网络和昆虫采集科研平台（Malaise trap 等）
- 两条业务线：中文受众 → 定制生态旅游；英文受众 → 科研合作
- 联系方式：微信 jiangnan010801 · WhatsApp +506 8762-8888 · OneK.CR2018@gmail.com

## 常见任务示例

- 改联系方式/文案：在对应方案文件里搜索旧文字，中英文版本都替换
- 调整配色：各文件顶部 `:root` 里的 CSS 变量
- 方案五加一个动物热点：在 SVG 里加 `<g class="hs" data-k="xxx">`，在 JS 的 `DATA` 对象里加对应条目，计数器上限同步 +1
- 方案四加一只动物：加 `.spot` 元素（含图片和 `.lbl` 标签），计数 `x/6` 相应更新
