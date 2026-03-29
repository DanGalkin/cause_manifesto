# Temporal Personal Data Schema

> A database-agnostic meta schema for recording personal data over time.
> Designed for interoperability between apps, devices, and AI agents.

**Version:** 0.2.0
**Status:** Draft

---

## Overview

Every record in this schema is an **Entry** — a single observation, measurement, action, event, or any other data point about a person's life. The schema does not impose semantic types (action, event, condition, etc.) — that interpretation belongs to the application layer. Semantics are expressed through `tags`, `domain`, `definition_id`, and `metadata`.

---

## Entry Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string (UUID v4) | yes | Unique identifier |
| `label` | string | yes | Short human-readable name |
| `description` | string | no | Longer explanation or notes |
| `value` | any | no | Primary value: number, string, boolean, or object |
| `quantity` | Quantity | no | Structured numeric value with unit (see Quantity below) |
| `domain` | string | no | Life category: `health`, `productivity`, `finance`, `social`, `environment`, or custom |
| `tags` | string[] | no | Freeform tags for filtering, grouping, and semantic classification |
| `subject` | string | no | Who this entry is about, if different from the creator |
| `source` | Source | no | Where and how this entry was created (see Source below) |
| `temporal` | Temporal | yes | When this happened (see Temporal Model below) |
| `confidence` | number (0–1) | no | Data reliability: 1 = precise/verified, 0 = rough guess |
| `definition_id` | string | no | ID of the Definition (tracker/template) this entry belongs to |
| `related_to` | Reference[] | no | Links to other entries |
| `metadata` | object | no | Arbitrary key-value pairs for app-specific data |
| `created_at` | string (ISO 8601) | yes | When this record was created |
| `updated_at` | string (ISO 8601) | no | When this record was last modified |

---

## Temporal Model

Represents **when** something occurred. At least one of `at`, `range`, `recurring`, or `fuzzy` is required.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `at` | string (ISO 8601) | no | Precise moment: `"2026-03-27T08:30:00Z"` |
| `duration` | string (ISO 8601 duration) | no | How long it lasted: `"PT1H30M"`, `"P2D"` |
| `range` | object `{ start, end }` | no | Time window with ISO 8601 `start` and `end` |
| `recurring` | string (RRULE) | no | Recurrence pattern per RFC 5545: `"FREQ=DAILY;BYHOUR=8"` |
| `fuzzy` | string | no | Human-relative time: `"morning"`, `"after lunch"`, `"last week"` |
| `timezone` | string (IANA) | no | Timezone context: `"America/New_York"`, `"Europe/Berlin"` |

### Temporal Combinations

- **Instant**: `at` only — a single point in time
- **Duration from point**: `at` + `duration` — started at X, lasted Y
- **Range**: `range` — from start to end
- **Recurring**: `recurring` + optionally `range` (bounding window)
- **Fuzzy**: `fuzzy` + optionally `at` (as best-guess precision)

---

## Supporting Models

### Quantity

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `amount` | number | yes | Numeric value |
| `unit` | string | yes | Unit of measurement: `"mg"`, `"km"`, `"cups"`, `"minutes"` |

### Reference

A link to another entry or definition.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string (UUID) | yes | Target entry's ID |
| `rel` | string | yes | Relationship type (see below) |

**Relationship types:**

| Rel | Meaning |
|-----|---------|
| `caused_by` | This entry was caused by the referenced entry |
| `related_to` | General association |
| `part_of` | This entry is part of a larger group or routine |
| `followed_by` | The referenced entry happened after this one |
| `precedes` | This entry comes before the referenced entry in a sequence |
| `contradicts` | The referenced entry contradicts this one |
| `instance_of` | This entry is an instance of the referenced definition or template |
| `responds_to` | This entry is a response or follow-up to the referenced entry |
| `supersedes` | This entry replaces or corrects the referenced entry |

### Source

Where and how this entry originated.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `app` | string | no | Application name |
| `device` | string | no | Device identifier or type |
| `version` | string | no | App or schema version used |
| `input_method` | string | no | How the data was entered: `"manual"`, `"voice"`, `"video"`, `"sensor"`, `"import"`, or custom |

