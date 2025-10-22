CTAO: *mexanick, arrabito, loxeris, stellatsuu, natthan-pigoux*

LHCb: *ryuwd, aldbr*

## Roadmap

```mermaid
---
config:
  layout: elk
  theme: neutral
---
flowchart LR
 subgraph job1["Prototype Job Endpoint"]
        io["Input/Output Sandbox/Data Management #25"]
        hooks["ExecutionHooks logic #16"]
        req["Make sure a job with local requirements respect global requirements #27"]
        parallel["Include --parallel"]
        apptainer["Dealing with apptainer images hosted on CVMFS #28"]
        data_cat["Review DataCatalogInterface method names and signatures #37"]
        jdl_gen["Implement a CWL to JDL generator (client side) #26"]
  end
 subgraph transformation["Prototype Transformation Endpoint"]
        queries["Input/Output Queries Management #5"]
        single_type["Cannot use single file type in transformation #14"]
        cli["Streamline the Transformation CLI #30"]
  end
 subgraph workflows["Workflows"]
        ctao["CTAO workflows"]
        lhcb["LHCb workflows #29"]
        others["Other workflows..."]
  end
 subgraph DIRAC1["DIRAC"]
        job_wrapper["Implement new JobWrapper"]
        job_api["Integrate CWL in Job API"]
        wf_db["Design & Implement Workflow DB"]
  end
 subgraph DiracX1["DiracX"]
        prod_diracx["Implement the CWL Production System"]
        trans_diracx["Implement the CWL Transformation endpoint"]
        trans_diracx_original["Implement the Transformation System"]
        diracx_tasks["Implement DiracX Tasks"]
        wf_dbx["Design & Implement Workflow DB"]
        job_diracx["Implement the CWL Job Endpoint"]
  end
 subgraph proto_structure["Prototype Structure"]
        documentation["Documentation #32"]
        struct["Follow DiracX structure #24"]
        hints["Interpret the hints from the server only? #31"]
  end
    wf_dbx --> job_diracx
    job_diracx --> wf_db
    job_wrapper --> job_api & trans_diracx & wf_db
    job_wrapper -.-> deliver1(["Can submit jobs to DiracX /jobs/jdl"])
    diracx_tasks --> trans_diracx_original
    job_api --> prod_diracx
    job_api -.-> deliver4(["Can submit jobs/transformations to DIRAC"])
    trans_diracx_original --> trans_diracx
    transformation --> trans_diracx & job_wrapper
    struct --> documentation
    proto_structure --> workflows
    req --> parallel
    job1 --> workflows & job_wrapper
    workflows --> job_wrapper
    prod["Prototype Production Endpoint #3"] --> prod_diracx
    prod_diracx -.-> deliver2(["Can submit productions to DiracX /productions"])
    trans_diracx -.-> deliver3(["Can submit transformations to DiracX /transformations"])
    job_diracx -.-> deliver5(["Can submit jobs to DiracX /jobs"])
    n0["To start"]
    n1["In Progress"]
    n2["Done"]
    n3["Out of Scope"]
     io:::Peach
     hooks:::Ash
     req:::Peach
     apptainer:::Peach
     data_cat:::Ash
     jdl_gen:::Peach
     queries:::Pine
     single_type:::Ash
     cli:::Pine
     lhcb:::Ash
     trans_diracx:::Ash
     documentation:::Ash
     struct:::Ash
     hints:::Peach
     deliver1:::Rose
     deliver4:::Rose
     prod:::Pine
     deliver2:::Rose
     deliver3:::Rose
     deliver5:::Rose
     n0:::Ash
     n1:::Peach
     n2:::Pine
    classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
    classDef Pine stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF
    classDef Ash stroke-width:1px, stroke-dasharray:none, stroke:#999999, fill:#EEEEEE, color:#000000
    classDef Rose stroke-width:1px, stroke-dasharray:none, stroke:#FF5978, fill:#FFDFE5, color:#8E2236
    style trans_diracx_original fill:#E1BEE7
    style diracx_tasks fill:#E1BEE7
    style n3 fill:#E1BEE7
    style DiracX1 fill:#BBDEFB
    style DIRAC1 fill:#C8E6C9
    click io "https://github.com/aldbr/dirac-cwl-proto/issues/25"
    click hooks "https://github.com/aldbr/dirac-cwl-proto/issues/16"
    click req "https://github.com/aldbr/dirac-cwl-proto/issues/27"
    click apptainer "https://github.com/aldbr/dirac-cwl-proto/issues/28"
    click data_cat "https://github.com/aldbr/dirac-cwl-proto/issues/37"
    click jdl_gen "https://github.com/aldbr/dirac-cwl-proto/issues/26"
    click queries "https://github.com/aldbr/dirac-cwl-proto/issues/5"
    click single_type "https://github.com/aldbr/dirac-cwl-proto/issues/14"
    click cli "https://github.com/aldbr/dirac-cwl-proto/issues/30"
    click lhcb "https://github.com/aldbr/dirac-cwl-proto/issues/29"
    click documentation "https://github.com/aldbr/dirac-cwl-proto/issues/32"
    click struct "https://github.com/aldbr/dirac-cwl-proto/issues/24"
    click hints "https://github.com/aldbr/dirac-cwl-proto/issues/31"
    click prod "https://github.com/aldbr/dirac-cwl-proto/issues/3"
```

