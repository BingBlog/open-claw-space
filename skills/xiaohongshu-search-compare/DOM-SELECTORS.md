# 小红书 PC 端 DOM 选择器参考

用于从列表页和弹层稳定提取内容。HTML 结构见同目录下 `feeds-container.html`、`note-detail-mask.html`。

---

## 一、列表页（feeds-container）

容器：`.feeds-container`。每条帖子为 `section.note-item`，可用 `data-index` 区分顺序。

### 每条卡片 `.note-item` 内

| 内容     | 选择器 | 说明 |
|----------|--------|------|
| 笔记 ID  | `a.cover.mask` 的 `href` | 形如 `/search_result/{noteId}?xsec_token=...`，用正则取 noteId |
| 封面图   | `a.cover.mask img` 的 `src` | 封面大图 URL |
| 标题     | `.footer a.title span` | 笔记标题文本 |
| 作者名   | `.card-bottom-wrapper .author .name` | 作者昵称 |
| 发布时间 | `.card-bottom-wrapper .name-time-wrapper .time` | 如 2025-02-27 |
| 赞数     | `.card-bottom-wrapper .like-wrapper .count` | 数字文本 |

**重要**：以上全部可在**列表页直接取到，无需打开弹层**。弹层易关闭或跳转「笔记暂时无法访问」时，至少保留列表页抓取结果。

### 点击行为

- 点击 `a.cover.mask` 或 `a.title` 会打开弹层（或触发跳转）。若希望只开弹层不跳转，优先点击**封面区域** `a.cover.mask`（部分版本点标题会走详情页导致不可访问）。

---

## 二、弹层（note-detail-mask）

根节点：`div.note-detail-mask`，带属性 `note-id="660e2c58000000001a013b6c"`。

### 标题与正文

| 内容 | 选择器 | 说明 |
|------|--------|------|
| 笔记 ID | `.note-detail-mask` 的 `note-id` 属性 | 与列表 href 中的 id 一致 |
| 标题   | `#detail-title` 或 `.note-content .title` | 标题文本 |
| 正文   | `#detail-desc .note-text` 或 `.desc .note-text` | 正文全文（含标签可一并取） |

### 图片

| 内容 | 选择器 | 说明 |
|------|--------|------|
| 帖子内图片 | `.media-container .note-slider .swiper-slide img` 或 `.media-container .img-container img` | 每张图的 `src`，去重后为帖子内原图 URL 列表 |
| 也可从 slide 的 style | `.swiper-slide` 的 `style` 中 `background: url("...")` | 部分图在 background 中 |

**图片必须落盘**：  
- **已确认**：OpenClaw 内置 browser 无法从弹层可靠获取图片 URL 并用 curl 下载（snapshot 不暴露 img src，小红书图片多为鉴权链接）。  
- **默认**：用浏览器对弹层内笔记/轮播区域做**截图**，保存到该帖目录（如 `弹层截图.png` 或 `弹层截图_1.png`, …），在 content 中列出文件名并注明「图片为弹层截图」。  
- **可选**：若能从页面取到图片 URL，可用 **exec** 执行 `curl -L -o "img_1.jpg" "<图片URL>"` 等；失败则必须用截图。禁止只写「N张图片」而不保存任何文件。

### 评论

| 内容 | 选择器 | 说明 |
|------|--------|------|
| 评论总数 | `.comments-container .total` | 如「共 13 条评论」 |
| 单条评论 | `.comments-container .comment-item` | 每条：作者 `.author .name`，内容 `.content .note-text`，时间 `.info .date` |

### 关闭弹层

- 关闭按钮：`.close-circle`、`.close-mask-dark` 或 `.close-box`（点击任一处可关闭弹层）。
- **勿点击**弹层外的遮罩（`.note-detail-mask` 的空白背景），否则可能关闭弹层。

---

## 三、使用顺序建议

1. **先列表页**：在 `.feeds-container` 内对选中的 `.note-item` 用上表选择器提取 noteId、标题、作者、时间、赞数、封面图，并写入每条帖子的 content 文件。
2. **再弹层（可选）**：需要正文/多图/评论时，再点击该条卡片的封面打开弹层，**立即**对当前页面做一次 snapshot，用上表选择器从 `.note-detail-mask` 中取标题、正文、图片、评论，补全到该帖文件；取完后点击 `.close-circle` 或 `.close-box` 关闭。
3. **弹层失败**：若 snapshot 中为「笔记暂时无法访问」或没有 `.note-detail-mask`，则仅保留列表页已提取内容，并在该帖 content 中注明「正文/评论/多图由弹层获取失败」。
