# FindEvents / 活动发现助手

FindEvents 是一个面向 AI agent 的活动发现 Skill，帮助你更轻松地找到自己可能会喜欢、也值得参加的活动。

它适合那些不想每天手动翻账号、平台、社群、场馆和活动网站的人。FindEvents 会基于用户画像和可进化的 Watchlist，整理活动来源、筛选候选活动，并生成更容易决策的活动推荐。

## 它能做什么

FindEvents 可以处理这类请求：

- 帮我找接下来两周在这个城市值得参加的活动。
- 生成一份 AI、开发者、艺术、读书会、市集、自我探索相关的每周活动小报。
- 判断这个活动适不适合我参加。
- 把这个来源加入我的 Watchlist。
- 以后不要再推荐这类活动。

FindEvents 不是普通活动搜索引擎。它的重点不是“搜到很多”，而是推荐真正适合用户、能行动的活动。

## 核心思路

FindEvents 会结合：

- 用户画像
- 公共预置来源库
- 垂直活动聚合器
- 活动平台和机构来源
- 用户提供的链接、截图、小程序卡片或帖子
- 基于反馈持续更新的来源权重和偏好

检索策略是：**先查聚合器，再查平台，再查具体来源**。  
推荐策略是：**先判断是否适合用户，再判断活动本身是否有价值**。

## 兼容性

核心 Skill 是平台中立的：

```text
skills/find-events/SKILL.md
skills/find-events/references/
```

任何能读取 Markdown 指令和引用文件的 agent，都可以适配这套内容。

`agents/openai.yaml` 是 OpenAI/Codex 使用的元数据。其他 agent 可以忽略它，也可以把它转换成自己的元数据格式。

建议的兼容方式：

- Codex / OpenAI agents：使用 `SKILL.md`、`references/` 和 `agents/openai.yaml`。
- Claude Code、Trae Code 以及其他 coding agents：以 `SKILL.md` 和 `references/` 为准；如果该 agent 需要专属格式，再添加本地适配文件。
- 通用 LLM agents：先加载 `SKILL.md`，再按任务需要读取 `references/` 中的相关文件。

## Skill 位置

```text
skills/find-events/
```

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

## 安装

克隆仓库：

```bash
git clone https://github.com/littlered163/find-events.git
```

然后把 `skills/find-events` 复制或软链接到你的 agent skills 目录。对于 Codex，放到 Codex skills 目录即可。

macOS / Linux:

```bash
cp -R skills/find-events ~/.codex/skills/find-events
```

Windows:

```text
C:\Users\<you>\.codex\skills\find-events
```

重启或刷新你的 agent，让它发现这个 Skill。

## 公共预置 Watchlist

公共默认来源库在：

```text
skills/find-events/references/seed-watchlist.yaml
```

这个文件会随 Skill 一起版本化，也可以通过 GitHub 持续更新。它包含可复用的公共来源，例如：

- WaytoAGI Events
- Luma
- 活动行
- 豆瓣同城
- iMuseum / 每日环球展览
- 秀动
- 大麦
- 粗门玩
- 小萝卜
- 艺术与美术馆来源
- AI 模型公司活动源
- 书店、心理、文化和城市生活来源

## 个人数据

用户个人数据不应该提交到这个公共仓库。

每个用户的画像、私人 Watchlist 和反馈，应该放在公共 Skill 之外的本地数据文件里，例如：

```text
data/
  profiles/
  watchlists/
  feedback/
```

Skill 是可复用逻辑，个人数据是私有记忆。

## 贡献新来源

如果要添加公共来源，编辑：

```text
skills/find-events/references/seed-watchlist.yaml
```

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

好的公共来源应该对很多用户都有帮助，而不只是某个人的私人偏好。

---

## English

FindEvents is an event discovery Skill for AI agents. It helps people more easily find activities they may like and may actually want to attend.

It is designed for people who do not want to manually check every account, platform, group, venue, or event site they care about. FindEvents uses user profiles and evolving watchlists to gather sources, filter candidate events, and produce decision-friendly recommendations.

## What It Does

FindEvents can help with requests such as:

- Find events worth attending in my city over the next two weeks.
- Build a weekly digest for AI, developer, art, book, market, and self-exploration activities.
- Judge whether this event is worth attending for me.
- Add this source to my watchlist.
- Stop recommending this kind of event.

FindEvents is not a generic event search engine. It focuses on recommending events that are actionable and personally relevant.

## Compatibility

The core Skill is platform-neutral:

```text
skills/find-events/SKILL.md
skills/find-events/references/
```

Any agent that can read Markdown instructions and bundled reference files can adapt these files.

The `agents/openai.yaml` file is OpenAI/Codex-specific metadata. Other agents can ignore it or translate it into their own metadata format.

## Installation

Clone this repository:

```bash
git clone https://github.com/littlered163/find-events.git
```

Then copy or symlink `skills/find-events` into your agent's skills directory.

For Codex:

```bash
cp -R skills/find-events ~/.codex/skills/find-events
```

On Windows:

```text
C:\Users\<you>\.codex\skills\find-events
```

Restart or reload your agent so the Skill can be discovered.

## Public Watchlist

The shared default source list is:

```text
skills/find-events/references/seed-watchlist.yaml
```

This file is versioned with the Skill and can evolve through GitHub updates.

## Personal Data

Personal user data should not be committed to this repository. Keep each user's profile, private watchlist, and feedback in local data files outside the public Skill.
