CTAO: *arrabito, stellatsuu, loxeris*

LHCb: *aldbr*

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

![](https://codimd.web.cern.ch/uploads/upload_9547fb378713c75987acc4085f5cc60e.png)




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

### January 21st (IN PROGRESS):

#### Target
- Prototype is functional enough to start involving real workload
- CTAO can submit CWL workflows with input/output data using the RUCIO FC as jobs

#### Availability

- [name=aldbr] 30%
- [name=mexanick] 0%
- [name=natthan-pigoux] 10% 
- [name=arrabito] 10% - help [name=loxeris] with the integration tests of the new job wrapper
- [name=loxeris] 90%
- [name=stellatsuu] 10%
- [name=acquadigiorgio] 
- [name=ryuwd]

Expected Story Points: 37
Persons: 2.5
Expected Velocity: 14.8 :warning: 

#### Sprint backlog: https://github.com/aldbr/dirac-cwl-proto/milestone/6

- **DONE**

- **In Progress**

  - [name=stellatsuu] [Resource requirements validation](https://github.com/aldbr/dirac-cwl-proto/issues/27)
      - 10/12/25: ==In Progress== `3`
      - [name=stellatsuu] has started to work on `cwl_utils` and `cwltool` to integrate the validation of `max/min`. 
      - `cwl_utils` PR: https://github.com/common-workflow-language/cwl-utils/pull/384
      - Might be closed due to unnecessary validation (it's mostly auto-generated code)
      - `cwltool` PR: https://github.com/common-workflow-language/cwltool/pull/2179
      - Waiting for feedback from cwl devs 
      - Blocked

  - [name=acquadigiorgio] [Integrate the AnalyseXMLSummary module](https://github.com/aldbr/dirac-cwl-proto/issues/68)
      - 17/12/25: ==In Progress== `5`
      - Added a comment on the issue, waiting for [name=aldbr]

      
  - [name=ryuwd] [Define ReplicaCatalog interface](https://github.com/aldbr/dirac-cwl-proto/issues/62)
      - 10/12/25: ==In Progress== `3`

  - [name=loxeris] [DIRAC integration: Use the new JobWrapper](https://github.com/aldbr/dirac-cwl-proto/issues/44)
      - 17/12/25: ==In Progress== `3`
      - [name=aldbr] the new Job Wrapper cannot report the status of the job
      - [name=loxeris] JobAgent ne peut pas acceder a la sandbox

- **Others**

  - [name=natthan-pigoux] [Python package: study the feasibility](https://github.com/aldbr/dirac-cwl-proto/issues/71) 
      - 17/12/25: Not started `3`
      - [name=natthan-pigoux] put `DIRAC` as an optional dependency? We don't need to have DIRAC as a dependency from the JobWrapper (because already present)
      - [name=aldbr] (need to be double checked) `DIRAC` is only used to interact with the `DataManager`. Will check with others if it's expected to come "soon"

  - [name=stellatsuu] [Ensure local input objects is used for step input resolution](https://github.com/aldbr/dirac-cwl-proto/issues/70)
      - 17/12/25: Not started `8`

---

### January 7th (DONE):

#### Sprint Review: https://github.com/aldbr/dirac-cwl-proto/milestone/5?closed=1

*15 Story Points / 3.9 people = 3.8 velocity*

Comments:
- No specific comment, the sprint was split by the holidays.

---

### December 10th (DONE):

#### Sprint Review: https://github.com/aldbr/dirac-cwl-proto/milestone/3?closed=1

*6 Story Points / 3 people = 2 velocity*

Comments:
- About the same as the previous sprint: still a gap between expected/actual availability (e.g. it looks like [name=ryuwd] was more available than what was planned, [name=natthan-pigoux] was less available).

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

  - [name=X] [Documentation](https://github.com/aldbr/dirac-cwl-proto/issues/32)
 
  - [name=X] [BilD-Meeting Presentation](https://github.com/aldbr/dirac-cwl-proto/issues/65)

  - [name=X] Unit Tests? (Detect if anyone is including a feature that could potentially break extensions)

  - [name=X] Open discussion with CWL devs to know whether they plan to support CPU power benchmark (DB12): https://www.commonwl.org/v1.2/Workflow.html#ToolTimeLimit 

  - [name=X] What happens if one of the hint is changing (field removed or added or modified)? Need new diracX structure

  - [name=X] Take into account the new matchmaking requirements (platform, GPUs, ...)
  
  - [name=X] [Add parameters to Transformation CLI to run a transformation with a list of LFNs](https://github.com/aldbr/dirac-cwl-proto/issues/66)

  - [name=ryuwd] [Integrate LHCb MCSimulation workflow](https://github.com/aldbr/dirac-cwl-proto/issues/52)
      - 03/12/25: ==In Progress== `3`
      - Need to implement poolxml catalog
      - Open a new PR to implement a ReplicaCatalog [Define ReplicaCatalog](https://github.com/aldbr/dirac-cwl-proto/issues/62)
      - PR

  - [name=natthan] [Create a python package](https://github.com/aldbr/dirac-cwl-proto/issues/50)


  - [name=loxeris] [Review DataCatalogInterface method names and signatures](https://github.com/aldbr/dirac-cwl-proto/issues/37)

## AOB

- [name=arrabito] would like to have a demonstrator (Andrei: add an item for a small presentation + a demo)