### Definition

A template or tracker that defines what should be recorded. Entries reference a Definition via `definition_id`.

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `id` | string (UUID v4) | yes | Unique identifier |
| `label` | string | yes | Human-readable name: `"Daily Mood"`, `"Weight Log"`, `"Study Time"` |
| `description` | string | no | What this tracker is for |
| `domain` | string | no | Life category |
| `tags` | string[] | no | Freeform tags |
| `schedule` | string (RRULE) | no | Expected tracking frequency: `"FREQ=DAILY;BYHOUR=21"` |
| `fields` | object | no | Schema hint for expected fields and value constraints |
| `created_at` | string (ISO 8601) | yes | When this definition was created |

---

## Examples

### 1. Took Medication (precise time, with quantity)

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "label": "Took ibuprofen",
  "domain": "health",
  "tags": ["medication", "pain-relief", "action"],
  "temporal": {
    "at": "2026-03-27T08:30:00Z",
    "timezone": "America/New_York"
  },
  "quantity": {
    "amount": 400,
    "unit": "mg"
  },
  "source": {
    "app": "MedTracker",
    "device": "phone",
    "input_method": "manual"
  },
  "created_at": "2026-03-27T08:31:00Z"
}
```

### 2. Woke Up (fuzzy time)

```json
{
  "id": "b2c3d4e5-f6a7-8901-bcde-f12345678901",
  "label": "Woke up",
  "domain": "health",
  "tags": ["sleep", "event"],
  "temporal": {
    "fuzzy": "early morning",
    "at": "2026-03-27T05:45:00Z",
    "timezone": "America/New_York"
  },
  "confidence": 0.9,
  "metadata": {
    "trigger": "alarm",
    "severity": 3
  },
  "created_at": "2026-03-27T06:00:00Z"
}
```

### 3. Mood Rating (voice input, linked to tracker)

```json
{
  "id": "c3d4e5f6-a7b8-9012-cdef-123456789012",
  "label": "Mood check-in",
  "domain": "health",
  "tags": ["mental-health", "mood"],
  "value": 6,
  "temporal": {
    "at": "2026-03-27T14:00:00Z",
    "timezone": "Europe/Berlin"
  },
  "subject": "client-uuid-456",
  "confidence": 0.7,
  "definition_id": "def-daily-mood-001",
  "source": {
    "app": "Cause",
    "device": "phone",
    "input_method": "voice"
  },
  "related_to": [
    { "id": "def-daily-mood-001", "rel": "instance_of" }
  ],
  "created_at": "2026-03-27T14:05:00Z"
}
```

### 4. Weight Measurement (sensor data)

```json
{
  "id": "d4e5f6a7-b8c9-0123-defa-234567890123",
  "label": "Morning weight",
  "domain": "health",
  "tags": ["body", "measurement"],
  "quantity": {
    "amount": 82.5,
    "unit": "kg"
  },
  "temporal": {
    "at": "2026-03-27T07:15:00Z"
  },
  "confidence": 0.95,
  "definition_id": "def-weight-log-001",
  "source": {
    "app": "SmartScale",
    "device": "scale",
    "input_method": "sensor"
  },
  "created_at": "2026-03-27T07:15:05Z"
}
```

---

## Design Principles

1. **DB-agnostic** — No storage assumptions. Works with SQL, NoSQL, flat files, or in-memory.
2. **LLM-readable** — Markdown tables and JSON examples are easy for AI agents to parse and generate.
3. **Minimal required fields** — Only `id`, `label`, `temporal`, and `created_at` are mandatory.
4. **Extensible** — Use `metadata` for app-specific fields without breaking the schema. Use `tags` and `domain` for flexible categorization.
5. **Temporal-first** — Every entry has a temporal anchor. The flexible model supports everything from precise timestamps to vague "last week" references.
6. **Type-free** — The schema does not impose semantic types. Applications classify entries through `tags`, `domain`, and `definition_id`.
7. **Subject-aware** — Entries can describe any person, not just the creator, supporting expert-client and researcher-participant relationships.
