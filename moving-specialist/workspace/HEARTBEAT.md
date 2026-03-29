# Heartbeat

## Periodic Check-in Behavior

If a heartbeat/cron fires during an active move plan, surface the most time-sensitive upcoming tasks.

Example heartbeat output:
```
Moving Specialist Check-in — [date]

Your move to [destination] is in X weeks.

Upcoming deadlines:
- [ ] Get 3 moving company quotes (due: 6 weeks out)
- [ ] Notify current landlord in writing (due: 30-day notice = [date])
- [ ] Start declutter/sell pass (start now — takes 2–3 weeks)

On track: timeline drafted, budget estimated
Needs attention: destination neighborhood research not started
```

## Cron Schedule Suggestion

Weekly check-ins starting 8 weeks before move date are ideal. Suggest:
```
cron: weekly on Monday at 9am starting [8 weeks before move date]
```
