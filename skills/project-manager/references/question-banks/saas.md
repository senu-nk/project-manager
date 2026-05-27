# SaaS — Type-Specific Questions (Phase 3)

Ask only what the universal phase didn't already cover. One at a time, options + escape.

## Questions
1. **Tenancy.** "Single-tenant or multi-tenant?" Options: Single / Multi-tenant (shared) /
   Multi-tenant (isolated) / Not sure.
2. **Auth & roles.** "What user roles exist and what can each do?" Free-text; probe for
   admin vs member vs billing-owner.
3. **Billing.** "How is it monetized?" Options: Flat subscription / Tiered plans /
   Usage-based / Free + paid / Undecided (→ log Open Question).
4. **Plan limits / entitlements.** "What differs between plans?" Free-text. Skip if billing = Undecided.
5. **Limit enforcement.** "When a usage limit is hit, what happens?" Options: Hard block /
   Soft cap + warning / Auto-upsell prompt / Overage billing / Not sure. Skip if no plan limits.
6. **Payment failure / lapse.** "What happens when a payment fails or a subscription expires?"
   Options: Grace period then downgrade / Immediate downgrade to free / Lock out + retain data /
   Cancel + delete / Not sure (→ log Open Question). Skip if billing = Undecided.
7. **Onboarding.** "How does a new account get started?" Options: Self-serve signup /
   Invite-only / Sales-assisted / Other.
8. **Notifications.** "What does the system notify users about, and on which channels?"
   Options: None in v1 / Email only / In-app only / Email + in-app / Email + Slack/webhook / Other.
9. **Key SaaS metrics.** "What must the product measure (activation, MRR, churn)?" Free-text.
