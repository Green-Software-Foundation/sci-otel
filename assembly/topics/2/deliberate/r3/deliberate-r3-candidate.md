# Candidate E: Declared Changes, Open to Shared Infrastructure

Admits identity-less values from shared infrastructure when declared, lets counts declare inclusions, states SCI method separately, and accepts validated or vendor-stated uncertainty bounds.

## How It Works

A difference is credited to the software only when everything else that could move the number is declared beside it, and nothing unsubstantiated is claimed. Matching declarations make a comparison fair, not proof of cause; run-to-run variation remains. Take a checkout service, named in `service.name`, compared before and after release 2.4 in `service.version`. Each value shows its build, the hardware, kernel and region it ran on, and its count: completed orders, declaring health checks excluded and retries counted once the order completes. Energy from a power model is estimated; estimated describes how directly it was observed, not how accurate it is. If all else matches, lower energy per order is attributable to the release. A rebuild within 2.4 does not reset the baseline, but a reading spanning it credits release and rebuild together. An infrastructure difference blocks the reading unless a stated change event records it.

## What Every Value Declares

| Decision | Answer |
|---|---|
| **Sameness: what identifies the software?** | `service.name`, compared within the same namespace and deployment environment. [When the producer can obtain the software's identity; fixed for the software] |
| **Sameness: what marks the change?** | A release in `service.version` as the team assigns it, or a stated change event for configuration or flag changes; its build is shown alongside. [When the producer knows the release or change; changes with each release or stated change] |
| **Sameness: is the infrastructure it ran on shown?** | Yes: hardware type and model, architecture, accelerators, operating system, kernel and runtime versions, and region. [When visible to the producer; can differ between values] |
| **Sameness: what if the software's identity is unavailable?** | Yes, stating what the observer saw, any partial identity held, whether it is shared or dedicated and who says so, plus a stated change event. [When the software's identity is unavailable; can differ between values] |
| **Functional unit: where does the count of work come from, and how is its kind declared?** | Existing metrics that count work; a dedicated count only where none counts the chosen work as declared. Kind goes in the count's unit and an attribute stating whether health checks, retries and failures are included. [Every value; fixed for the software] |
| **Provenance: what do measured, calculated, estimated and forecast mean?** | Measured: read from a meter or hardware counter, even one reporting an on-chip model; SCI measurement. Calculated: a fixed formula over measured inputs and factors published for that period; SCI measurement. Estimated: a model or borrowed value replaces an unobserved input, including a share of a wider reading; SCI measurement for a real period, calculation for a modeled unit. Forecast: future period; neither. Mixed inputs take the latest nature listed. [Every value; can differ between values] |
| **Provenance: what does a value state about how it was produced?** | The SCI method, method name, version and output-changing settings; always each input's source, version, coverage and whether sensed or modeled, directly or by immutable reference. [Every value; changes with the producer] |
| **Provenance: is there a confidence indicator?** | Yes: an uncertainty bound naming its origin: meter specification, vendor statement or validation against reference measurement; informational; absence implies nothing. [When the producer substantiates it; can differ between values] |

## Trade-offs

**Gains:** Producers whose node-level observers see shared infrastructure can contribute labeled values instead of being shut out, and teams that count health checks and retries as work can keep busy-period efficiency visible. Readers see the SCI method apart from nature, and producers with validated models or vendor specifications can report a bound with its origin.

**Gives up:** Engineers comparing releases must check sharing status, count inclusions and builds themselves, because values a stricter rule would exclude are admitted with labels, and Topic 3 inherits more varied values to join to counts of work. Automated consumers may meet vendor-stated bounds, which are less independent than bounds validated against reference measurement.

## Where This Came From

Many participants relied on node agents that carry no software identity, and many warned that request counts include health checks, retries and failures. Participants divided on confidence, some wanting a stated level and others warning that no producer can calibrate one today, and this candidate carries a bound only with its stated origin, as information rather than a requirement.
