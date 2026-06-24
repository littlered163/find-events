# Feedback Learning

Use feedback to update both the user profile and watchlist. The skill may not have a database, but should still state the update that should be persisted.

## Feedback Mapping

Positive:

- "I like this" -> raise event type, organizer, source, keywords.
- "More like this" -> add adjacent keywords and similar sources.
- "This is exactly it" -> mark source or pattern as trusted.

Negative:

- "I do not like this" -> lower event type/source and record reason.
- "This is too far" -> tighten location/travel threshold.
- "This is too salesy" -> raise sales-funnel penalty.
- "This source is bad" -> mark source cooldown or blocked.
- "Not this platform/source" -> add exclusion unless user says it is temporary.

Correction:

- If the user corrects a keyword, update immediately. Example: "vibe coding, not ICPC" means stop using ICPC unless explicitly requested and add vibe coding/build night/shipathon/AI builder.
- If the user says categories are too narrow, broaden them. Example: replace "AI coding" with "科技与创新" or "AI 与开发者实践" depending on the event.
- If the user says duplicate activities should merge, add a consolidation rule.

## Persistence Notes

When no storage exists, end with a short "Profile/watchlist updates to persist" section.

Example:

```text
Persist:
- Downgrade Japanese embassy activities for this user.
- Add WaytoAGI Events as trusted for frontier technology.
- Add 豆瓣同城, 秀动, 粗门玩, 小萝卜 as high-priority light-life aggregators.
```

## Learning Guardrails

- Do not overfit from one weak signal.
- Treat explicit user statements as stronger than clicks or inferred interest.
- Keep temporary preferences separate from stable preferences.
- Prefer lowering weight over hard-blocking unless the user clearly rejects a source or category.
