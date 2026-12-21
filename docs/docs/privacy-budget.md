# Privacy Budget Management

Differential privacy relies on the concept of a "privacy budget," typically denoted by the Greek letter epsilon ($\epsilon$). This budget represents the maximum cumulative privacy loss that an organization is willing to tolerate for a given dataset. It is measured per document: a person who appears in many documents loses up to epsilon times that number.

## The Core Concept: Epsilon ($\epsilon$)

In Philter Diffuse, $\epsilon$ is a measure of the information leak allowed for each query. 

*   **Calculation**: For the Discrete Laplace mechanism used here, epsilon for a single query is calculated as:
    $$\epsilon = \frac{\Delta f}{\text{scale}}$$
    Where $\Delta f$ is the **sensitivity** and **scale** is the noise parameter provided by the user via `--scale`. One document adds at most one to each PII type's count, but it can add to every type at once, so the sensitivity of a query is the number of PII types in `--pii-types`. The charge depends on that list, not on which types the data holds. OpenDP computes epsilon from it.
*   **Default**: With the default scale of `2.0`, a query releasing 4 PII types consumes $\epsilon = 4/2 = 2.0$. To spend less per query, raise `--scale`: epsilon falls in proportion.

### Why do we need a budget?
Every time a privatized query is released, a small amount of information about the underlying data is leaked. If an attacker can query the same dataset multiple times with different noise, they could potentially average out the noise to reconstruct the original values. A privacy budget places a hard limit on this cumulative leakage.

## Persistent Tracking

Philter Diffuse automatically tracks the cumulative epsilon spent for each unique data source (a MongoDB collection, a JSON file, or a Philter deployment read through its API). This tracking is **persistent**, meaning it survives between different executions of the tool.

*   **MongoDB Mode**: The spent budget is stored in a collection named `privacy_metadata` within the same database as the data.
*   **JSON Mode**: The spent budget is stored in the budget file, under the `--source` name. A renamed or copied input file keeps its budget, and a new `--source` name starts a new one, so use one name per dataset.
*   **Philter API Mode** (`--philter-url`): The spent budget is stored in the budget file, under a key naming the Philter URL, such as `pii_count_aggregates@https://localhost:8080`. Nothing is written to Philter or its database. The budget is kept per context and UTC day, as described below. If Philter reports that count recording is off, no budget is spent. Moving from `--mongo-uri --aggregates` to `--philter-url` starts a new budget entry: the epsilon already spent is recorded in MongoDB's `privacy_metadata` collection (under the `pii_counts` collection name), not in the budget file. When you move, copy the spent epsilon to the new entry so earlier releases still count against the ceiling.

The budget file is `~/.philter-diffuse/privacy_budget.json`, so it does not depend on the working directory. To keep it elsewhere, such as on storage shared by several machines, set `--budget-file` or the `PHILTER_DIFFUSE_BUDGET_FILE` environment variable, and use the same file for every run against a source. A budget file that cannot be read stops the run rather than starting again from zero, so back it up.

The budget is charged before any noise is sampled, as one step with the ceiling check, so runs at the same time cannot each spend the same balance. On Windows, concurrent runs against one budget file are not serialized: run them one at a time.

## Per-Day Budget with Philter's API

Philter records the counts of each redaction under one UTC day, so a document is in the counts of only the releases whose window includes its day. Releases over separate days do not add up for any one document (parallel composition). The budget for a Philter deployment is therefore kept per day:

*   A release gives `--from` and `--to`, which are required with `--philter-url`, and its epsilon is charged to every day from one to the other, both inclusive.
*   `--budget-ceiling` applies to each day. A release is refused when any day in its window would pass it, and the error names that day and the epsilon it has spent.
*   Releases over separate windows each have the full ceiling, so a report per month keeps working. Windows may overlap: the days they share are charged by both.
*   What a day has been charged bounds the privacy loss of every document recorded on it.

Philter also records each redaction under one context, so the budget is kept per context as well:

