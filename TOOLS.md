# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

## 小红书搜索与案例对比 (xiaohongshu-search-compare)

- **技能位置**：`<workspace>/skills/xiaohongshu-search-compare/SKILL.md`
- **流程**：Chrome 打开小红书 → 提炼搜索词并建桌面目录 → 列表页按收藏/赞选 5–10 条 → 逐条点开提取标题/链接/正文/图 → 保存到桌面目录 → 写对比表与结论 → message 同步用户。
- **桌面目录**：`~/Desktop/小红书案例_YYYYMMDD_关键词/`；对比分析写在同一目录下 `对比分析.md`。
- **图片**：**已确认**：OpenClaw 内置 browser 无法从弹层获取图片 URL 并用 curl 下载（snapshot 不暴露 img src，且小红书图片多为鉴权链接）。默认用**弹层截图**保存到该帖目录；若都不可用，可在小红书 App 内打开该帖，长按图片保存到本地后放入对应帖子目录。

---

## Apple Reminders (apple-reminders)

- **使用前**：先读内置 skill 的 `SKILL.md`（openclaw 的 apple-reminders），按说明用 `remindctl` 命令。
- **安装**：`brew install steipete/tap/remindctl`，首次运行按提示授权「提醒事项」权限；可用 `remindctl status` 检查。
- **常用**：`remindctl today` 看今日，`remindctl add "标题" --due tomorrow` 添加提醒；列表名、偏好等可记在下面。

---

Add whatever helps you do your job. This is your cheat sheet.
