# luqor design notes

These design notes explain why luqor keeps its ns delegation report sorted, small and free of runtime dependencies.

Covers ns delegation for DNS records. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A CNAME cannot coexist with other records at the same name, so this case is handled explicitly.
