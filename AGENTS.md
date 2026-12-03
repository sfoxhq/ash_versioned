# `ash_versioned` for Agents

<!--
SPDX-FileCopyrightText: 2026 sFOX and contributors <https://github.com/sfoxhq/ash_versioned/graphs/contributors>

SPDX-License-Identifier: Apache-2.0
-->

`ash_versioned` is an Ash extension that implements SCD type 2 versioning in a
resource's own table: every update appends a new row and marks the previous
row stale. It is built with Spark (`AshVersioned.Resource`,
`AshVersioned.Relationships`) and requires `AshPostgres`. `usage-rules.md`
describes how the library is meant to be used; read it before changing
behaviour.

## Project guidelines

- Before finishing, run `mix format`, `mix spark.formatter`,
  `mix compile --warnings-as-errors`, `mix test`, `mix credo --strict`,
  `mix sobelow --config`, `mix usage_rules.validate usage-rules.md`, and
  `mix dialyzer`, and fix anything they report. CI runs `mix test` on
  Elixir 1.18, 1.19, and 1.20, and the other tasks on Elixir 1.20.
- Tests need PostgreSQL. Connection settings come from the `POSTGRES_*`
  environment variables in `config/config.exs`. Migrations are generated, not
  committed: after adding or changing a resource under `test/support/`, run
  `mix test.reset_hard` to regenerate them and rebuild the test database.
- Do not add dependencies of any kind (runtime, optional, dev, or test)
  without discussing it first. See `CONTRIBUTING.md`.
- Do not change `@version` in `mix.exs`.
- Do not edit `CHANGELOG.md`. A maintainer writes it.
- Every source file starts with the SPDX header used in the existing files.
- Commit messages follow the conventions in `CONTRIBUTING.md` (types `feat`,
  `fix`, `chore`, `docs`, `deps`; `Breaking-Change` and `Fixes` trailers).

## Code layout

- `AshVersioned.Resource` and `AshVersioned.Relationships` define the DSL
  (`lib/resource/resource.ex`, `lib/relationships/relationships.ex`). Entity
  structs live next to them under `lib/resource/`.
- Spark pieces live in their own directory and namespace:
  `lib/transformers/` (`AshVersioned.Transformers.*`), `lib/verifiers/`
  (`AshVersioned.Verifiers.*`), `lib/changes/` (`AshVersioned.Changes.*`), and
  `lib/preparations/` (`AshVersioned.Preparations.*`).
- Each compile-time requirement is enforced by its own verifier that decides
  when it fails. Do not fold several requirements into one verifier through a
  shared table or loop. Shared lookups belong in `AshVersioned.Resource.Info`
  or a helper module; the decision to raise belongs to the verifier.
- Verifier errors are `Spark.Error.DslError` with the module, the DSL path,
  and a message that names the offending option or action and says how to fix
  it.

## Changing the DSL

When you add, remove, or rename a DSL section, entity, or option:

- Run `mix spark.formatter` to update `locals_without_parens` in
  `.formatter.exs`. CI runs `mix spark.formatter --check`.
- Run `mix spark.cheat_sheets` to regenerate `documentation/dsls/`. Do not
  edit those files by hand.
- Update `usage-rules.md`, `README.md`, and `documentation/topics/` or
  `documentation/tutorials/` where the behaviour they describe changed.

## Tests

- Tests live in `test/ash_versioned/` and use `AshVersioned.DataCase`.
- Test resources live in `test/support/ash_versioned_test/` as
  `AshVersionedTest.<Name>`, one per file, and are registered in
  `AshVersionedTest.Domain`.
