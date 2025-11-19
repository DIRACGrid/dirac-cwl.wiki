CTAO: *mexanick, arrabito, stellatsuu, loxeris, natthan-pigoux*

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
- 25 Story Points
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

### November 26th (IN PROGRESS): 

#### Target
- Prototype is functional enough to start involving real workload
- CTAO can submit CWL workflows with input/output data using the RUCIO FC as jobs

- Natthan worked on DIRAC/DiracX pods in parallel (which is also part of the delivery)
- Luisa added the prototype to CTAODIRAC to submit jobs

#### Availability

- [name=aldbr] 50%
- [name=mexanick] 10% (will mostly review PRs)
- [name=natthan-pigoux] ~ 40%
- [name=arrabito]
- [name=loxeris]
- [name=stellatsuu] 80%
- [name=acquadigiorgio] 50-60%
- [name=ryuwd] 0-5%

#### Sprint backlog: https://github.com/aldbr/dirac-cwl-proto/milestone/2

- **In Progress**

  - [name=natthan-pigoux] [Dealing with apptainer images hosted on CVMFS](https://github.com/aldbr/dirac-cwl-proto/issues/28)
      - 19/11/25: ==In Progress== `3`
      - PR targeting `cwltool`: https://github.com/common-workflow-language/cwltool/pull/2166
      - [name=natthan-pigoux] discussions about an option to provide the base path of the image (should push something today)

  - [name=loxeris] [Input/Output Sandbox/Data Management](https://github.com/aldbr/dirac-cwl-proto/issues/25) & [Review DataCatalogInterface method names and signatures](https://github.com/aldbr/dirac-cwl-proto/issues/37)
      - 19/11/25: ==In Progress==
      - Split into 2 tasks: `Getting input data`, and `Storing output data` - `3` -> `2` each.
      - [name=mexanick] why do we change completely the API? Would keep all signatures and method names. Why do we rename camel case to snake case? Would only reimplement the method that we cannot use. 
      - [name=aldbr] we could try but not sure it will work because of the DIRAC imports.
      - [name=mexanick] let's just try to mock the imports (will provide an example to Loris)
      - [name=natthan-pigoux] how to test in a real env? Loris will work on that in parallel.
      ---
      - [name=aldbr] currently we have `get_input_query` and `get_output_query` within the prototype, that was an easy way to mimic what was happening in DIRAC. But I think loxeris now need to understand how you are making the connection in CTAODIRAC, between the job outputs and the transformation inputs. arrabito, could you send him some pointers?
      - [name=arrabito] yes, will provide some pointers
      - [name=natthan-pigoux] should we create a fake extend mechanism for transformations without input queries?
      - [name=aldbr] not for now.

  - [name=stellatsuu] [Resource requirements validation](https://github.com/aldbr/dirac-cwl-proto/issues/27)
      - 19/11/25: ==In Progress== `3`
      - [name=stellatsuu] has started to work on `cwl_utils` and `cwltool` to integrate the validation of `max/min`. 
      - `cwl_utils` PR: https://github.com/common-workflow-language/cwl-utils/pull/384 --> might be closed due to unnecessary validation (it's mostly auto-generated code)
      - `cwltool` PR: https://github.com/common-workflow-language/cwltool/pull/2179

  - [name=stellatsuu] [Hints processed serverside](https://github.com/aldbr/dirac-cwl-proto/issues/31)
      - 19/11/25: ==In Progress== `3`
      - [name=aldbr] `--metadata-path` is disappearing and replaced by the CWL mechanism to import hints directly from the CWL file (then everything can be merged, similarly to what we do when we specify multiple CWL files merged into a single workflow). Do you see any use case where we would like to manually override the hints? If yes, can you describe it clearly in an issue?
      - [name=arrabito & natthan-pigoux] no we should not need that.
      - [name=aldbr] we can drop this `metadata-path` and `cwltool:overrides` form the prototype

  - [name=acquadigiorgio] [Execution Hooks commands](https://github.com/aldbr/dirac-cwl-proto/issues/16)
      - 19/11/25: ==In Progress== `5`
      - [name=acquadigiorgio] First implementation, draft PR this week to get some insights. Is the job type define as a hook plugins? How does it work?
      - [name=aldbr] let's open the draft PR and we bring feedback.

- **Others**

  - [name=aldbr] [DIRAC integration: Use the new JobWrapper](https://github.com/aldbr/dirac-cwl-proto/issues/44)
      - 05/11/25: Not started `3`

  - [name=aldbr] [Create a python package](https://github.com/aldbr/dirac-cwl-proto/issues/50) 
      - 12/11/25: Not started `2` 

  - [name=ryuwd] [Integrate LHCb MCSimulation workflow](https://github.com/aldbr/dirac-cwl-proto/issues/52)
      - 12/11/25: Not started `3`

  - [name=loxeris] [Unit Tests for JDL generation](https://github.com/aldbr/dirac-cwl-proto/issues/51)
      - 12/11/25: Not started `2`

---

### November 10th (DONE):

#### Sprint Review: https://github.com/aldbr/dirac-cwl-proto/milestone/1?closed=1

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
