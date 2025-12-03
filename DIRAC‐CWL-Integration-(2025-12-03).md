CTAO: *mexanick, arrabito, loxeris, natthan-pigoux*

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

### Planning (Velocity and Planning Poker)
![](https://codimd.web.cern.ch/uploads/upload_995d4c49522b66761df66091a6ac49e9.png)

#### :warning: Velocity is a planning tool, not a performance target

- Velocity going down is NOT bad
- Velocity going up is NOT always good (might mean over-estimation)
- Velocity varies sprint-to-sprint
- We track it to improve estimation, not to judge people

**What affects velocity:**
- Estimation accuracy (we're still learning)
- Complexity of work

**Our focus:** Delivering value and hitting commitments, not maximizing velocity numbers.

---
> [Planning Poker](https://en.wikipedia.org/wiki/Planning_poker)
> Story points values (based on Fibo)
> 1 pt: Trivial, 1 day, very clear (small bug fix, config change)
> 2 pts: Small, 2-3 days, well understood (small feature, clear requirements)
> 3 pts: Medium, 3-5 days, some unknowns (moderate feature)
> 5 pts: Large, 5-8 days, significant complexity (major feature, integration)
> 8 pts: Very large, 1-2 weeks, many unknowns (should probably be split)
> 13+ pts: TOO BIG - must split!

### December 10th (IN PROGRESS): 

#### Target
- Prototype is functional enough to start involving real workload
- CTAO can submit CWL workflows with input/output data using the RUCIO FC as jobs

#### Availability

- [name=aldbr] 50%
- [name=mexanick] ?
- [name=natthan-pigoux] 50%
- [name=arrabito] 30%
- [name=loxeris] 80%
- [name=stellatsuu] 0-5%
- [name=acquadigiorgio] 70%
- [name=ryuwd] 5%

Story Points: 22 + 9 bonus
People: 2.9
Expected velocity: ~2

#### Sprint backlog: https://github.com/aldbr/dirac-cwl-proto/milestone/3

- **DONE**

  - [name=acquadigiorgio] [Execution Hooks commands](https://github.com/aldbr/dirac-cwl-proto/issues/16)
      - 02/12/25: ==Done== `5`

  - [name=acquadigiorgio] [Execution Hooks discovery through entrypoints](https://github.com/aldbr/dirac-cwl-proto/issues/64)
      - 02/12/25: ==Done== `1`

- **In Progress**

  - [name=natthan-pigoux] [Dealing with apptainer images hosted on CVMFS](https://github.com/aldbr/dirac-cwl-proto/issues/28)
      - 03/12/25: ==In Progress== `3`
      - PR targeting `cwltool`: https://github.com/common-workflow-language/cwltool/pull/2166
      - Some changes done 28/11/25. Waiting for review
      - Blocked

  - [name=stellatsuu] [Resource requirements validation](https://github.com/aldbr/dirac-cwl-proto/issues/27)
      - 03/12/25: ==In Progress== `3`
      - [name=stellatsuu] has started to work on `cwl_utils` and `cwltool` to integrate the validation of `max/min`. 
      - `cwl_utils` PR: https://github.com/common-workflow-language/cwl-utils/pull/384
      - Might be closed due to unnecessary validation (it's mostly auto-generated code)
      - `cwltool` PR: https://github.com/common-workflow-language/cwltool/pull/2179
      - Waiting for feedback from cwl devs 
      - Blocked

  - [name=loxeris] [Input/Output Sandbox/Data Management](https://github.com/aldbr/dirac-cwl-proto/issues/25) & [Review DataCatalogInterface method names and signatures](https://github.com/aldbr/dirac-cwl-proto/issues/37)
      - 03/12/25: ==In Progress==
      - Mocking Data Manager done.
      - [name=mexanick] it's fine, just clean and rebase with main. Implement `get_input/get_output query` methods in the `DummyFileCatalog` for local submission.
      - [name=loxeris] testing DM in CTAO testing instance in progress.

  - [name=ryuwd] [Integrate LHCb MCSimulation workflow](https://github.com/aldbr/dirac-cwl-proto/issues/52)
      - 03/12/25: ==In Progress== `3`
      - Need to implement poolxml catalog
      - Open a new PR to implement a ReplicaCatalog [Define ReplicaCatalog](https://github.com/aldbr/dirac-cwl-proto/issues/62)
      - PR

  - [name=ryuwd] [Define ReplicaCatalog](https://github.com/aldbr/dirac-cwl-proto/issues/62)
      - 03/12/25: ==In Progress== `5` 

- **Others**

  - [name=aldbr] [DIRAC integration: Use the new JobWrapper](https://github.com/aldbr/dirac-cwl-proto/issues/44)
      - 03/12/25: Not started `3`
      - No progress

  - [name=aldbr] [Create a python package](https://github.com/aldbr/dirac-cwl-proto/issues/50) 
      - 03/12/25: Not started `2` 
      - No progress

  - [name=arrabito] [Unit Tests for JDL generation](https://github.com/aldbr/dirac-cwl-proto/issues/51)
      - 03/12/25: Not started `2`

---

### November 26th (DONE):

#### Sprint Review: https://github.com/aldbr/dirac-cwl-proto/milestone/2?closed=1

*6 Story Points / 3 people = 2 velocity*

Comments:
- Much lower than the previous sprint because it included tasks started before the sprint.
- Lots of "almost done" PRs: we are improving the description of the tasks and their size but still not enough (each task should bring value though).

**Actionable Results from the Retrospective**
- **Action:** Better use of the mattermost channel to get reviews on a given PR
  - Owner: everyone
  - By when: Sprint3
- **Action:** Define estimates and velocity based on Sprint2's results, taking into account external contributions (bonus Story Points) and availability
  - Owner: aldbr
  - By when: Sprint3 
- **Action:** Better define the scrum roles
  - Owner: aldbr
  - By when: Sprint5


---

### November 10th (DONE):

#### Sprint Review: https://github.com/aldbr/dirac-cwl-proto/milestone/1?closed=1

*22 Story Points / 4.3 people = 5.1 velocity*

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

  - [name=X] What happens if one of the hint is changing (field removed or added or modified)? Need new diracX structure
  - [name=X] Take into account the new matchmaking requirements (platform, GPUs, ...)
  - [name=X] Add parameters to Transformation CLI to run a transformation with a list of LFNs

## AOB

- [name=mexanick] suggest to add test for input resolution of cwl workflows. Resolution of input steps could not work well. Will write an issue with the example.