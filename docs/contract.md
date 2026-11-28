# Contract

The single source of truth for every stream.
Only the lead changes it, after the owner's OK.
A stream that needs a change stops and reports it.

## Time

- Storage: <time zone and format, for example naive datetimes in one fixed business time zone, or UTC with offsets>.
- Display: <format, for example `dd/MM HH:mm` in the browser's time zone>.
- Durations: <unit stored, format shown, for example minutes stored, `3h 20m` shown>.

## Identifiers

- <Primary key type for each table, for example integer autoincrement.>
- <Human-readable codes and their format, for example `ORD-0001`.>

## Enums

| Enum | Values | Notes |
| --- | --- | --- |
| `<EnumName>` | `<a>`, `<b>`, `<c>` | <meaning> |

## Tables

One block per table.
Mark insert-only tables; the database refuses updates and deletes on them.

### `<table>` (<owner module>, <insert-only or mutable>)

| Column | Type | Rule |
| --- | --- | --- |
| `id` | int | primary key |
| `<column>` | <type> | <null, unique, foreign key, default> |

## Table ownership

| Table | Writes | Reads |
| --- | --- | --- |
| `<table>` | `<module>` only | any |

## Rules

<Business rules that span modules, numbered so tests can cite them.>

1. <rule>

## Shared functions

Signatures are fixed in wave 0.
A stream may call these, never change them.

```python
# app/<module>/service.py  (<who makes it real, which wave>)
def <function>(s: Session, <args>) -> <ReturnType>: ...
```

## API

All routes live under `/api`.
Errors return `{"detail": "<message>"}` with 400 (bad input), 404 (not found) or 409 (rule broken).

### Shared models

```
<Model> {
  <field>: <type>
}
```

### <Area>

| Method | Path | Request | Response | Notes |
| --- | --- | --- | --- | --- |
| GET | `/<path>` | - | `<Model>[]` | <notes> |
| POST | `/<path>` | `<Model>In` | `<Model>` | <notes> |

## State machines

### <Entity>

```
<state> -> <state>   (<action>, <who may do it>)
<state> -> <state>   (<action>, <who may do it>)
```

Every transition appends a row to `<transition table>` in the same transaction.

## Roles and screens

| Role | Home | Can see | Can do |
| --- | --- | --- | --- |
| `<role>` | `/<route>` | <screens> | <actions> |
