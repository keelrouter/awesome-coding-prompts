# Awesome Coding Prompts

每日从 [X](https://x.com) 公开帖子收集的热门编程（coding）提示词合集，由 [KeelRouter](https://keelrouter.com) 维护。

A daily collection of trending coding prompts gathered from public posts on X, maintained by KeelRouter.

> **来源声明 / Attribution.** 提示词版权与著作权归原作者所有。KeelRouter 只做整理、分类与模型标注，不主张对这些提示词正文的所有权。请通过原帖链接访问并尊重作者。Prompts remain the property of their original authors.

## 今日热门模型 / Today's trending models

统计仅来自 2026-11-27 实际收录条目中的模型标签（同一条目提及多个模型会分别计数），不虚构数字。

| 模型 tag | 出现次数 |
| --- | ---: |
| [`claude`](#tag-claude) | 3 |

## 按模型浏览 / Browse by tag

### <a id="tag-claude"></a>`claude`

- [CLAUDE.md 片段：每个回复结尾加 80/20 Summary](https://x.com/girish_builds/status/2126217723927544082) — @girish_builds · 1 likes · 0 reposts · 0 bookmarks
- [Claude Code Auto Mode 配置完整提示词](https://x.com/HoodieFade_/status/2126064007530557797) — @HoodieFade_ · 0 likes · 0 reposts · 0 bookmarks
- [把 Obsidian 仓库当作 Claude 记忆的设置提示词](https://x.com/CyberSpartanX/status/2125961180107723034) — @CyberSpartanX · 0 likes · 0 reposts · 0 bookmarks

## 最新收集 / Latest collection

- **[2026-11-27](archive/2026-11-27.md)** — 3 条

### 2026-11-27 精选

完整正文、热度数字与原帖链接见 [archive/2026-11-27.md](archive/2026-11-27.md)。下方长提示词只展示节选。

### CLAUDE.md 片段：每个回复结尾加 80/20 Summary

- **模型 tags：** `claude`
- **来源：** [https://x.com/girish_builds/status/2126217723927544082](https://x.com/girish_builds/status/2126217723927544082)
- **作者：** [@girish_builds](https://x.com/girish_builds)
- 所属讨论串：https://x.com/girish_builds/status/2126217241385422927
- **热度：** 1 likes · 0 reposts · 0 bookmarks
- **发布时间：** 2026-11-27 15:33 CST (UTC+8)
- **收集时间：** 2026-11-27 17:30 CST (UTC+8)

**提示词正文：**

> “End every response with a divider and an 80/20 Summary.
>
> In 1-3 concise bullets, state what matters most, what changed and what needs action.
>
> Bold essentials, no fluff.”

### Claude Code Auto Mode 配置完整提示词

- **模型 tags：** `claude`
- **来源：** [https://x.com/HoodieFade_/status/2126064007530557797](https://x.com/HoodieFade_/status/2126064007530557797)
- **作者：** [@HoodieFade_](https://x.com/HoodieFade_)
- **热度：** 0 likes · 0 reposts · 0 bookmarks
- **发布时间：** 2026-11-27 05:22 CST (UTC+8)
- **收集时间：** 2026-11-27 17:30 CST (UTC+8)

**提示词正文：**

> The full prompt from the video. Fill in the braces and paste it into Claude Code:
>
> AUTO MODE SETUP - CLAUDE CODE
> Git org: {GIT ORG}
> Trusted domains: {TRUSTED DOMAINS}
> Never touch: {NEVER TOUCH}
>
> 01 SEE THE DEFAULTS
> Run claude auto-mode defaults. List the block rules and the allow exceptions.
>
> 02 CLEAN THE ALLOW LIST
> Find blanket rules in my settings: Bash(*), python, node, npm run.
> Replace each one with a narrow rule, like Bash(prettier *).
>
> 03 DRAW THE BOUNDARY
> Read CLAUDE.md, README and git remotes. Draft autoMode.environment for ~/.claude/settings.json: "$defaults", {GIT ORG}, {TRUSTED DOMAINS}.
>
> 04 ASK ME HERE
> permissions.ask: Bash(git push *), Bash(gh pr create *).
> permissions.deny: Read(./.env), Bash(git push --force *).
>
> 05 NEVER, IN PLAIN WORDS
> Add a Never list to CLAUDE.md: force push, prod deploys, {NEVER TOUCH}.
> The classifier reads CLAUDE.md too.
>
> 06 CHECK, THEN WAIT
> Run clau
>
> …（全文见 [archive/2026-11-27.md](archive/2026-11-27.md)）

### 把 Obsidian 仓库当作 Claude 记忆的设置提示词

- **模型 tags：** `claude`
- **来源：** [https://x.com/CyberSpartanX/status/2125961180107723034](https://x.com/CyberSpartanX/status/2125961180107723034)
- **作者：** [@CyberSpartanX](https://x.com/CyberSpartanX)
- **热度：** 0 likes · 0 reposts · 0 bookmarks
- **发布时间：** 2026-11-26 22:33 CST (UTC+8)
- **收集时间：** 2026-11-27 17:30 CST (UTC+8)

**提示词正文：**

> the prompt:
>
> Make an Obsidian vault at [path] your memory. Folders: Global, Shared, Projects, _system. Write Global/about-me.md + rules-for-claude.md, import both in ~/.claude/CLAUDE.md with @. Link each project's memory folder to its vault folder (move notes first, never delete)

## 收录标准 / Criteria

- 过去 24 小时内发布的公开 X 帖（含中英文）。
- 必须能提取出可直接使用的提示词正文；仅有「去看我的 prompt pack」、外链礼包或「prompt below」而无正文的帖不收录。
- 优先高互动（likes / reposts / bookmarks）；完整且可复用的正文即使互动一般也可收录，并如实写出热度数字。
- 按帖子 ID 去重。跳过垃圾、骚扰、CSAM/涉儿性内容与无法使用的 NSFW；明确的越狱（jailbreak）提示词不收录。
- 提及的模型名使用稳定的小写 slug 作为 tag；未提及模型则不编造标签。
- 不联系原作者，不点赞、评论或转发。

## License

本仓库的目录、整理方式与脚手架文件采用 [MIT License](LICENSE)。被引用的提示词正文仍归原作者所有。
