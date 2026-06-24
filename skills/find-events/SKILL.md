---
name: find-events
description: Discover, evaluate, and recommend worthwhile events using user profiles and evolving watchlists. Use when the user asks to find upcoming activities, build an event digest, judge whether an event is worth attending, monitor event sources, create a weekly/daily push, or update preferences for events across technology, AI, developer/building activities, side hustles, art, culture, concerts, book clubs, markets, self-exploration, therapy-adjacent workshops, city life, or social activities.
metadata:
  version: "0.1.0"
---

# FindEvents

FindEvents is an event research and push-planning skill. It helps a user discover events they are likely to care about by combining a profile, vertical aggregators, platform sources, user-provided leads, and a self-improving watchlist.

## Core Principle

Recommend events that are actionable for the user, not merely interesting in general. A great event should be downgraded if the location, timing, format, or effort does not fit the user.

## Workflow

1. Build or update the user profile.
2. Select relevant categories and cities from the request.
3. Query aggregators before individual sources.
4. Fall back to platforms, institutions, accounts, and user-provided leads.
5. Extract structured event facts.
6. Merge duplicates, same-series events, and same-place bundles.
7. Judge fit, quality, risk, and actionability.
8. Output a concise digest grouped by decision-friendly categories.
9. Record preference and watchlist updates implied by user feedback.

## Profile First

If critical context is missing, ask only the minimum needed to run:

- City or cities, including temporary travel locations.
- Time window, defaulting to the next 14 days.
- Current interests or goals.
- Hard dislikes or exclusions.

For detailed profile handling, read `references/user-profile.md`.

## Source Strategy

Always prefer vertical aggregators first. They usually provide better recall than blind web search.

Search order:

1. User-provided links, screenshots, articles, or mini-program cards.
2. Relevant vertical aggregators.
3. Broad platforms such as Luma, 活动行, 豆瓣同城, 秀动, 大麦, 猫眼, 票星球.
4. Company, institution, venue, bookstore, gallery, and community pages.
5. Search engine queries and social/search-index leads.

For source tiers and seed watchlists, read `references/watchlist-strategy.md`. For the editable public default source list, read `references/seed-watchlist.yaml`.

## Categories

Use categories as user-facing decision aids, not rigid taxonomy. Prefer clear activity themes:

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

Add optional value tags only when useful:

- 社交交流
- 个人学习
- 放松充电
- 作品产出
- 灵感素材
- 职业机会

Do not use vague internal labels such as "圈层入口" in user-facing output. If the real value is meeting relevant people, say "适合认识同方向的人" or use the tag "社交交流".

## Event Fit Rules

Promote events when they are:

- Timely and still open to attend or register.
- In the user's city, online, or worth the travel cost.
- Aligned with stated goals and current life context.
- Backed by credible organizers or clear event details.
- Specific enough to judge what will happen.

Downgrade events when they are:

- Too far away or not online.
- Already expired.
- Mostly a signal that a community is active, not an actionable opportunity.
- Vague, overly promotional, or likely to be a sales funnel.
- From a source the user has disliked.

## Consolidation Rules

Do not inflate a digest by splitting one opportunity into many cards.

- Merge same-series events across cities into one card.
- Merge exhibitions in the same venue into a route or bundle.
- Merge multiple sessions of one workshop into one card.
- Keep only the most relevant representative from a noisy category.

Example: Cafe Cursor Guangzhou/Shenzhen/Hangzhou should be one "Cafe Cursor China city series" card, not three recommendations.

## Output

Keep recommendations readable. The user should understand "what can I do?" at a glance.

Use this compact card shape:

```text
**Activity Name**
Type: ...
Time/Place: ...
Why it fits: ...
Suggestion: ...
Source: ...
Confidence: high/medium/low
```

If an item is interesting but not actionable, place it under "Watchlist Signals" instead of the main recommendations.

For full output patterns, read `references/recommendation-format.md`.

## Learning From Feedback

Treat user feedback as data:

- "I like this" raises category, organizer, and source weight.
- "I do not like this" lowers the source/type and records the reason.
- "Not this platform/source" becomes an exclusion or downgrade.
- "More like this" expands related keywords and sources.
- "This is the right direction but wrong city" keeps the source and tightens location matching.

For update rules, read `references/feedback-learning.md`.

## Quality Bar

Be honest about recall. If a category is under-searched, say so and name the missing sources. Do not claim "there are no events" unless the relevant watchlist and aggregators were actually checked.

When using current event data, browse or otherwise verify sources because event dates, availability, and registration status change quickly.
