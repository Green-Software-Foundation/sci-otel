# SCI for OpenTelemetry Assembly

> **About this document**
>
> This is the anonymised synthesis of one Deliberate round of the SCI for OpenTelemetry Assembly.
> **Nothing in this document is decided, agreed, or endorsed by the Assembly**, and it is not a consensus position of the Green Software Foundation or its members.
>
> This synthesis selects the strongest signals rather than reporting everything; the complete record is held by the facilitator and available if required.
> Individual responses are never published, and no synthesis identifies who said what.
> Counts describe how many responses supported a point.

## Topic 2: What Every Value Declares (Deliberate, Round 2)

Deliberate round 2 on **What Every Value Declares** (Topic 2) is closed. Thank you to everyone who read, rated and commented on the candidates.

Nothing is being asked of you in this email. It is here so you can see where the group has landed.

---

## Where the Group Stands

Candidate D, a merger of Round 1's two strongest candidates, lifted the average to 7.80 and the floor from 3 to 5, with no stated blocking objections and several participants explicitly noting their earlier concerns were met. The remaining feedback is detailed and technical. The SCI-method mapping for estimated values needed correcting. The self-attested dedicated-infrastructure rule for identity-less values was criticized as unverifiable and as excluding shared nodes. Participants also asked for kernel, runtime and sensor detail, for counts that declare rather than fix their inclusions, for named origins of the uncertainty bound, and for immutable references. The proposed Candidate E keeps D's widely valued core: release plus build, nature as directness, substantiated bounds and declared method settings. It changes only the contested answers, and it defers attribute naming, allocation rules, rollout handling and sampling windows to OpenTelemetry review and later Topics with explanation. Risk is concentrated in three participants who hold positions only partly met, none of them at high risk. One wants all behavior counted and semantic versioning enforced, one wants rebuilds to stop comparisons, and one has sensor-fidelity concerns. Overall DECIDE risk is low, though a confirming round on Candidate E is advisable before a veto vote.

## How the Group Reacted

### Candidate D: Declared Changes, Backed Claims Only

Marks releases and shows each build, excludes health checks and retries from counts, admits identity-less values only on dedicated infrastructure, bounds uncertainty only when substantiated.

**Overall rating:** 7.8/10
**Strong support:** 80% (12 of 15) rated it 7 or higher

**What worked**

- Release marking with build identity shown alongside, so rebuilds are visible without splitting the release baseline
- Nature defined as how directly a value was observed rather than how accurate it is
- Uncertainty bounds carried only when substantiated, with their origin

**What people wanted changed**

- Stop labeling estimated values as SCI calculation, and declare the SCI method separately from nature
- Replace the unverifiable 'no other workload' rule so shared infrastructure is not excluded outright
- Name, or point to, the attribute carrying build identity

## Common Ground

- A release marker in service.version or a stated change event, with build identity shown alongside so rebuilds are visible without splitting the release baseline
- Nature describes how directly a value was observed, not how accurate it is
- An uncertainty bound only when substantiated, carried with its origin, and its absence implies nothing
- Method name, version and output-changing settings declared, with each input's source and whether it was sensed or modeled, stated directly or by published reference
- A share split from a wider reading is estimated
- Existing metrics are reused for counts of work, and the kind of work and its inclusions and exclusions are declared
- Infrastructure the software ran on is visible, because hardware and software act as a pair

## What the Group Moved Away From

- Claiming a confidence level a producer cannot substantiate
- Treating nature as a statement of accuracy
- Letting a rebuild or infrastructure change pass invisibly as the release's effect
- Requirements that block adoption wherever complete visibility is impossible

## Where Views Still Differ

No participant states a blocking objection. The likeliest sources of objection are three. A participant wants health checks and retries counted and semantic versioning enforced; the first is now permitted but not mandated, and the second conflicts with settled scope and with another participant's view. A participant wants rebuilds to stop comparisons and the build attribute named; the first is partially addressed and the second deferred. A participant has sensor-fidelity and variance concerns that are partly deferred to Topic 3. All are resolvable or deferrable with explanation.
