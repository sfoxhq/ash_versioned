# Rules for working with AshVersioned

<!--
SPDX-FileCopyrightText: 2026 sFOX and contributors <https://github.com/sfoxhq/ash_versioned/graphs/contributors>

SPDX-License-Identifier: Apache-2.0
-->

## Understanding AshVersioned

AshVersioned is an Ash extension implementing Slowly Changing Dimension type 2
versioning _in the resource's own table_. Every update appends a new row; the
previous row is flagged stale (`latest_version: false`) in the same
transaction. Old rows are never deleted and never modified except for the
latest flag and the update timestamp.

It is not AshPaperTrail (separate history table), not an event log, and not a
temporal table. Do not mix their idioms in.

## Resource requirements

```elixir
defmodule MyApp.Widget do
  use Ash.Resource,
    domain: MyApp.Domain,
    data_layer: AshPostgres.DataLayer,
    extensions: [AshVersioned.Resource]

  versioning do
  end

  actions do
    defaults [:read]
    create :create, accept: [:status]
    update :update, accept: [:status]
  end

  attributes do
    integer_primary_key :id, public?: false
    attribute :status, :string, public?: true, allow_nil?: false
    create_timestamp :inserted_at
    update_timestamp :updated_at
  end
end
```

Compile-time requirements (all enforced by verifiers):

- A single generated surrogate primary key (`integer_primary_key`,
  `uuid_v7_primary_key`, `uuid_primary_key`). No composite or natural keys.
  Prefer `public?: false`.
- `create_timestamp` and `update_timestamp` attributes (default names
  `:inserted_at` / `:updated_at`; override with `create_timestamp_attribute` /
  `update_timestamp_attribute`).
- At least one `create` action.
- No `destroy` actions unless `archive` is configured.
- No `upsert?` create actions.
- No `manual` update actions unless listed in `exclude_update_actions`.
- No `AshArchival.Resource` on the same resource; use `versioning.archive`.
- Do not declare `resource_id`, `version_number`, or `latest_version`
  yourself; they are generated. To adopt existing columns, use
  `define_attribute? false` (see "Porting" below).

## Identity vs primary key

- `resource_id` (identity attribute) is the stable handle for the logical
  object. `id` (primary key) identifies one version and changes on every
  update.
- **Never look up, filter, join, or store foreign keys by `id`.** Use
  `resource_id`. A specific version is `resource_id` + `version_number`.
- After an update, the returned record has a new `id`. Do not reuse the old
  struct for a second update; it is stale and fails with
  `Ash.Error.Changes.StaleRecord`. Always update from the most recent record.

## Reading

- All read actions are automatically scoped to `latest_version == true` (and
  `archived == false` when archival is enabled). Do not add that filter
  yourself.
- To see every version, use the generated `:version_history` read action
  (renamable via `history_action`):

  ```elixir
  MyApp.Widget
  |> Ash.Query.for_read(:version_history)
  |> Ash.Query.filter(resource_id == ^resource_id)
  |> Ash.Query.sort(version_number: :asc)
  |> Ash.read!()
  ```

- Custom read actions that must see stale rows go in
  `versioning.exclude_read_actions`. Names listed there must exist.
- Global `preparations` on a versioned resource **must** skip the history
  action (and should skip other excluded actions), or updates will fail with
  `StaleRecord`. Use
  `AshVersioned.Resource.Info.versioning_all_excluded_read_actions!(query.resource)`
  to decide whether to apply.

## Writing

- Write ordinary `update` actions. AshVersioned wires every update action into
  a versioned append; do not write `manual` implementations or hand-roll the
  stale/reinsert logic.
- Updates are non-atomic. Bulk updates require `strategy: :stream`.
- `exclude_update_actions` makes an update in-place, which rewrites history.
  Only use it when explicitly required.
- No upserts. Replace with lookup-then-create-or-update inside
  `Ash.transact/2`, treating a duplicate-identity error on create as an
  expected race outcome.
