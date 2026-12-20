# AI 灵感画廊（AI Prompt Gallery）

在线浏览地址：**<https://juzi1234566.github.io/ai-prompt-gallery/>**

暗色电影级瀑布流 AI 视频、生图与创作方法灵感站，支持在线直连播放原片、慢放拉片与一键复制给 AI 改写提示词。

## 功能特点
- **真实宽高比瀑布流**：完整保留 `9:16` 竖屏、`16:9` 横屏、`4:3`、`3:4` 等原始比例，不再裁头切脚或堆叠挡脸标签。
- **视频直接可播**：桌面端悬停静音预览，点开影院弹窗直连播放高清 `.mp4` 原片，支持 **`0.5x / 1x / 1.5x` 慢放拉片**、键盘 `←`/`→` 切条、`Space` 播放/暂停、`Esc` 关闭。
- **联动 AI 改写**：每条提供 **「复制给 AI 改写」** 短口令按钮，并支持加入 **「灵感篮」** 多选打包复制。
- **预留「自建灵感」分组**：除同步开源 Muse 提示词库外，后续收集的视频、图片风格与创作方法笔记可持续追加并一键发布。

## 版权与数据来源
- Muse 提示词数据与封面来自开源仓库 [`museaigen/awesome-muse-prompts`](https://github.com/museaigen/awesome-muse-prompts)（MIT 协议）。
- 视频与高清原图均流式直连官方源地址播放，不重复占用本仓库体积。
- 请勿向公开仓库提交私人照片、未发布商业脚本、账号凭据或私人信息。

## 更新与发布
本仓库为静态站点输出目录，由本机 `muse-prompts` Skill 维护与同步：
- 增量同步上游并发布：`python3 ~/.gemini/config/plugins/ai-creator-kit/skills/muse-prompts/scripts/deploy_pages.py --sync`
- 仅重建本地改动并发布：`python3 ~/.gemini/config/plugins/ai-creator-kit/skills/muse-prompts/scripts/deploy_pages.py --rebuild`
