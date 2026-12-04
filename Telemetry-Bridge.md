# Telemetry Bridge

**When can an operations team sign off an interrupted migration?**

For this independent, AI-assisted project, I modelled a problem from water operations using synthetic data. A team has to restart an import of historical sensor readings. Even if the final count looks right, one unexpected reading could mask one missing reading.

## The sign-off decision

I set two conditions for completion. Every expected reading must be present with its original content, and every stored reading must belong to the source set. Replaying an identical reading should leave one copy. If the same identifier arrives with a different value, the original should survive and the conflict should be visible for review.

## What the evidence shows

| Check | Recorded result |
| --- | --- |
| Replay and reconciliation, 2 November 2026 | Two local passes over the same 10,000 distinct readings produced 10,000 stored records and 10,000 duplicate outcomes. Comparing all identifiers and their contents found **0 missing, 0 extra and 0 changed**. |
| Local failure drill, 2 November | An injected outage, an invalid reading and a conflicting reading exercised recovery. Two records reached the failed-work queue for investigation. The original value survived the conflict. |
| Follow-up verification, 16 November | A read-only view made pending and failed work visible. The update passed 46 local tests on Windows. Hosted checks also passed for local behaviour, simulated AWS interactions and infrastructure templates. |

## What this would mean in practice

A migration lead could use the comparison and the list of unresolved failures to decide whether to sign off or investigate a specific reading. Keeping each reading individually inspectable makes that investigation straightforward, but creates many small storage requests as volume grows. Before recommending the design for a larger archive, I would compare individual and batched writes on cost per million readings, reconciliation time and the effort to trace a single bad reading.

The replay and failure drills ran locally. AWS deployment, live service behaviour and operating cost remain unverified. To establish whether this approach saves staff time, I would measure how long operators spend investigating discrepancies under their existing process and in a pilot.
