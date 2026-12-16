# Grilling Preferences

Customizes `/grill-me` for this repo. Overrides defaults in `grilling`.

## Companion skills

- Invoke the `domain-modeling` skill alongside `grilling` so resolved terms and hard-to-reverse decisions are captured in `GLOSSARY.md` and `docs/adr/` as we go.

## Pacing

- Ask the whole frontier in one round. *(Change to "Ask one question at a time" if you prefer single-question rounds.)*

## Required lenses

Cover these branches before the frontier can close:

1. **Problem before solution**: If the user leads with a proposed solution ("what"), push back in round 1 to surface the underlying problem ("why") and explore simpler or better alternatives before grilling implementation.
2. **Product design**: Hold the user to a high bar on product craft — interrogate user flows, defaults, empty/error states, and whether the design earns its complexity. Push back on half-baked UX instead of rubber-stamping it.
3. **Security survey**: Treat security as a dedicated branch of the tree. Survey trust boundaries, auth/authz, data exposure, input validation, secrets/permissions, and abuse vectors before closing the frontier.
4. **Code previews**: Use `/show-me` to preview relevant existing or proposed code whenever a decision hinges on concrete implementation, interfaces, or flows.
