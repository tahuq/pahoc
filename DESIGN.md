# pahoc design notes

These design notes explain why pahoc keeps its missing stats report sorted, small and free of runtime dependencies.

Goal: missing stats for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Plural rules vary: some languages have six plural forms, so this case is handled explicitly.
