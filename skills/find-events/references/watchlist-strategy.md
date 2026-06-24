# Watchlist Strategy

FindEvents should use a national, self-evolving watchlist. Do not hard-code one city. Filter by user city, future travel, and online availability.

## Retrieval Order

1. User-provided leads: links, screenshots, posters, articles, mini-program cards.
2. Vertical aggregators.
3. Broad event platforms.
4. Company, venue, institution, community, bookstore, gallery, and organizer pages.
5. Search engine and social-index leads.

## Aggregators First

Technology:

- WaytoAGI Events
- Luma
- Devpost
- 活动行 technology categories
- GitHub / Hugging Face / Kaggle challenge pages
- Model company developer/event pages

Art and culture:

- iMuseum / 每日环球展览
- 豆瓣同城
- The Beijinger Events
- Ticketing platforms for exhibitions and performances
- ArtRabbit / Ocula / Artsy / Artforum Guide when relevant

Music and performance:

- 秀动
- 大麦
- 猫眼
- 票星球
- 摩天轮
- Douban events

Light city life:

- 粗门玩
- 小萝卜
- 豆瓣同城
- 小红书 city activity accounts
- The Beijinger
- 活动行 life/workshop categories

Book clubs and talks:

- 豆瓣同城
- 活动行
- 单向空间
- PAGEONE
- 中信书店
- 三联韬奋
- SKP RENDEZ-VOUS
- Publisher accounts such as 理想国, 单读, 后浪, 新经典, 译林

Self-exploration:

- 活动行
- 豆瓣同城
- 简单心理
- KnowYourself
- 壹心理
- Expression, writing, relationship, body awareness, and women's growth workshops

## Platform Sources

- Luma
- 活动行
- 豆瓣同城
- 秀动
- 大麦
- 猫眼
- 票星球
- Meetup
- Eventbrite
- 小红书 search/index leads
- WeChat public article/search-index leads

## Frontier Technology Seed Sources

Model and AI companies:

- 字节: 豆包, Coze, 火山引擎, 即梦, 剪映, MarsCode, Trae
- 阿里: 通义千问, 通义灵码, 魔搭 ModelScope, 阿里云开发者社区
- 百度: 文心, 千帆, AI Studio, 飞桨
- 腾讯: 混元, 腾讯云 AI, CodeBuddy
- 智谱 GLM
- 月之暗面 Kimi
- MiniMax
- 面壁智能
- 百川智能
- 阶跃星辰
- 零一万物
- DeepSeek
- 商汤 SenseNova
- 讯飞星火
- OpenAI, Anthropic, Google AI, Microsoft/GitHub, Hugging Face

Communities and event sources:

- WaytoAGI
- OPC / BotLearn / Agent Skills
- Cursor Community
- Claude Code / Codex / Windsurf / Replit / Vercel v0 / Lovable / Bolt communities
- 极客公园
- 机器之心
- 量子位
- 36氪
- Founder Park
- 智源 / BAAI
- 清华 x-lab
- 中关村创业大街 / Innoway
- 亦庄机器人 and embodied AI sources
- GDG, 开源社, BLUG

## Art And Culture Seed Sources

- UCCA
- 中国国家博物馆
- 中国美术馆
- 今日美术馆
- 木木美术馆
- X 美术馆
- 红砖美术馆
- 嘉德艺术中心
- 798 / 751 / 北京画廊周
- 首都博物馆
- 北京艺术博物馆
- Major bookstores and culture spaces

## Mini-Programs And Social Sources

Some sources cannot be fetched reliably as public web pages. Keep them in the watchlist with an access method:

```json
{
  "name": "粗门玩",
  "categories": ["城市生活", "市集", "小众活动"],
  "access_method": "mini_program_or_user_share",
  "priority": "high"
}
```

For WeChat, Xiaohongshu, and mini-programs:

- Prefer user-shared links, cards, posters, or screenshots.
- Use public search index pages when available.
- Treat social content as leads until confirmed by an official page, registration page, or multiple credible signals.

## Source Lifecycle

Use these statuses:

- `candidate`: discovered but not proven.
- `active`: useful source with recent relevant events.
- `trusted`: repeatedly produces high-quality matches.
- `cooldown`: noisy, stale, or weak recently.
- `blocked`: user rejects source or it is persistently low quality.
- `archived`: inactive or obsolete.

Source score should rise with good user feedback, complete event data, update consistency, and profile match. It should fall with spam, expired events, repeated low fit, and user rejection.
