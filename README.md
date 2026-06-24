# FindEvents / 活动发现助手

FindEvents is an agent skill for discovering worthwhile events from an evolving watchlist.

FindEvents 是一个面向 AI agent 的活动发现 skill，用来基于可进化的 Watchlist，发现、筛选并推荐值得参加的活动。

## What It Does / 它能做什么

FindEvents is designed for people who do not want to manually check every account, platform, group, venue, or event site they care about. It helps build event digests by combining:

FindEvents 适合那些不想每天手动翻账号、平台、社群、场馆和活动网站的人。它会结合以下信息生成活动推荐：

- User profiles / 用户画像
- Public seed watchlists / 公共预置来源库
- Vertical event aggregators / 垂直活动聚合器
- Platform and institution sources / 活动平台和机构来源
- User-provided links, screenshots, mini-program cards, or posts / 用户提供的链接、截图、小程序卡片或帖子
- Feedback-based source and preference updates / 基于反馈更新的来源权重和偏好

It can help with requests like:

它可以处理这类请求：

- Find events worth attending in my city over the next two weeks.
- 帮我找接下来两周在这个城市值得参加的活动。
- Build a weekly event digest for AI, builder, art, book, market, and self-exploration activities.
- 生成一份 AI、Builder、艺术、读书会、市集、自我探索相关的每周活动小报。
- Judge whether this event is worth attending for me.
- 判断这个活动适不适合我参加。
- Add this source to my watchlist.
- 把这个来源加入我的 Watchlist。
- Stop recommending this kind of event.
- 以后不要再推荐这类活动。

FindEvents is not meant to be a generic event search engine. It should recommend events that are actionable and personally relevant.

FindEvents 不是普通活动搜索引擎。它的重点不是“搜到很多”，而是推荐真正适合用户、能行动的活动。

## Compatibility / 兼容性

The core skill is platform-neutral:

核心 skill 是平台中立的：

```text
skills/find-events/SKILL.md
skills/find-events/references/
```

Any agent that can read Markdown instructions and bundled reference files can adapt these files.

任何能读取 Markdown 指令和引用文件的 agent，都可以适配这套内容。

The `agents/openai.yaml` file is OpenAI/Codex-specific metadata. It is safe for other agents to ignore it, or to translate it into their own metadata format.

`agents/openai.yaml` 是 OpenAI/Codex 使用的元数据。其他 agent 可以忽略它，也可以把它转换成自己的元数据格式。

Suggested compatibility model:

建议的兼容方式：

- Codex / OpenAI agents: use `SKILL.md`, `references/`, and `agents/openai.yaml`.
- Codex / OpenAI agents：使用 `SKILL.md`、`references/` 和 `agents/openai.yaml`。
- Claude Code, Trae Code, and other coding agents: use `SKILL.md` and `references/` as the source of truth; add a local adapter only if that agent requires one.
- Claude Code、Trae Code 以及其他 coding agents：以 `SKILL.md` 和 `references/` 为准；如果该 agent 需要专属格式，再添加本地适配文件。
- Generic LLM agents: load `SKILL.md` first, then read only the relevant files in `references/`.
- 通用 LLM agents：先加载 `SKILL.md`，再按任务需要读取 `references/` 中的相关文件。

## Skill Location / Skill 位置

The skill lives at:

Skill 位于：

```text
skills/find-events/
```

Main files:

主要文件：

```text
skills/find-events/SKILL.md
skills/find-events/agents/openai.yaml
skills/find-events/references/seed-watchlist.yaml
skills/find-events/references/watchlist-strategy.md
skills/find-events/references/user-profile.md
skills/find-events/references/recommendation-format.md
skills/find-events/references/feedback-learning.md
```

## Installation / 安装

Clone this repository:

克隆仓库：

```bash
git clone https://github.com/<your-name>/find-events.git
```

Then copy or symlink `skills/find-events` into your agent's skills directory. For Codex, use the Codex skills directory.

然后把 `skills/find-events` 复制或软链接到你的 agent skills 目录。对于 Codex，放到 Codex skills 目录即可。

macOS / Linux:

```bash
cp -R skills/find-events ~/.codex/skills/find-events
```

Windows:

```text
C:\Users\<you>\.codex\skills\find-events
```

Restart or reload your agent so the skill can be discovered.

重启或刷新你的 agent，让它发现这个 skill。

## Public Watchlist / 公共预置 Watchlist

The shared default source list is:

公共默认来源库在：

```text
skills/find-events/references/seed-watchlist.yaml
```

This file is versioned with the skill and can evolve through GitHub updates. It contains reusable public sources such as:

这个文件会随 skill 一起版本化，也可以通过 GitHub 持续更新。它包含可复用的公共来源，例如：

- WaytoAGI Events
- Luma
- 活动行
- 豆瓣同城
- iMuseum / 每日环球展览
- 秀动
- 大麦
- 粗门玩
- 小萝卜
- Art and museum sources / 艺术与美术馆来源
- AI model company event sources / AI 模型公司活动源
- Bookstore, psychology, culture, and city-life sources / 书店、心理、文化和城市生活来源

## Personal Data / 个人数据

Personal user data should not be committed to this repository.

用户个人数据不应该提交到这个公共仓库。

Keep each user's profile, private watchlist, and feedback in local data files outside the public skill, such as:

每个用户的画像、私人 Watchlist 和反馈，应该放在公共 skill 之外的本地数据文件里，例如：

```text
data/
  profiles/
  watchlists/
  feedback/
```

The skill is reusable logic. Personal data is private memory.

Skill 是可复用逻辑，个人数据是私有记忆。

## Contributing Sources / 贡献新来源

To add a public source, edit:

如果要添加公共来源，编辑：

```text
skills/find-events/references/seed-watchlist.yaml
```

Each source should include:

每个来源建议包含：

```yaml
- id: example-source
  name: Example Source
  categories: [frontier_tech, art, city_life]
  coverage: [national, online]
  access_method: web
  priority: medium
  status: candidate
  notes: Why this source is useful and what to watch out for.
```

Good seed sources should be useful to many users, not just one person's private preference.

好的公共来源应该对很多用户都有帮助，而不只是某个人的私人偏好。
