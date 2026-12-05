# getty-next

Test releases of Getty's agent plugins, one step before the `getty` marketplace (`Getty/marketplace`).
Entries here are pinned to release-candidate tags (`1.0.0-rc.N`); nothing here follows a branch.
The line is: build everything, one test release of all of it through this marketplace, test it through,
then 1.0 on all of it, then the `getty` marketplace.

Claude Code:

```
/plugin marketplace add https://github.com/Getty/getty-next.git
/plugin install <plugin>@getty-next
```

Do not install the same plugin from `getty` and `getty-next` side by side in one scope.
