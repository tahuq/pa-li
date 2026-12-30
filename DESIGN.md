# hewin design notes

These design notes explain why hewin keeps its locale diff report sorted, small and free of runtime dependencies.

Goal: locale diff for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Plural rules vary: some languages have six plural forms, so this case is handled explicitly.
