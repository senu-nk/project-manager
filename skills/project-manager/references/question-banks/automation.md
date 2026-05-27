# Automation — Type-Specific Questions (Phase 3)

Ask only what the universal phase didn't already cover. One at a time, options + escape.

## Questions
1. **Triggers.** "What starts the automation?" Options: Scheduled (cron) / Webhook / User action /
   Event from another system / File arrival / Other.
2. **Actions.** "What does the automation do when triggered?" Free-text; probe for data transforms,
   API calls, notifications, file operations, or record creation.
3. **Systems connected.** "Which external systems or services must it integrate with?" Free-text; list
   all sources and destinations (APIs, databases, queues, SaaS tools).
4. **Scheduling.** "If time-based, what is the schedule and timezone?" Free-text; probe for
   frequency, allowed windows, and daylight-saving considerations.
5. **Error & retry handling.** "If a step fails, should it retry, alert someone, or stop?" Options:
   Fail fast (stop immediately) / Retry with backoff / Dead-letter queue for manual review / Alert + continue.
6. **Observability.** "How will runs be monitored and audited?" Options: None needed / Logs only /
   Run history UI / Alerting on failure / Full audit trail / Not sure.
