# getty-next (retired)

This was the test marketplace before the first release. Since 2026-12-06 Getty's agent plugins
are released in the `getty` marketplace, **[Getty/marketplace](https://github.com/Getty/marketplace)**.
This repository is archived; its entries point at the `v0.11.0` release tags one last time and
get no further updates.

Switch to `getty` in Claude Code (git must be installed):

```
/plugin marketplace remove getty-next
/plugin marketplace add https://github.com/Getty/marketplace.git
/plugin install agent-construction-kit@getty
```

Install other plugins the same way (`<plugin>@getty`). Removing `getty-next` uninstalls the
plugins installed from it; install them again from `getty`.
