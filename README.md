# FDE Workspace

This is the operating root for Forward Deployed Engineer (FDE) work across
clients. It keeps reusable process/config separate from client work, and
keeps every client's project fully isolated from every other.

## Layout

```
FDE_Assignment/
├── _fde-config/           Reusable playbook — never client-specific
│   ├── OPERATING_RULES.md How engagements are run (lifecycle, approval
│   │                      rules, isolation rules)
│   ├── templates/         Reusable docs: requirements brief, user story,
│   │                      ADR, test plan, handover doc
│   └── checklists/        Kickoff / definition-of-done / delivery checklists
│
└── clients/
    └── <client-name>/     One folder per client (created at kickoff)
        ├── CLIENT_NOTES.md  Contacts, constraints, business context
        ├── intake/          Raw inputs as received (transcripts, specs)
        ├── docs/            Requirements, designs, decisions produced here
        └── repo/            Independent git repository — the actual code
```

## Rules of the road

- Read `_fde-config/OPERATING_RULES.md` before starting any engagement —
  it defines the lifecycle (understand → plan → design → build → test →
  review → document) and the approval/isolation rules.
- Each client gets its own folder under `clients/` and its own independent
  git repository under `clients/<name>/repo/`. No client's code, context,
  or history is referenced while working on another client's.
- Use the templates in `_fde-config/templates/` to keep documentation
  consistent across engagements.
- Session- or task-specific restrictions (e.g. "don't touch client X this
  session", "use account Y only") apply for their stated scope and are
  recorded in that session, not assumed to persist automatically.
