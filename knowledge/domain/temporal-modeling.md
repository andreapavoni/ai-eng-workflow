# Temporal modeling

## Applicability

Use explicit temporal models when behavior depends on time, deadlines, accrued quantities, scheduling, or historical and future state. Examples include financial commitments, reservations, resource accrual, and simulations. A simple timestamp on a record may suffice when elapsed time has no behavioral consequences.

## Time and authority

Identify the meaning of each instant and interval: effective business time, observation time, recording time, elapsed duration, or a scheduled time. Define the authoritative clock or supplied temporal input, the ordering and inclusivity of boundaries, and the relationship between business time and system time.

Use explicit time inputs in time-dependent domain decisions where practical. Define calendar, time-zone, and recurrence semantics when wall-clock schedules matter; elapsed durations and calendar periods need not mean the same thing.

Choose numeric representation, units, precision, and rounding according to domain requirements. Preserve accrued quantities through changes to rates or parameters: when a rate change applies prospectively, account for the preceding interval under its original rate. Avoid silently recalculating historical work at the new rate.

## Derived state and transitions

Distinguish recorded facts, state derived for an instant, and scheduled work that may trigger future effects. If continuous state can be computed reliably from authoritative anchors and elapsed time, materialize changes at meaningful boundaries rather than persisting every insignificant intermediate value.

A scheduled transition is a candidate for evaluation, not proof that its effects occurred. Revalidate it against relevant current facts and identity; account for cancellation, supersession, early evaluation, duplicate delivery, and failure. Keep the scheduling mechanism separate from the rules that decide the outcome when this clarifies ownership.

Define whether and when temporal advancement commits effects relative to a new command. A current-state query should not silently publish domain effects; if advancement is required, model that operation explicitly. Consider event-driven evaluation, periodic sampling, or explicit advancement according to the real timing and observation requirements. No single scheduling strategy suits every domain.

## Verification

Use a controllable clock or explicit instants to exercise boundaries, ordering, simultaneous transitions, delays, and rate changes. When the contract intends deterministic advancement independent of step size, compare a direct advance with subdivided advances over the same interval and inputs. Verify resulting state, effective instants, recorded effects, and ordering. If the model intentionally depends on discrete time steps, document that assumption rather than asserting subdivision invariance.

Test reconstruction and recovery of temporal state where applicable. Distinguish authoritative cursor or execution metadata from rebuildable schedules and projections. For hypothetical futures, see [simulation and forecasting](../testing/simulation.md).