*   A release with `--context NAME` is charged to the days in its window for that context only, and `--budget-ceiling` applies to each context and day. Releases for separate contexts read separate redactions, so they don't share a budget.
*   The bound is per redaction, not per source document. If the same text is redacted in more than one context, or on more than one day, each redaction is counted separately, so its privacy loss can reach `--budget-ceiling` once for each context and day it was redacted in. Account for this when one pipeline sends the same documents through several contexts.
*   A release without `--context` reads every context, so it is charged to all of them. It is refused when the busiest context on any day in its window would pass the ceiling, and the error names that context if it has spent more than the others.
*   The name is trimmed as Philter trims it, and a blank `--context` is refused: Philter reads a blank name as every context.
*   Without Philter's `ADMIN_CROSS_USER_ACCESS_ENABLED`, `--context NAME` reads only the API key's user's contexts of that name, but the release is charged to the name for every user. That overcharges other users' contexts of the same name, and never undercharges.
*   If Philter returns counts for another context than the one named, the run stops before anything is charged.

This relies on a redaction's context never changing once it is counted. Philter's contexts can't be renamed, and counts stay under the context name used at redaction time.

The budget file keeps the window, epsilon, and context of each release under the deployment's entry, with an amount spent on every day:

```json
{
  "pii_count_aggregates@https://localhost:8080": {
    "spent_on_every_day": 0.0,
    "releases": [
      {"from": "2026-09-01", "to": "2026-09-30", "epsilon": 1.5},
      {"from": "2026-09-01", "to": "2026-09-30", "epsilon": 1.5, "context": "claims-intake"}
    ]
  }
}
```

A release with no `context` was charged to every context. That includes releases charged before the budget was kept per context, so upgrading gives no context more budget than it had before. An entry written by version `0.1.0` holds one total. It is read as already spent on every day, for the same reason.

## The Budget Ceiling

The `--budget-ceiling` parameter (default: `10.0`) defines the maximum allowed cumulative epsilon. 

### What happens when the ceiling is reached?
If a requested query would cause the total spent epsilon to exceed the ceiling, Philter Diffuse refuses it:

1.  **Error**: The run exits with code `1`, and standard error gives the cost of the release and the amount already spent. With `--philter-url`, it names the day that would pass the ceiling.
2.  **No Output**: No counts are released. Any existing `--output` file is left unchanged, and no report is printed.
3.  **No Budget Consumption**: Nothing is deducted from the remaining budget.

## Checking the Budget

`--budget-status` prints what each source in the budget file has spent and has left against `--budget-ceiling`, and exits. Add `--budget-file` to read another budget file, or `--mongo-uri` to read MongoDB's `privacy_metadata` collection instead. It reads no counts, makes no request to Philter, needs no `--pii-types` or `--output`, and changes nothing.

```bash
python main.py --budget-status
```

```text
Privacy budget in /home/user/.philter-diffuse/privacy_budget.json, against a ceiling of 10:
claims-2026: spent 5, remaining 5
pii_count_aggregates@https://localhost:8080, per UTC day:
  2026-09-01 to 2026-09-14: spent 1.5, remaining 8.5
  2026-09-15 to 2026-09-30: spent 3, remaining 7
  2026-10-01 to 2026-10-15: spent 1.5, remaining 8.5
  every other day: spent 0, remaining 10
```

A Philter deployment's budget is kept per day, so it is listed by runs of days that have spent the same, and `every other day` covers the rest. Once a release has named a context, each such context is listed on its own, and `every other context` covers the contexts no release has named:

```text
pii_count_aggregates@https://localhost:8080, per UTC day:
  context "claims-intake":
    2026-09-01 to 2026-09-30: spent 3, remaining 7
    every other day: spent 0, remaining 10
  every other context:
    2026-09-01 to 2026-09-30: spent 1.5, remaining 8.5
    every other day: spent 0, remaining 10
```

The ceiling is not stored with the budget, so pass the `--budget-ceiling` your releases use.

