# MEGAWHEELS 主题（megawheels-v2）

Shopify OS 2.0 主题，基于官方 **Horizon**，店铺 `megawheels-com.myshopify.com`，仓库 [Cherylee/megawheels-v2](https://github.com/Cherylee/megawheels-v2)。

新站与旧仓库 `Cherylee/megawheels`（Impact 主题）完全隔离。旧站继续线上运行，新主题在本仓库开发，验证通过后另行发布。

日常改 section、snippet、模板和样式都在这个仓库里完成，再用 Shopify CLI 同步到主题预览。

## 分支

| 分支 | 用途 |
|------|------|
| `main` | 主分支。线上用的代码放这里，只接收已经在开发分支验证过的改动。 |
| `sit` | 开发分支。新功能和页面改动先提交到这里，本地预览确认后再合进 `main`。 |

当前开发从 `sit` 拉新改动。不要直接在 `main` 上改未验证的功能。合进 `main` 之后再推远程、再 `theme push` 到线上主题。

> 注意：AI 只改文件，不做 git commit / merge / push，提交由开发者自己完成。

## 本地开发

```bash
shopify theme dev --store megawheels-com.myshopify.com --port 9293
```

预览地址：`http://127.0.0.1:9293`。模板后缀用 `?view=`，例如产品页 ` /products/a6l-max?view=a6l-max`。

只推改过的文件：

```bash
shopify theme push --only sections/example.liquid assets/example.css templates/product.a6l-max.json
```

## 目录

| 路径 | 内容 |
|------|------|
| `layout/` | 整页骨架，`theme.liquid` |
| `sections/` | 可在后台排序的区块 |
| `snippets/` | 被 section 引用的片段 |
| `templates/` | 页面 / 产品 JSON 模板，文件名后缀就是 `?view=` |
| `assets/` | CSS、JS、图片 |
| `config/` | 主题设置 |
| `.cursor/rules/` | 给编辑器的详细规范，下面是摘要 |

模板 JSON 以 Shopify 的注释开头，后面才是 JSON。某个 section 写了 `"disabled": true` 就不要搬到新模板里，除非明确要求启用。

## 基础骨架裁剪（2026-12-08）

基于 Shopify 官方 Horizon 4.1.3 原始主题（取自 ferxsport 首次提交 `5bc591e`），已移除不用的组件：

**移除的功能模块**
- 搜索：4 个 sections（search-header / search-results / predictive-search / predictive-search-empty）、`_search-input` block、4 个 predictive-search snippets、search / search-modal snippets、search.json 模板、predictive-search.js / search-page-input.js
- 购物车抽屉：`cart-drawer-section.liquid`、`cart-drawer.liquid` snippet、cart-drawer.js
- 入口已在 `layout/theme.liquid` 和 `sections/header.liquid` 用 `{% comment %}` 关闭，不是物理删除全部代码，方便以后恢复

**保留的关键模块**
- 购物车**页面**（`main-cart.liquid` + `cart.json`）——下单必需，与抽屉是两回事
- 快速加购（quick-add-modal、quick-add）——产品卡片依赖
- 客服抽屉（chat-drawer）、主题编辑器（theme-drawer）
- `icon-search.svg` 被 localization-form 复用，保留

**最终规模**：37 sections / 94 blocks / 131 snippets / 12 templates / 121 assets。完整性检查通过：无 render 断链、无 JSON type 缺失。

## 品牌参数（待设计稿确定）

以下 token 在 `assets/base.css` 的 `:root` 定义，**设计稿确认前只留占位，不要在模块里写死颜色**。

| Token | 说明 |
|-------|------|
| `--megawheels-theme-color` | 品牌主色，待设计稿 |
| `--megawheels-text-primary` | 主文案色，待设计稿 |
| `--megawheels-text-muted` | 辅助文案色，待设计稿 |

旧主题（Impact）高频色仅作历史参考：`#2a555a`（深青）、`#f0c417`（黄）、`#1a1a1a`（黑）。**不要直接沿用**，以新设计稿为准。

## 改页面

- 能用现有 section 就复用。缺一个开关时再加设置，并只在当前模板里打开。
- 只改某一个页面的样式时，加可选设置，别改到共用这个 section 的其他页面。
- JSON 里写了空字符串会盖掉 schema 默认值；没写的字段才走默认值。
- 多文件改动要标明文件名，并附上对应的 `theme push --only` 命令。

## 从旧站照搬页面

旧站页面内容存在 Shopify 后台，切主题不丢，不用手动搬文案和正文里的 CDN 图片。

- **默认 `page.json` 页面**：our-story、shipping、affiliate-program、payments、return-and-refund、contact-us、user-manual、store-locator、cppa-opt-out、about-ra。新主题只要渲染 `{{ page.content }}` 即可。
- **自定义模板页面**：warranty、faq、certification。旧站有 `page.warranty.json` / `page.faq.json` / `page.certification.json`，新主题没有对应模板时会回退到默认 `page.json`，内容在但版式变。这 3 个要按新规则重建。
- **主题目录里的图片**（`assets/` 下）不会随切换继承，需要复制文件。
- `config/settings_data.json` **不能直接覆盖**：Impact 与 Horizon 的 section type / setting id 不兼容。

## Liquid

- 2 空格缩进，输出完整可运行代码。
- 兼容 Section / Block / Schema / 元字段，保留 `{{ content_for_header }}`。
- Schema 字段写全，不用废弃语法。
- 变体、AJAX 购物车、集合分页按主题现有写法接。
- 最小改动原则：只做本次需求必须的修改，不主动重构、清理、优化无关代码。

## 响应式

基准在 `assets/base.css`。`--rem` 在 PC 按 1440 算，`max-width: 768px` 时自动改成按 750 算。新模块不要再写死 `px`，也不要在模块里重设 `--rem`。

只写两套尺寸：

| 范围 | 写法 |
|------|------|
| PC | 不写断点 |
| 手机 | 只写 `max-width: 768px` 这一套，数字用手机自己的，不要抄 PC |

新模块默认：

- PC：内容宽 1100，上下 padding 80。
- 手机：内容宽 100%，左右 padding 40，上下 padding 88。
- 手机容器用 `padding` 留边，`box-sizing: border-box`。不要 `width: 100%` 再加左右 margin。
- 手机断点不要拆成 749 和 750–768，也不要用 `orientation: portrait` 当主断点。
- 手机上的 `input` / `textarea` / `select` 字号写成 `max(16px, calc(N * var(--rem)))`，避免 iOS 一点输入框就放大整页。
- Hover 放在 `@media (hover: hover)` 里。

区块标题用 class `megawheels-section-title` 和 `var(--megawheels-section-title-size)`（PC 32 / 手机 38，字重 700，颜色待设计稿，下边距 48）。全屏视频、评价插件这类没有区块标题的模块不用套。

正文成对使用：主文案 14 / 行高 18 / 字重 600 / 颜色待设计稿，辅助文案 12 / 行高 16 / 字重 400 / 颜色待设计稿。手机正文默认 20 / 行高 32。不要再用 `#333`、`#666`、`#b3b3b3`。

按钮用 class `button`，或用 `--megawheels-button-height`、`--buttons-radius`、`--megawheels-button-font-size`、`--megawheels-button-font-weight`、`--megawheels-theme-color`。不要再写死高度、圆角、字号、字重。

上下边距要能在后台调成 0。`range` 的 `min` 写 `0`，Liquid 输出时加 `allow_false: true`，否则 `0` 会被当成空值退回 80 / 88。

旧代码先不动，除非明确要求改成这套。

## 图片和速度

新写或大改的 section、snippet、JS、CSS 要过 PageSpeed：FCP、SI、LCP、TBT、CLS。

- `image_url` 必须带 `width`。卡片、封面、poster 不要直接用 900 / 1600 / 2200 原图。
- `<img>` 写和实际展示宽度匹配的 `srcset` 和 `sizes`。`width` / `height` 用请求宽度，不用原图像素。
- 全宽才写 `100vw`。两列约 `47vw`，四列约 `360px`，小卡片按展示像素写。
- 首屏最大的图：`loading="eager"`、`fetchpriority="high"`。其余 `loading="lazy"`。
- 首屏内容写在 HTML 里。不要等 JS 插完再显示，也不要把 `body` 藏到字体或脚本就绪之后。
- 图片和视频容器要有宽高或 `aspect-ratio`。
- 不要推迟 GTM、GA、Clarity。Klaviyo 保持原来的加载时机。

## 动画

淡入、上滑、hover 变色和缩放用 CSS。`prefers-reduced-motion: reduce` 时关掉动画。

首页不加载 GSAP。复杂路径、ScrollTrigger、字符拆分、Boost Mode 才用 GSAP，并且只通过 `snippets/megawheels-gsap-loader.liquid` 加载。不要为了淡入给元素加 `.ga-*`。不要给首屏大图先 `opacity: 0` 再做动画。
