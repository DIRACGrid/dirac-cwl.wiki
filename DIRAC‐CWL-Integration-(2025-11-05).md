CTAO: *mexanick, natthan-pigoux, stellatsuu*

LHCb: *ryuwd, aldbr, acquadigiorgio*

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


### November 10th:

#### Target
- Prototype is functional enough to start involving real workload
- CTAO can submit CWL workflows with input/output data using the RUCIO FC as jobs

#### Sprint backlog: https://github.com/aldbr/dirac-cwl-proto/milestone/1

- **DONE**

  - [name=mexanick] [Semantics](https://github.com/aldbr/dirac-cwl-proto/issues/20)
      - 22/10/25: **DONE**
  - [name=stellatsuu] [Streamline Transformation CLI](https://github.com/aldbr/dirac-cwl-proto/issues/30)
      - 22/10/25: **DONE**
  - [name=loxeris] [Check post-process returned value for job success](https://github.com/aldbr/dirac-cwl-proto/pull/34)
      - 22/10/25: **DONE**
  - [name=loxeris] [Add DIRAC as a dependency](https://github.com/aldbr/dirac-cwl-proto/pull/46) *Unplanned*
      - 29/10/25: **DONE**

- **In Progress**

  - [name=mexanick] [Streamling the unit tests](https://github.com/aldbr/dirac-cwl-proto/issues/45)
      - 05/11/25: ==In Progress==
      - [name=mexanick] deleted most of the workflows except `crypto` (independent steps).
      - [name=aldbr] fine with me but I would keep `pi` because it contains simple dependent steps.
      - [name=mexanick] would like to merge the PR now and add CTAO-specific tests after that.
      - [name=aldbr] fine if we can easily run them in the current CI. Is it the case?
      - [name=mexanick] and [name=aldbr] converged: we still need to test the DIRAC-specific parts of the prototype, namely the flow going from productions to jobs through transformations.
      - [name=mexanick] will reintroduce the tests for `pi`.

  - [name=natthan-pigoux] [Dealing with apptainer images hosted on CVMFS](https://github.com/aldbr/dirac-cwl-proto/issues/28)
      - 05/11/25: ==In Progress==
      - PR targeting `cwltool`: https://github.com/common-workflow-language/cwltool/pull/2166
      - Added a few unit tests; [name=mr-c] is looking into them.

  - [name=loxeris] [Input/Output Sandbox/Data Management](https://github.com/aldbr/dirac-cwl-proto/issues/25) & [Review DataCatalogInterface method names and signatures](https://github.com/aldbr/dirac-cwl-proto/issues/37)
      - 05/11/25: ==In Progress==
      - *loxeris not available this week*
      - [name=natthan] is going to finish the work as it is a must-have for November 10th.


  - [name=arrabito] [Moving JDL builder (from CWL) to the prototype](https://github.com/aldbr/dirac-cwl-proto/issues/26)
      - 05/11/25: ==In Progress==
      - Good progress, almost functional: just need a few unit tests and input sandbox management.
      - [name=aldbr] is going to discuss with [name=arrabito] to see if she needs any help before the deadline.

  - [name=stellatsuu] [Resource requirements validation](https://github.com/aldbr/dirac-cwl-proto/issues/27)
      - 05/11/25: ==In Progress==
      - [name=aldbr] Provided additional context so they can understand our use case and potentially integrate it in one of the next cwl release: [discussion](https://cwl.discourse.group/t/how-does-resourcerequirement-work/1019/2)
      - We got an answer to the [issue](https://github.com/common-workflow-language/cwltool/issues/2163), we can proceed with a PR and get feedback.
      - [name=aldbr] I think we need a PR in `cwl_utils`
      - [name=stellatsuu] not present until next week
      - [name=aldbr] as it's a "nice-to-have" for sprint1, we can move it to sprint2

  - [name=stellatsuu] [Hints processed serverside](https://github.com/aldbr/dirac-cwl-proto/issues/31)
      - 05/11/25: ==In Progress==
      - [name=stellatsuu] not present until next week
      - [name=aldbr] as it's a "nice-to-have" for sprint1, we can move it to sprint2

  - [name=acquadigiorgio] [Use the parallel option](https://github.com/aldbr/dirac-cwl-proto/issues/43)
      - 05/11/25: ==In Progress==
      - PR submitted and reviewed
      - [name=acquadigiorgio] can use `crypto` instead of `mandelbrot` but `crypto` test is too fast.
      - [name=aldbr] let's discuss about what we can do about that.


- **Other**
  - [name=aldbr] [Execution Hooks commands](https://github.com/aldbr/dirac-cwl-proto/issues/16)
      - 05/11/25: On hold, blocked by the new JobWrapper.
      - Not absolutely mandatory for Sprint1, so let's move this for Sprint2 to focus on the essential: the DIRAC integration.

  - [name=ryuwd] [Integrate LHCb Workflows](https://github.com/aldbr/dirac-cwl-proto/issues/29)
      - 05/11/25: On hold
      - [name=ryuwd] have had higher priority tasks to handle so far, but will start with a simulation production (yaml files)

  - [name=aldbr] [DIRAC integration: Use the new JobWrapper](https://github.com/aldbr/dirac-cwl-proto/issues/44)
      - 05/11/25: On hold
      - Blocked by the JDL generator 

### November 24th [Draft]: 

#### Target
- Communities can start developing their extension

#### Sprint backlog

- **In Progress**

- **Other**

  - [name=X] [Follow diracx structure](https://github.com/aldbr/dirac-cwl-proto/issues/24)
      - 22/10/25: Not started

  - [name=X] [Documentation](https://github.com/aldbr/dirac-cwl-proto/issues/32)
      - 22/10/25: Not started

  - [name=X] BilD-Meeting Presentation
      - 22/10/25: Not started
  - [name=X] Unit Tests? (Detect if anyone is including a feature that could potentially break extensions)
      - 22/10/25: Not started 
  - [name=X] Open discussion with CWL devs to know whether they plan to support CPU power benchmark (DB12): https://www.commonwl.org/v1.2/Workflow.html#ToolTimeLimit 



## AOB

  - [name=natthan-pigoux] Do we have anything to do in our extension?
    - [name=aldbr] The prototype should be "integrated" in Vanilla DIRAC:
      - either hardcoded in DIRAC
      - or using a configuration option where we will specify the prototype repo URL.
  
    - [name=aldbr] The pilot (`JobAgent`) would get the job wrapper from the prototype instead of using the native one (if `cwl` is detected for instance).

