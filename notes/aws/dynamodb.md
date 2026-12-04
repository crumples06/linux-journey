# AWS DynamoDB

Fully managed NoSQL database; single-digit millisecond responses at scale. Source: week 25.

## Terms
| Term | Meaning |
|---|---|
| Table | Collection of items; no fixed schema beyond the key |
| Item | One record; items in a table can have different attributes |
| Attribute | Name/value pair (string, number, list, map, bool, binary) |
| Partition key | Required; hashed to choose the partition |
| Sort key | Optional; orders items sharing a partition key |
| Primary key | Partition key alone, or partition + sort (composite) |

"Key" has two meanings: every attribute name is a key in the item's dictionary; the partition and sort keys are the two attributes chosen as the item's identity.
With a composite key the partition key may repeat; the **pair** must be unique.

## Storage
- Items with the same partition key sit together, sorted by sort key.
- Replicated 3 times across 3 Availability Zones; a write is acknowledged once 2 of 3 have it.
- Partitions split automatically.
- A **hot partition** can throttle even when the table has spare capacity.

## Reading
| Operation | Behaviour |
|---|---|
| `GetItem` | One item; needs the full primary key |
| `Query` | All items under a partition key, sorted; narrow with e.g. `begins_with(OrderDate, "2026-03")` |
| `Scan` | Reads the whole table; slow and costly when large |

Responses are capped at 1 MB; continue with `LastEvaluatedKey`.
