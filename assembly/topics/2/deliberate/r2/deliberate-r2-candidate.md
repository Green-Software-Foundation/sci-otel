# Candidate D: Declared Changes, Backed Claims Only

Marks releases and shows each build, excludes health checks and retries from counts, admits identity-less values only on dedicated infrastructure, bounds uncertainty only when substantiated.

## How It Works

A difference is credited to the software only when everything else that could move the number is declared beside it, and nothing a producer cannot back up is claimed. Take a checkout service compared before and after release 2.4, named in `service.name` with the release in `service.version`. Each value also shows its build, so a base-image rebuild is visible without splitting the baseline. It shows the hardware and region it ran on, since software and hardware act as a pair. Its count is completed orders, excluding health checks and retries. Energy from a power model is estimated, naming the model, its settings and carbon intensity source; estimated describes how directly it was observed, not how accurate it is. If everything matches on both sides, a fall in energy per order is the release's effect. A region move the release itself declares counts as its effect; an undeclared one blocks the reading.

## What Every Value Declares

| Decision | Answer |
|---|---|
| **Sameness: what identifies the software?** | `service.name`, compared within the same namespace and deployment environment. [When the producer can obtain the software's identity; fixed for the software] |
| **Sameness: what marks the change?** | A release, carried in `service.version` and never reused, or a stated change event for configuration or flag changes; each build's identity is shown alongside. [When the producer can obtain the software's identity; changes with each release or stated change] |
| **Sameness: is the infrastructure it ran on shown?** | Yes: hardware type and model, architecture, accelerators used, operating system and region it ran on. [Every value; can differ between values] |
| **Sameness: what if the software's identity is unavailable?** | Yes, only on infrastructure stated to run no other workload, with a stated change event between periods; it states what the observer saw, identity absent. [When the software's identity is unavailable; can differ between values] |
| **Functional unit: where does the count of work come from, and how is its kind declared?** | Existing metrics that count work; a dedicated count only where none separates the chosen work from health checks, retries or failures. Kind is declared in the count's unit and an attribute stating inclusions and exclusions. [Every value; fixed for the software] |
| **Provenance: what do measured, calculated, estimated and forecast mean?** | Measured: read from a meter or hardware energy counter for the boundary it covers; SCI measurement. Calculated: a fixed formula over measured inputs and factors published for that system and period; SCI measurement. Estimated: a model, assumption or borrowed value stands in for an unobserved input, including any share split from a wider reading; SCI calculation. Forecast: predicts a future period; neither. Mixed inputs give the latest nature listed. [Every value; can differ between values] |
| **Provenance: what does a value state about how it was produced?** | Method name, version and output-changing settings; always each input's source, version and whether sensed or modeled, stated directly or by versioned published reference. [Every value; changes with the producer] |
| **Provenance: is there a confidence indicator?** | Yes: an uncertainty bound and its origin, only when backed by meter specification, published range or validation; absence implies nothing. [When the producer substantiates it; can differ between values] |

## Trade-offs

**Gains:** Engineers comparing releases see rebuilds without losing their release baseline and get counts free of health checks and retries, while producers can point to a published list of inputs instead of repeating each one on every value. Producers with node-level observers keep a path on dedicated infrastructure, and no producer must claim confidence it cannot back up.

**Gives up:** Producers whose node-level observers see shared infrastructure cannot serve release comparisons until they obtain the software's identity, and some teams must add a dedicated count that Topic 3 must then join to energy. Automated consumers get no confidence level on most values beyond nature, which describes how directly a value was observed rather than how accurate it is.

## Where This Came From

Many participants identified versions by build or image digest and warned that request counts include health checks, retries and failures, while many relied on node agents that carry no software identity. Participants divided on confidence, some wanting a stated level and others warning that no producer can calibrate one today, and this candidate states an uncertainty bound only where a producer can back it up.
