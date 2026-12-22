# SCI for OpenTelemetry Assembly

> **About this document**
>
> This is the anonymised synthesis of one Deliberate round of the SCI for OpenTelemetry Assembly.
> **Nothing in this document is decided, agreed, or endorsed by the Assembly**, and it is not a consensus position of the Green Software Foundation or its members.
>
> This synthesis selects the strongest signals rather than reporting everything; the complete record is held by the facilitator and available if required.
> Individual responses are never published, and no synthesis identifies who said what.
> Counts describe how many responses supported a point.

## Topic 2: What Every Value Declares - Deliberate, Round 1

## Where the Group Stands

Participants engaged deeply and converged on a clear direction. Explicit provenance with always-stated inputs is wanted, but representable without per-value cardinality blowup. Build identity should be visible but distinct from the release version, and counts of work should exclude health checks and retries. Stated change events should complement rather than replace identity. Above all, a value's nature must not double as confidence, with uncertainty carried only when substantiated. Candidate C's time-anchored, identity-free comparison drew the strongest objections over co-located workloads and rollout timing, though its inclusion of node-level tools retains defenders. The proposed Candidate D synthesizes these elements and narrows the identity-less path to dedicated infrastructure. Several concrete requests, including carbon intensity type, allocation, rollout timing and downstream identity, are deferred to Topics 3 and 5. Four participants remain medium risk, chiefly over the node-level path, the absence of a designated confidence rank, and multi-tenant attribution, and none is high risk.

## How the Group Reacted

### Candidate A: Declare Everything That Moves the Number

Marks change by release or stated change event, always states input data sources, and carries an uncertainty bound only when its producer substantiates it.

**Overall rating:** 7.4/10
**Strong support:** 78% (14 of 18) rated it 7 or higher

**What worked**

- Every value states method and input-source versions, so model or dataset changes can be told apart from regressions
- The uncertainty bound is carried only when substantiated, with absence meaning unknown
- A release or a stated configuration change marks change

**What people wanted changed**

- Rebuilds without a version change go unmarked
- Every input source on every value raises cardinality and storage overhead
- The work count is too loose because it includes health checks, retries and failures

### Candidate B: Every Build Marked, Confidence From Nature

Marks any new build, adds a dedicated count to exclude non-work, states inputs unless the method version fixes them, and reads confidence from nature alone.

**Overall rating:** 6.8/10
**Strong support:** 56% (10 of 18) rated it 7 or higher

**What worked**

- Every build is marked, so base-image rebuilds and dependency updates become visible
- The dedicated count excludes health checks, retries and failures and declares inclusions and exclusions
- Each input states whether it is sensed or modeled, including that a hardware counter reports an on-chip model

**What people wanted changed**

- Nature should not serve as confidence
- Putting build identity in service.version conflicts with its existing semantics and splits baselines
- Implying inputs through the method version is uncheckable, ignores tool configuration and breaks for hourly grid intensity

### Candidate C: Changes Anchored in Time

Marks every change, releases included, by a stated change event, lets values without software identity serve comparison across one, and carries no confidence indicator.

**Overall rating:** 4.9/10
**Strong support:** 28% (5 of 18) rated it 7 or higher

**What worked**

- Time-anchored change events help place configuration and flag changes
- Node-level observers without software identity are included
- Forecast is classified as neither SCI method

**What people wanted changed**

- Mandatory change events for every release duplicate service.version and fail on discipline
- Temporal correlation on unchanged infrastructure cannot attribute node energy on shared machines
- A single timestamp cannot represent rolling or canary deployments

## Common Ground

- service.name compared within the same namespace and deployment environment
- The release carried in service.version, with stated change events as a complement for configuration and feature flag changes
- Rebuilds visible through build identity kept distinct from the release version
- Infrastructure the software ran on is visible on the value
- Input sources and versions always stated, never implied by a method version
- Provenance kept separate from confidence, with an uncertainty bound only when substantiated
- Existing metrics as the starting point for counts of work, with exclusions of non-work declared
- Nature definitions with a weakest-input rule for mixed values

## What the Group Moved Away From

- Using nature as the confidence level
- Requiring a stated change event for every release
- Crediting a release from node-only values on shared infrastructure
- Folding build identity into service.version
- Letting a method version stand in for its inputs

## Where Views Still Differ

The main remaining blockers are the treatment of node-level values without identity, contested in both directions, and whether an always-present filterable rank should accompany the substantiated bound. A smaller blocker is forecast classification. The first two are resolvable through the narrowed dedicated-infrastructure path and by framing nature as directness rather than accuracy, but they need confirmation in a rating round.

---

## What Happens Next

The next email opens Deliberate Round 2. It will carry one revised candidate, built from the feedback above, for you to rate and comment on.

Thanks again for the care you're putting into this.

The GSF team

<small>Thread ID: mvfe2cxsbn1ndwf</small>
