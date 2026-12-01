# 1st Cycle Integrated Project: Contributing to Nushell

Project for the **1st Cycle Integrated Project in Computer Science and Engineering (PIC)** at Instituto Superior Técnico, 2023/2024.

A contribution to **[Nushell](https://github.com/nushell/nushell)**, a modern open-source shell written in **Rust**. Working as a team of two, we picked issues from the project, implemented a **bug fix** and a **new feature**, and got both reviewed and merged into Nushell by its maintainers.

## Contributions

### Feature: pipeline input for `stor insert` and `stor update`

**[Pull request #12882](https://github.com/nushell/nushell/pull/12882)**, merged (+253 / −135 lines)

The `stor` commands work with Nushell's in-memory SQLite database. Before this change, `stor insert` and `stor update` only accepted data through a flag (`--data-record` or `--update-record`). Now a record can also be **piped** into them, which fits the way Nushell is meant to be used:

```nu
# before
stor insert --table-name people --data-record {name: "Ana", age: 21}

# after: the record can also come from the pipeline
{name: "Ana", age: 21} | stor insert --table-name people
```

We changed both commands' signatures to accept a record as input, made the data flags optional, and added a shared helper that takes the record from whichever source was used and returns an error if both are given at once.

### Bug fix: `encode` with UTF-16

**[Pull request #12411](https://github.com/nushell/nushell/pull/12411)**, merged, released in Nushell 0.93.0 (closes [#10591](https://github.com/nushell/nushell/issues/10591))

The `encode` command's help said UTF-16 encodings weren't supported, but using them didn't fail: it silently returned UTF-8 bytes instead. The fix makes `encode` return a clear error for `utf-16le` and `utf-16be`, and updates the help text.

## What We Learned

From our report (`PIC_Report-Group_2017.pdf`):

- **Rust:** it was our first time using Rust, including its approach to errors and missing values with `Result` and `Option`.
- **Working in a large codebase:** we had to learn Nushell's structure and coding conventions so our code fitted in and could be maintained.
- **Open-source workflow:** we discussed the design with the maintainers before implementing it, followed their review process, and learned that on an active project, speed and organisation matter, since someone else can submit a fix for the same issue first.
- **Estimating effort:** we planned about 200 lines of code and 16 hours. The feature ended up at 253 lines added and 135 removed, and took 24 hours, mostly because of the time spent learning Rust and the codebase.

## Authors

Group 2017
- João Fidalgo
- Rodrigo Friães
