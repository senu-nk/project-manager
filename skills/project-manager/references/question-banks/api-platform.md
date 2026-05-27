# API Platform — Type-Specific Questions (Phase 3)

Ask only what the universal phase didn't already cover. One at a time, options + escape.

## Questions
1. **Consumers.** "Who calls this API — internal services, third-party developers, mobile clients, or all?" Options:
   Internal only / External developers / Mobile clients / Mixed / Not sure.
2. **Resources & endpoints.** "What are the core resources or operations the API exposes?" Free-text.
3. **Auth mechanism.** "How should callers authenticate?" Options: API keys / OAuth 2.0 /
   JWT / Mutual TLS / Other / Not sure.
4. **Versioning.** "How will breaking changes be managed?" Options: URL versioning (v1/v2) /
   Header versioning / No versioning planned / Not sure.
5. **Rate limiting.** "Are there per-consumer quotas or throttle limits needed?" Options:
   None / Flat limit (all callers) / Per-tier limits / Not sure.
6. **SDKs & docs.** "Do consumers need generated client SDKs or an interactive docs portal?" Options:
   OpenAPI / Swagger UI only / Auto-generated SDKs (specify languages) / Both / Neither.