## Organization

I propose a Scrum approach following CTAO calendar:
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

- **In Progress**

  - [name=natthan-pigoux] [Dealing with apptainer images hosted on CVMFS](https://github.com/aldbr/dirac-cwl-proto/issues/28)
      - 22/10/25: ==In Progress==
      - Should we include the support for unpacked images in `cwltool`? In a thin layer on top of `cwltool`? Or in the `JobWrapper`?
      - [name=aldbr] I know there is a growing interest in this feature, I can open an issue in the DIRAC repo and we can discuss about that in the next BilD-meeting - including support for sandboxed images within `cwltool` sound to be the best solution in the long term IMHO.
      - [name=natthan-pigoux] I agree, I will open a PR against the `cwltool` repo.
  - [name=loxeris] [Input/Output Sandbox/Data Management](https://github.com/aldbr/dirac-cwl-proto/issues/25)
      - 22/10/25: ==In Progress==
      - [name=aldbr] Not entirely sure to understand the concepts: seems very different from what we have in DIRAC.
      - [name=loxeris] Based mostly on what was done in prototype. Will keep going with the implementation.

  - [name=loxeris] [Review DataCatalogInterface method names and signatures](https://github.com/aldbr/dirac-cwl-proto/issues/37)
      - 22/10/25: ==In Progress==
      - [name=natthan-pigoux & loxeris] We need to develop a Storage Element (SE) interface to deal with physical file (at least for testing purposes). In DIRAC, the File Catalog (FC) handles queries, the SE handles the real file upload/download. The `DataManager` is dealing with both the FC and SEs.
      - [name=mexanick] There is a [`FileStorage`](https://github.com/DIRACGrid/DIRAC/blob/integration/src/DIRAC/Resources/Storage/FileStorage.py) in DIRAC, can't we reuse it?
      - [name=arrabito] In the hooks, we would need to specify the type of catalog (Rucio/Other) and SE type, the configuration of the FC would be done on the server side.
      - [name=mexanick] Suggest that we implement both a dummy FC with local file management for testing purposes and a Rucio FC interface to interact with the existing Rucio FC within DIRAC.
      - [name=arrabito] We want to use 1 FC per `DataManager`. Adding multiple catalogs is not our use case.
      - [name=mexanick] We can reuse existing DIRAC components and just set 1 FC.
      - [name=aldbr] Let's be pragmatic: Sprint1 focuses on CTAO use cases and deadlines, so we can implement something specific for you at the moment, and we will revisit the solution in the next sprints if not generic enough.

  - [name=arrabito] [Moving JDL builder (from CWL) to the prototype](https://github.com/aldbr/dirac-cwl-proto/issues/26)
      - 22/10/25: ==In Progress==
      - Should we integrate this intermediate solution (prototype job wrapper in DIRAC job wrapper)?
  - [name=stellatsuu] [Resource requirements validation](https://github.com/aldbr/dirac-cwl-proto/issues/27)
      - 22/10/25: ==In Progress==
      - Started a [discussion](https://cwl.discourse.group/t/how-does-resourcerequirement-work/1019/2) on the CWL forum so that they better understand our use case.
      - Created an [issue](https://github.com/common-workflow-language/cwltool/issues/2163) in the `cwltool` repo to solve the problem: **waiting for their response before making the implementation.**
  - [name=stellatsuu] [Hints processed serverside](https://github.com/aldbr/dirac-cwl-proto/issues/31)
      - 22/10/25: ==In Progress==
      - Transformation hints are handled correctly, just need to keep going with Jobs & Productions
  - [name=mexanick] [Streamling the unit tests](https://github.com/aldbr/dirac-cwl-proto/issues/45)
      - 22/10/25: ==In Progress==

- **Other**

  - [name=acquadigiorgio] [Use the parallel option](https://github.com/aldbr/dirac-cwl-proto/issues/43)
      - 22/10/25: On hold
      - acquadigiorgio is joining us: welcome!
      - He worked on parallel tasks on LHCb and is currently learning more about CWL before contributing.

  - [name=mexanick] - [name=aldbr] [Execution Hooks commands](https://github.com/aldbr/dirac-cwl-proto/issues/16)
      - 22/10/25:
          - On hold, other priorities
          - mexanick is going to work on pruning tests but won't have much availability during the sprint, aldbr is going to take care of the task.

  - [name=ryuwd] [Integrate LHCb Workflows](https://github.com/aldbr/dirac-cwl-proto/issues/29)
      - 22/10/25: On hold
      - ryuwd is joining us: welcome!
      - He started to work on CWL for LHCb and will centralize his work in the repo to keep it in sync with the latest developments.

  - [name=aldbr] [DIRAC integration: Use the new JobWrapper](https://github.com/aldbr/dirac-cwl-proto/issues/44)
      - 22/10/25: On hold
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

## AOB