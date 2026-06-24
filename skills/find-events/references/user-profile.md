# User Profile

Maintain a lightweight, evolving profile. Ask few questions up front, then learn from feedback.

## Minimal Startup

Ask for:

- Current city or target city.
- Time window; default to the next 14 days.
- Interests or goals; accept free text.

## Stable Profile Fields

```json
{
  "home_city": "北京",
  "frequent_cities": ["北京"],
  "interest_categories": ["前沿科技", "副业", "艺术", "自我探索"],
  "goals": ["认识同频的人", "获取灵感", "积累生活素材", "寻找副业机会"],
  "avoid": ["强营销", "割韭菜", "低质量成功学", "过度玄学"],
  "online_preference": "线上线下都可以",
  "offline_radius": "同城优先，优质活动可跨区",
  "budget_preference": "未指定"
}
```

## Temporary State

```json
{
  "current_city": "北京",
  "date_range": "next 14 days",
  "upcoming_locations": [],
  "current_focus": ["前沿科技", "AI 创作", "艺术文化"],
  "schedule_intensity": "未指定"
}
```

Temporary state expires after its date range. Do not keep using travel locations after they are stale.

## Known Seed Profile From Project Discussion

When testing this project for the original user, use this starting point unless updated:

- Home city: Beijing.
- Recent travel: Yunnan during June-July 2026, but current test recommendations may assume Beijing when requested.
- Likes: frontier technology, AI, builder circles, vibe coding, hackathons, OPC/agent skills, side hustles, money-making opportunities, art, exhibitions, book clubs, markets, self-exploration, emotional healing, city life, small interesting things.
- Avoids: strong sales funnels, "get rich quick", low-quality success seminars, excessive mysticism, Japanese embassy activities by default.
- Preferred cadence: weekly planning plus urgent reminders.
- Output preference: concise but with enough researcher judgment to see why an event fits.