- Test both what works and what a verifier rejects. For a resource that must
  fail to compile, define it inline with `Spark.Test.dsl_errors` and assert on
  the message:

  ```elixir
  errors =
    Spark.Test.dsl_errors do
      defmodule Elixir.AshVersionedTest.NoCreateActionWidget do
        @moduledoc false
        use Ash.Resource,
          domain: :"Elixir.AshVersionedTest.Domain",
          data_layer: :"Elixir.Ash.DataLayer.Ets",
          extensions: [AshVersioned.Resource]

        # ...
      end
    end

  assert [{AshVersionedTest.NoCreateActionWidget, dsl_errors}] = errors
  assert Enum.any?(dsl_errors, &(&1.message =~ "no `:create` action"))
  ```

- Behaviour that depends on the database (stale marking, identity scoping,
  upsert rejection) is tested against Postgres, not ETS.
- For every DSL option, test its default and a non-default value.

## When a linter or check fails

A failing check has one of two causes. The code has a real problem, or the
check is wrong for this code. In the first case, fix the code. In the second
case, fix the configuration of the check. Never change code only to make a
check stop matching it:

- Do not reorder arguments, options or keys, rename things, or move code to
  hide it from a check
- Do not add suppression comments (`# credo:disable-…`, `# sobelow_skip`,
  `# quokka:skip-…`) or dialyzer ignores unless a person asks for them
- If the check is wrong for this code, change its settings in `.credo.exs` or
  `.sobelow-conf` as narrowly as you can. Add a comment that tells why, and
  report the change
- If you cannot tell which cause applies, stop and ask

## Comments and documentation written by AI agents

`CONTRIBUTING.md` rejects undeclared AI output. The `AI:` prefix is how it is
declared. Every comment an AI agent writes or rewrites must start with `AI:`.
This applies to every file type (except `AGENTS.md`) and every comment form:

- Inline and block comments: `# AI: ...`
- Documentation strings: `@moduledoc`, `@doc` and `@typedoc` start with `AI:`,
  for example `@doc "AI: Builds the file path for a document."`. Put `AI:`
  once, at the start of the first line
- Spark DSL documentation: the `describe:` of a section or entity and the
  `doc:` of a schema option start with `AI:`
- Tagged comments: keep the tag first so tools still find it, for example
  `# TODO: AI: ...` and `# FIXME: AI: ...`
- Markdown files (`README.md`, `usage-rules.md`, `documentation/`, and the
  like): start every paragraph and list item the agent writes or edits with
  `AI:`

Also:

- If you rewrite a comment or paragraph a person wrote, add the prefix,
  because the text is now AI-written. Do not add the prefix to text you only
  move or leave unchanged.
- Never remove an `AI:` prefix, even when editing that text. A person removes
  it after reviewing it.
- This does not apply to commit messages or PR descriptions.

## Markdown in documentation strings

These rules apply to `@moduledoc`, `@doc` and `@typedoc`, and the
`sfox_credo` checks enabled in `.credo.exs` enforce them:

- Start each list item with `-`, never `*` or `+`
- Put a blank line between the text and the list
- Do not indent the list: each `-` lines up with the text above it
- Indent a wrapped line two spaces, under the item's text
- Put code examples and doctests in a fenced `` ```elixir `` block, never an
  indented block
- Start headings at `##`; `#` is the module name

````elixir
@moduledoc """
`new/2` starts an email with the configured sender.

- Set the body with `Template`
- Send with `Delivery`

```elixir
iex> new(:welcome, to: "a@example.com")
%Email{}
```
"""
````

## Elixir guidelines

- Always write `if` with a full `do`/`end` block, never the keyword form
  (`if condition, do: ..., else: ...`)
- Write a function with the keyword form (`def name(args), do: body`) only
  when the whole function fits on one line. When `mix format` would move `do:`
  or a `when` guard to its own line, use a full `do`/`end` block
- Predicate function names end in `?` and do not start with `is_`. Names like
  `is_thing` are for guards
- Never begin a function or variable name with `maybe`
- Never nest multiple modules in the same file (inline resources inside
  `Spark.Test.dsl_errors` in tests are the exception)
- Do not use `String.to_atom/1` on input
