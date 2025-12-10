CTAO: *mexanick, arrabito, stellatsuu, loxeris*

LHCb: *aldbr, ryuwd, acquadigiorgio*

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

![](https://codimd.web.cern.ch/uploads/upload_1b6704aab1bcdc257126342421e8ef66.png)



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

### Januaray 7th (IN PROGRESS):

2-week of winter holidays for "everyone" so we don't count them. 

#### Target
- Prototype is functional enough to start involving real workload
- CTAO can submit CWL workflows with input/output data using the RUCIO FC as jobs

#### Availability

- [name=aldbr] 30%
- [name=mexanick] 5%
- [name=natthan-pigoux] 30%
- [name=arrabito] 30% - mostly review
- [name=loxeris] 100% - once merge, would be available for the new JobWrapper
- [name=stellatsuu] 100% - parsing CWL inputs
- [name=acquadigiorgio] 80%
- [name=ryuwd] 20%

Friday: meeting for the input/output data

Story Points: 33 + 9 bonus
People: 3.95
Expected velocity: 8.35

#### Sprint backlog: https://github.com/aldbr/dirac-cwl-proto/milestone/5

- **DONE**

- **In Progress**

  - [name=natthan-pigoux] [Dealing with apptainer images hosted on CVMFS](https://github.com/aldbr/dirac-cwl-proto/issues/28)
      - 10/12/25: ==In Progress== `3`
      - PR targeting `cwltool`: https://github.com/common-workflow-language/cwltool/pull/2166
      - Some changes done 28/11/25. Waiting for review
      - Blocked

  - [name=stellatsuu] [Resource requirements validation](https://github.com/aldbr/dirac-cwl-proto/issues/27)
      - 10/12/25: ==In Progress== `3`
      - [name=stellatsuu] has started to work on `cwl_utils` and `cwltool` to integrate the validation of `max/min`. 
      - `cwl_utils` PR: https://github.com/common-workflow-language/cwl-utils/pull/384
      - Might be closed due to unnecessary validation (it's mostly auto-generated code)
      - `cwltool` PR: https://github.com/common-workflow-language/cwltool/pull/2179
      - Waiting for feedback from cwl devs 
      - Blocked
---
  - [name=loxeris] [Input/Output Sandbox/Data Management](https://github.com/aldbr/dirac-cwl-proto/issues/25) & [Review DataCatalogInterface method names and signatures](https://github.com/aldbr/dirac-cwl-proto/issues/37)
      - 10/12/25: ==In Progress== `13`
      - [name=aldbr & mexanick & arrabito & loxeris] let's have a meeting dedicated to the PR to clarify the situation and get a shared understanding on how to progress.

  - [name=acquadigiorgio] [Integrate the AnalyseXMLSummary module](https://github.com/aldbr/dirac-cwl-proto/issues/68)
      - 10/12/25: ==In Progress== `5`

      
  - [name=ryuwd] [Define ReplicaCatalog interface](https://github.com/aldbr/dirac-cwl-proto/issues/62)
      - 10/12/25: ==In Progress== `3`

- **Others**

  - [name=aldbr] [DIRAC integration: Use the new JobWrapper](https://github.com/aldbr/dirac-cwl-proto/issues/44)
      - 10/12/25: Not started `3`
      - A first implementation should consist in cloning the repo and installing it to reach an experimental state.

  - [name=natthan] [Python package: study the feasibility](https://github.com/aldbr/dirac-cwl-proto/issues/71) 
      - 10/12/25: Not started `3` 

  - [name=arrabito] [Unit Tests for JDL generation](https://github.com/aldbr/dirac-cwl-proto/issues/51)
      - 10/12/25: Not started `2`

  - [name=stellatsuu] [Ensure local input objects is used for step input resolution](https://github.com/aldbr/dirac-cwl-proto/issues/70)
      - 10/12/25: Not started `8`
---

### December 10th (DONE):

#### Sprint Review: https://github.com/aldbr/dirac-cwl-proto/milestone/3?closed=1

*6 Story Points / 3 people = 2 velocity*

Comments:
- About the same as the previous sprint: still a gap between expected/actual availability (e.g. it looks like [name=ryuwd] was more available than what was planned, [name=natthan-pigoux] was less available).

- Sailboat Retrospective (PRIVATE: only the action items resulting from it will be shared)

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

## AOB

- [name=mexanick] suggest to add test for input resolution of cwl workflows. Resolution of input steps could not work well. Will write an issue with the example.

- [name=arrabito] would like to have a demonstrator (add an item for a small presentation + a demo)
