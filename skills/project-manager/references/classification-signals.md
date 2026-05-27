# Classification Signals (Phase 1)

Infer the project type(s) from the vision brief by signal-matching, then confirm with
the user. Never ask the user to self-classify cold.

## Type tags & signals
| Type tag | Strong signals in the brief |
|----------|------------------------------|
| saas | subscription/recurring revenue, multi-tenant, accounts, dashboards, "customers" |
| web-app | interactive browser app, logged-in sessions, CRUD UI, not necessarily subscription |
| website | mostly content/marketing/brochure, pages, SEO, low interactivity |
| internal-tool | for staff/employees, ops/admin, not public, efficiency framing |
| api-platform | the product *is* an API/SDK, developer consumers, endpoints, integration |
| ai-llm-product | LLM/ML at the core, prompts, agents, generation, model pipeline |
| ecommerce | selling products from a catalog, cart, checkout, inventory (payments in service of buying goods) |
| mobile | iOS/Android app, on-device, push notifications, app store |
| cli | command-line tool, terminal, scripts, developer workflow, flags |
| data-dashboard | analytics, reporting, charts, metrics, read-heavy visualization |
| automation | workflows, triggers, scheduled jobs, integrations between systems |
| broad-early-stage | idea too vague to classify; route to MVP-shaping (see fuzzy threshold) |

## Tie-breakers
- Subscription + dashboards → prefer `saas` over `web-app`.
- "For our team/staff" with no external customers → `internal-tool` even if web-based.
- Multiple legitimate matches (e.g. subscription product with an LLM core) → tag BOTH
  (`saas` + `ai-llm-product`); both banks load in Phase 3.
- Payments/invoicing/billing WITHOUT a product catalog or cart → NOT `ecommerce`. It's
  fintech/billing: tag `saas` (and `automation` if there are scheduled triggers like
  payment reminders). "Handles money" alone never implies `ecommerce`.

## Fuzzy threshold (route to MVP-shaping — FR-6)
Route to `broad-early-stage` MVP-shaping when NO type's signals clearly dominate:
zero strong signals, OR the top two candidates are within one signal of each other AND
neither exceeds two signals.
