# Spar 0.6.4 beta

Spar is a statically typed programming language for scripts, configuration, and task automation. It began as a configuration language. Current `.spar` programs also have functions, control flow, modules, packages, asynchronous execution, and a `main` entry point. This is a beta: language and tooling interfaces may change.

This Wiki covers the verified 0.6.4-beta.1 release. The [Spar repository](https://github.com/oraclevs/spar) has the compiler README, migration guide, and detailed implementation notes. The official website still describes an older release and is not the beta reference.

## Install

The verified prebuilt toolchain targets Linux x86_64 GNU. Download the archive, SHA-256 sidecar, and installer from the [Sparsh 2.0.1-beta.1 release](https://github.com/oraclevs/sparsh/releases/tag/v2.0.1-beta.1). From the directory containing both archive and sidecar, run:

```sh
sha256sum -c spar-toolchain-0.6.4-beta.1-sparsh-2.0.1-beta.1-x86_64-unknown-linux-gnu.tar.gz.sha256
bash install-beta.sh ./spar-toolchain-0.6.4-beta.1-sparsh-2.0.1-beta.1-x86_64-unknown-linux-gnu.tar.gz
```

The archive contains `spar`, `spar-ls`, `sparsh`, standard library sources, and the first-party Sparsh package. The installer saves existing binaries before replacing them. The [tagged source installer](https://raw.githubusercontent.com/oraclevs/sparsh/v2.0.1-beta.1/install-from-source.sh) requires Git, Rust, Cargo, and a C compiler. Keep the matching sibling repositories together for a manual [Spar source build](https://github.com/oraclevs/spar/blob/beta-2026-12/README.md#build-from-source).

## Quickstart

Save as `hello.spar`:

```spar
struct Greeting {
    name: string;
};

fn greet(person: Greeting) -> string {
    return "Hello, ${person.name}!";
};

fn main() -> int {
    var person = Greeting(name: "Spar");
    println(value: greet(person: person));
    return 0;
};
```

```sh
spar check hello.spar
spar exec hello.spar
# Hello, Spar!
```

These commands passed using the installed Linux release archive outside the development workspace. `spar check` validates the program without running `main`.

## Ecosystem

- [Spar](https://github.com/oraclevs/spar): compiler, runtime, CLI, and standard library integration.
- [Spar Libraries](https://github.com/oraclevs/spar-libraries): current standard library and package sources, plus native SDK crates.
- [Sparsh](https://github.com/oraclevs/sparsh): interactive shell using Spar configuration and programs.
- [Spar language server](https://github.com/oraclevs/spar-ls): diagnostics and editor intelligence for Spar 0.6.4-beta.1.
- [VS Code extension](https://github.com/oraclevs/vscode-spar) and [Tree-sitter grammar](https://github.com/oraclevs/tree-sitter-spar): editor support.
- [Command](https://github.com/oraclevs/spar-command), [Process](https://github.com/oraclevs/spar-process), and [SCOC](https://github.com/oraclevs/scoc): command plans, process execution, and command-output parsers.

## Known limits

Source builds require compatible sibling repositories. The six older individual library package branches use a previous manifest layout; use the aggregate Spar Libraries beta source instead. Whole-program lint coverage is incomplete, and qualified imported constants cannot name `FixedList` lengths. Sparsh has a documented structured-pipe inference limit. The prebuilt archive and hosted release checks cover Linux x86_64 GNU; other operating systems and a manual VS Code session were not verified in this release process. See the [Spar migration guide](https://github.com/oraclevs/spar/blob/beta-2026-12/CORE_LANGUAGE_MIGRATION.md) and [Sparsh migration guide](https://github.com/oraclevs/sparsh/blob/beta-2026-12/MIGRATION_BETA.md) before moving older programs or shell configurations.
