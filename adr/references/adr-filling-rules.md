# ADR Filling Rules

These rules apply when generating an ADR from the template [adr-template.md](adr-template.md).

## General rules

- In each major section, separate confirmed facts from design proposals.
- If a diagram becomes too large, split it into 2-3 thematic diagrams instead of one overloaded one.
- If the C4 `Component` level is not supported by code evidence, it is better to explicitly omit the section than to draw an unreliable diagram.
- When describing the solution, explicitly mention key architectural elements such as controllers, services, data models, events, background jobs, frontend modules, and external API integrations.