The audit report of each release also gives the budget spent and remaining after it. With `--philter-url`, these are for the day from `--from` to `--to` that has spent the most, which the report names, with its context when that context has a release of its own.

### Warning before the ceiling

A release that leaves its source past 80% of `--budget-ceiling` prints a warning on standard error. With `--philter-url`, it names the day:

```text
WARNING: 2026-09-15 has spent 8.5 of its budget ceiling of 10 at pii_count_aggregates@https://localhost:8080, past the warning share of 80%.
```

Every release that ends past the share warns, not only the first. Set another share, from 0 to 1, with `--budget-warning-share`. A share of `1` never warns, since a release cannot pass the ceiling.

## Release Log

Each release adds one entry to a release log next to the budget:

*   **Budget file**: `privacy_budget.releases.jsonl`, in the same directory as the budget file. It takes the budget file's name, with `.releases.jsonl` in place of its extension, and holds one JSON object per line. A new log gets the budget file's permissions.
*   **MongoDB**: the `privacy_releases` collection, next to `privacy_metadata`.

```json
{"time": "2026-09-30T18:04:11Z", "source": "pii_count_aggregates@https://localhost:8080", "epsilon": 1.5, "scale": 2.0, "pii_types": ["ssn", "email-address", "phone-number"], "from": "2026-09-01", "to": "2026-09-30"}
```

An entry gives the time of the release in UTC, the source, the epsilon charged, the scale, the declared types, and with `--philter-url` the window and any `--context`. It holds no counts, raw or private.

The entry is written right after the charge, under the same lock, so concurrent runs cannot lose each other's entries, and a refused release adds none. The log file is replaced in one step, like the budget file, so a crash leaves it as it was. If a run stops between the charge and its entry, the release is charged but not logged, and nothing is released. On Windows, concurrent runs against one budget file are not serialized, so run them one at a time.

The log is a record of what was released, not the budget: Philter Diffuse never reads it to decide what a release may spend. Resetting a budget does not remove that source's entries.

## Interpreting Protection Strength

To assist non-technical auditors, Philter Diffuse provides a qualitative interpretation of the privacy loss of each query (not the cumulative total, which the report gives as the budget spent):

| Query Epsilon ($\epsilon$) | Protection Strength | Description |
| :--- | :--- | :--- |
| $\epsilon \leq 0.1$ | **EXTREME** | Highest level of protection; suitable for extremely sensitive data. |
| $0.1 < \epsilon \leq 1.0$ | **HIGH** | Strong protection; standard for most production use cases. |
| $1.0 < \epsilon \leq 5.0$ | **MODERATE** | Balanced protection and utility. |
| $\epsilon > 5.0$ | **LOW** | Useful for testing or less sensitive data; more can be inferred about any one document. |

## Managing the Budget

### Resetting the Budget
For JSON and MongoDB sources, the budget covers every document in a source, and it does not renew. Resetting it is sound only when later releases leave out every document an earlier release covered. A release of new data that still includes the old data adds to the privacy loss of the old documents, so resetting the budget before it removes the protection the ceiling provides.

*   **Philter API**: The budget is kept per context and day, so a release over new days, or for a context no release has read, needs no reset: those have the full ceiling. Removing the entry clears every day at once, which is sound only if later releases leave out every day an earlier release covered. Philter Diffuse does not check this.
*   **JSON**: A dataset with no documents in common with an earlier one needs no reset: give it a new `--source` name.

The bound stays per document, so a person who appears in documents on both sides of a reset is exposed to both sets of releases.

To reset the budget:
*   **MongoDB**: Delete the document for that collection in the `privacy_metadata` collection.
*   **JSON or Philter API**: Edit the budget file and remove the entry for your `--source` name or Philter URL, or delete the file entirely.

### Adjusting the Ceiling
You can increase the ceiling by passing a higher value to the `--budget-ceiling` flag during execution. However, this should only be done after careful consideration of the privacy implications.
