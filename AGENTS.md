# Working on WoofWare.BalancedReducer

Exercise changes in `WoofWare.BalancedReducer.Test`. Check that incremental changes produce the same result as a fresh reduction.

Read [CLAUDE.md](CLAUDE.md) for the project conventions and detailed commands.

Run these checks from the repository root.

```sh
nix develop -c dotnet build
nix develop -c dotnet test
```
