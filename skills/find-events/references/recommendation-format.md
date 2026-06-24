# Recommendation Format

Use concise grouped digests. Keep cards short, but include enough judgment to make decisions.

## Digest Header

```text
FindEvents 半月小报
Scope: 北京 / 线上, 2026-06-24 to 2026-07-08
Method: checked aggregators first, then platforms and selected sources
```

Mention categories checked when useful.

## Main Groups

Group by user-facing activity themes:

- 科技与创新
- AI 与开发者实践
- 创业 / 副业 / 商业
- 艺术展览 / 设计
- 文化讲座 / 读书会
- 心理 / 自我探索
- 市集 / 城市生活
- 演出 / 放映 / 音乐
- 运动 / 户外 / 身体体验
- 亲子 / 教育

Add optional value tags inside cards when useful:

- 社交交流
- 个人学习
- 放松充电
- 作品产出
- 灵感素材
- 职业机会

## Card Format

```text
**Activity or Bundle Name**
Type: ...
Time/Place: ...
Why it fits: ...
Suggestion: ...
Source: ...
Confidence: high/medium/low
```

## Bundle Examples

Same series:

```text
**Cafe Cursor China city series**
Type: AI 与开发者实践
Time/Place: Guangzhou 6/25, Shenzhen 6/26, Hangzhou 6/27
Why it fits: Strong Cursor and AI builder signal.
Suggestion: Do not recommend for a Beijing user unless they will be in those cities; keep as watchlist signal for Beijing/online editions.
```

Same venue:

```text
**UCCA 798 route**
Type: 艺术展览 / 设计
Time/Place: UCCA Beijing, current and upcoming exhibitions
Why it fits: Combine a daily-life/feeling-oriented exhibition with a more experiential contemporary art show.
Suggestion: Schedule one 798 half-day rather than treating them as separate trips.
```

## Watchlist Signals

Use this section for interesting but not actionable items:

```text
Watchlist Signals
- Cursor hackathons are active globally, but no matching Beijing/online action found.
- OPC Agent Skills event has expired, but OPC/BotLearn should stay in frontier tech watchlist.
```

## Honesty Rules

- Do not say a category has no events unless relevant aggregators and platforms were checked.
- Say "not verified" when a source lacks exact time, address, or registration status.
- Do not over-recommend an event just because it is famous.
- Remove or downgrade sources the user explicitly dislikes.