- Never call `__ash_versioned_mark_stale__` or `__ash_versioned_reinsert__`
  directly. Policies only need to authorize the user-facing action.

## Deletion and archival

Versioned records cannot be deleted. Enable soft deletion with:

```elixir
versioning do
  archive()
end
```

This generates `:archive` (destroy, sets `archived: true` via a versioned
update), `:get_with_archived` (read by identity, ignores archived), and
`:unarchive` (update). Each can be renamed or set to `false`. If any destroy
action already exists, `:archive` is not generated and existing destroys
become soft.

`archive.exclude_read_actions` (ignore archived, still latest-only) is
different from top-level `exclude_read_actions` (ignore all scoping).

## Identities (unique constraints)

Every additional `identity` must have one of these shapes or compilation
fails, because the old row and new row coexist during an update:

```elixir
# unique among current rows
identity :unique_code, [:code], where: expr(latest_version == true)

# unique across full history: must include both resource_id and version_number
identity :code_history, [:code, :resource_id, :version_number]
```

Do not add `postgres.identity_wheres_to_sql` for the `latest_version` form;
AshVersioned supplies it.

If the secondary key is really the object's natural key, make it the
versioning identity instead:

```elixir
versioning do
  identity :code, type: :string, origin: :accepted
end
```

Non-UUID identity types require `origin: :accepted`.

## Relationships

Plain `belongs_to` to a versioned resource points at one _version_. Use the
versioned variants (from `AshVersioned.Relationships`, included automatically
in versioned resources; add it as an extension on unversioned resources):

```elixir
# any resource pointing at a versioned resource
use Ash.Resource, extensions: [AshVersioned.Relationships]

relationships do
  belongs_to_versioned :project, MyApp.Project
end

# on the versioned resource, pointing back
relationships do
  has_many_versioned :tasks, MyApp.Task do
    source_attribute :resource_id
  end
end
```

- `belongs_to_versioned` joins on the destination's identity attribute
  (default `:resource_id`); set `destination_attribute` if it differs. The
  verifier checks it.
- `has_one_versioned` / `has_many_versioned` _from_ a versioned resource need
  `source_attribute` set to the identity attribute.
- The destination of any `*_versioned` relationship must be an
  `AshVersioned.Resource`.
- Versioned relationships include archived destinations. Add
  `filter expr(archived == false)` to exclude them.
- Every hop in a `through` path that targets a versioned resource must be a
  versioned relationship.
- `many_to_many` to versioned resources is not supported.
- Do not try to restore a database foreign key or
  `validate_destination_attribute?`; both are intentionally disabled.
- `__ash_versioned_read__` and `__ash_versioned_latest__` are reserved names.

## Actor attribution

```elixir
versioning do
  belongs_to_actor :edited_by, MyApp.User   # real relationship
  reference_actor :changed_by               # string attribute
end
```

- Set from the action's actor on each new version. Pass `actor:` to the
  action; there is nothing to set manually.
- `belongs_to_actor` per actor resource type; only the matching one is set.
- `reference_actor` for heterogeneous or non-resource actors (must implement
  `String.Chars`, or provide `transform`).
- Versioned actors are recorded by identity attribute, not primary key.
- Attribution only happens when the update changes something. To force a
  version purely for attribution, change a real (hidden) attribute.

## Porting an existing SCD2 table

Adopt existing columns instead of generating them:

```elixir
versioning do
  identity :mo_id, define_attribute?: false
  version :mo_version, define_attribute?: false
  latest :mo_is_latest, define_attribute?: false
end
```

The adopted attributes must be non-nullable; version must be an integer and
latest a boolean. Use `source_prefix` or per-entity `source` to map generated
attributes onto differently named columns.

## Migrations

AshVersioned only adds attributes and identities; use the normal
`mix ash.codegen` flow. Expect the two generated unique indexes (`resource_id`
where latest, and `resource_id` + `version_number`).
