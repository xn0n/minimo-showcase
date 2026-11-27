# Synthetic evaluation case

The Minimo evaluation suite contains 40 prepared cases. This example illustrates how to grade file retrieval and document generation together.

## Task

An authorized attachment contains the fictional inventory below. Ask the assistant to read it and generate a short document listing the items that need restocking and the quantity to order for each.

| Item | In stock | Minimum stock |
| --- | ---: | ---: |
| Desk lamps | 2 | 5 |
| USB cables | 8 | 6 |

## Grading rubric

| Check | Pass condition |
| --- | --- |
| File retrieval | The run retrieves the authorized attachment through file search. |
| Calculation | The generated document identifies desk lamps as the sole restock item and recommends ordering 3 units. |
| Tool result | Document generation returns a readable artifact containing the result. |

Mark each check as pass or fail. A run passes the case when it satisfies all three checks.
