# xiraz design notes

These design notes explain why xiraz keeps its lang sort report sorted, small and free of runtime dependencies.

Goal: lang sort for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers repair broken markup differently than strict parsers, so this case is handled explicitly.
