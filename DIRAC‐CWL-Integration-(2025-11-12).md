CTAO: *mexanick, loxeris, natthan-pigoux*

LHCb: *aldbr, acquadigiorgio*

## Roadmap

![](https://codimd.web.cern.ch/uploads/upload_190b20d13cb4b3543a96af631ca1967d.png)

## Organization

Scrum approach following CTAO calendar:
- 2-week sprints
- 1 meeting/week
- 1 Product Owner per community (CTAO and LHCb for now)
- 1 Scrum Master
- Developers

## Sprints

https://github.com/aldbr/dirac-cwl-proto/issues

**Estimated Velocity based on Sprint1 (by aldbr):**
- 8 issues closed
- 17 Story Points

**Expected Velocity for Sprint2 (by the team):**
- 24 Story Points
> Of course it's a very rough estimate

---
> [Planning Poker](https://en.wikipedia.org/wiki/Planning_poker)
> Story points values (based on Fibo)
> 1 pt: Trivial, 1 day, very clear (small bug fix, config change)
> 2 pts: Small, 2-3 days, well understood (small feature, clear requirements)
> 3 pts: Medium, 3-5 days, some unknowns (moderate feature)
> 5 pts: Large, 5-8 days, significant complexity (major feature, integration)
> 8 pts: Very large, 1-2 weeks, many unknowns (should probably be split)
> 13+ pts: TOO BIG - must split!

### November 24th (IN PROGRESS): 

#### Target
- Prototype is functional enough to start involving real workload
- CTAO can submit CWL workflows with input/output data using the RUCIO FC as jobs

#### Availability

- [name=aldbr] 50%
- [name=mexanick] 10% (will mostly review PRs)
- [name=natthan-pigoux]
- [name=arrabito]
- [name=loxeris]
- [name=stellatsuu]
- [name=acquadigiorgio] 50-60%
- [name=ryuwd]

#### Sprint backlog: https://github.com/aldbr/dirac-cwl-proto/milestone/1

- **In Progress**

  - [name=natthan-pigoux] [Dealing with apptainer images hosted on CVMFS](https://github.com/aldbr/dirac-cwl-proto/issues/28)
      - 12/11/25: ==In Progress== `5` -> `3`
      - PR targeting `cwltool`: https://github.com/common-workflow-language/cwltool/pull/2166
      - [name=mr-c] squashed commits but did not comment on the tests.

  - [name=loxeris] [Input/Output Sandbox/Data Management](https://github.com/aldbr/dirac-cwl-proto/issues/25) & [Review DataCatalogInterface method names and signatures](https://github.com/aldbr/dirac-cwl-proto/issues/37)
      - 12/11/25: ==In Progress==
      - Split into 2 tasks: `Getting input data`, and `Storing output data` - `3` -> `2` each.
      - Add `mexanick` as a reviewer

  - [name=stellatsuu] [Resource requirements validation](https://github.com/aldbr/dirac-cwl-proto/issues/27)
      - 12/11/25: ==In Progress== `3`
      - [name=stellatsuu] has started to work on `cwl_utils` to integrate the validation of `max/min`. Is there any PR?

  - [name=stellatsuu] [Hints processed serverside](https://github.com/aldbr/dirac-cwl-proto/issues/31)
      - 05/11/25: ==In Progress== `3`

- **Others**

  - [name=aldbr] [DIRAC integration: Use the new JobWrapper](https://github.com/aldbr/dirac-cwl-proto/issues/44)
      - 05/11/25: On hold `5`
      - Split into 2 tasks: generation of the package`2`, DIRAC integration `3`

  - [name=acquadigiorgio] [Execution Hooks commands](https://github.com/aldbr/dirac-cwl-proto/issues/16)
      - 05/11/25: On hold `5`

  - [name=ryuwd] [Integrate LHCb Workflows](https://github.com/aldbr/dirac-cwl-proto/issues/29)
      - 12/11/25: On hold `2`
      - [name=ryuwd] have had higher priority tasks to handle so far, but will start with a simulation production (yaml files)
      - Task is too vague, will create another smaller one dedicated to the simulation production.

  - [name=loxeris] Unit Tests for JDL generation
      - 12/11/25: Not started `2`

---

### November 10th (DONE):

#### Target
- Prototype is functional enough to start involving real workload
- CTAO can submit CWL workflows with input/output data using the RUCIO FC as jobs

#### Sprint Review: https://github.com/aldbr/dirac-cwl-proto/milestone/1

- **DONE**

  - [name=mexanick] [Semantics](https://github.com/aldbr/dirac-cwl-proto/issues/20)
      - 22/10/25: **DONE** `8`
  - [name=mexanick] [Streamling the unit tests](https://github.com/aldbr/dirac-cwl-proto/issues/45)
      - 05/11/25: **DONE** `2`
  - [name=stellatsuu] [Streamline Transformation CLI](https://github.com/aldbr/dirac-cwl-proto/issues/30)
      - 22/10/25: **DONE** `1`
  - [name=loxeris] [Check post-process returned value for job success](https://github.com/aldbr/dirac-cwl-proto/pull/34)
      - 22/10/25: **DONE** `1`
  - [name=loxeris] [Add DIRAC as a dependency](https://github.com/aldbr/dirac-cwl-proto/pull/46) *Unplanned*
      - 29/10/25: **DONE** `1`
  - [name=acquadigiorgio] [Use the parallel option](https://github.com/aldbr/dirac-cwl-proto/issues/43)
      - 06/11/25: **DONE** `2`
  - [name=arrabito] [Moving JDL builder (from CWL) to the prototype](https://github.com/aldbr/dirac-cwl-proto/issues/26)
      - 07/11/25: **DONE** `5` 

**Actionable Results from the Retrospective**
- **Action:** Better define `DONE` criteria (what should be included into the PR, and how to make sure we are not introducing too much technical debt)
  - Owner: aldbr, arrabito, mexanick, ryuwd
  - By when: Sprint2
- **Action:** Avoid defining dependent tasks
  - Owner: aldbr, arrabito, mexanick, ryuwd
  - By when: Sprint2
- **Action:** Define estimates and velocity based on Sprint1's results
  - Owner: aldbr
  - By when: Sprint2 
- **Action:** Better define the scrum roles
  - Owner: aldbr
  - By when: Sprint3

---

### Backlog


  - [name=X] [Follow diracx structure](https://github.com/aldbr/dirac-cwl-proto/issues/24)
      - 22/10/25: Not started `5`

  - [name=X] [Documentation](https://github.com/aldbr/dirac-cwl-proto/issues/32)
      - 22/10/25: Not started `3`
 
  - [name=X] BilD-Meeting Presentation
      - 22/10/25: Not started
  - [name=X] Unit Tests? (Detect if anyone is including a feature that could potentially break extensions)
      - 22/10/25: Not started 
  - [name=X] Open discussion with CWL devs to know whether they plan to support CPU power benchmark (DB12): https://www.commonwl.org/v1.2/Workflow.html#ToolTimeLimit 
