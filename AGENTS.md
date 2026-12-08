# Agent guide

This is the STFC-Mod fork of [Perfare/Il2CppDumper](https://github.com/Perfare/Il2CppDumper).
It produces the `dump.cs` and `il2cpp.h` that [STFC-Mod/mod](https://github.com/STFC-Mod/mod) checks its bindings against.
Read the "STFC-Mod fork" section of [README.md](README.md) for run steps.

## Toolchain

- .NET 10 SDK. `global.json` pins it; .NET 8 reached end of life in November 2026.
- The single project targets `net10.0`. Do not add older target frameworks back.
- Build: `dotnet build Il2CppDumper/Il2CppDumper.csproj -c Release`
- Output: `Il2CppDumper/bin/Release/net10.0/Il2CppDumper.dll`, run with `dotnet <dll> ...`.

## Running unattended

- Pass all three arguments; the dumper only prompts when they are missing.
- Give it a single-architecture binary. A universal Mach-O makes it ask which slice to use, so extract one first
  with `lipo -thin arm64`.
- The exit key prompt is skipped when stdin is redirected, so run it with `</dev/null` from scripts.

## Changes

- Branches: `fix/xxx` for fixes, `feat/xxx` for features. Rename the branch if the work changes kind.
- Pull requests target this fork's `master`, never Perfare's repository.
- Keep upstream code recognisable so upstream fixes still merge. Track upstream with an `upstream` remote
  pointing at `https://github.com/Perfare/Il2CppDumper.git`.
- Stored line endings are LF (`.gitattributes` has `* text=auto`); do not commit whole-file line-ending changes.
- After a change, rebuild and dump a current STFC client. Confirm `dump.cs` still passes
  `python3 scripts/check-il2cpp-dump.py check <dump.cs>` from the mod repository.
