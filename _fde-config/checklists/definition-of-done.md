# Definition of Done

A change is "done" only when all of these are true:

- [ ] Meets the requirement/user story as written (not a guessed
      interpretation)
- [ ] Error handling in place at integration boundaries (API calls, DB,
      file I/O, external services) — no silent failures
- [ ] No hardcoded credentials, API keys, or secrets
- [ ] Inputs validated/sanitized at system boundaries
- [ ] Tests written and passing: happy path + at least two edge/error cases
- [ ] Existing test suite still green
- [ ] Self-reviewed against the requirement before handing back
- [ ] Documentation updated (handover doc, inline comments only where the
      "why" isn't obvious)
- [ ] Changes committed with a clear message, in the client's own repo
