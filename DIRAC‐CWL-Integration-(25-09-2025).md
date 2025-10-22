CTAO: *mexanick, loxeris, arrabito, natthan-pigoux, stellatsuu*

LHCb: *aldbr*

## Roadmap

**End of November (Updated: 25/09/2025)**
- Submit jobs to DiracX:
  - [name=aldbr] [Follow diracx structure](https://github.com/aldbr/dirac-cwl-proto/issues/24)
  - [name=mexanick] [Execution Hooks commands](https://github.com/aldbr/dirac-cwl-proto/issues/16)

  - [name=loxeris] [Input/Output Sandbox/Data Management](https://github.com/aldbr/dirac-cwl-proto/issues/25)
  - [name=natthan-pigoux] [Dealing with apptainer images hosted on CVMFS](https://github.com/aldbr/dirac-cwl-proto/issues/28)
  - [name=arrabito] [Moving JDL builder (from CWL) to the prototype](https://github.com/aldbr/dirac-cwl-proto/issues/26)


- Submit transformations from DIRAC to DiracX (`/jobs` endpoint)

## Subject

**25/09/2025**
- [x] Roadmap definition and tasks assignment
- [x] Organization in the next few weeks:
    - Once per week (at least), [name=aldbr] sends a message to see whether we schedule a meeting to discuss specific topics.
    - Starts from October 20th

## Hot Topics

### Moving the CWL-JDL converter to the prototype
**25/09/2025**
- [name=aldbr] thinks it's better to keep in sync with the various changes we are making at the moment.
  - [name=arrabito] points out it's not a converter but rather a JDL builder based on the `JobSubmissionModel`.
  - [name=aldbr] If we move it to the prototype, then we might not be able to use it to submit jobs to DiracX from the DIRAC Transformation System.
  - We would need to move the JDL builder to the DiracX `/jobs` endpoint at some point (once everything is stable).

- [name=arrabito] build the JDL with the executable being `cwltool`
  - [name=aldbr] may be we could try to pass the `JobWrapper` to get access to the pre/post-processing operations: would allow to run real workload. Might not be so easy though.

### Input/Output Sandbox/Data
**25/09/2025**
- [name=aldbr] went through the 4 options and raised a few issues
  - should we prevent users specifying more than once the same hint in a job: yes
  - how do you handle input data in CTAO?
    - [name=arrabito]: Jobs download the input data prior to the job execution
    - [name=aldbr]: LHCb is using a PoolXMLCatalog, known by the applications and we specify a mapping between LFNs/PFNs or local files. I wonder if it can be generalized
    - [name=mexanick]: In practice users/transformations could specify a configuration file containing the LFNs, and an execution hook (pre-processing) could resolve them and update them, adding PFNs details or local downloaded files.
  - where should we define output sandbox/data?
    - [name=arrabito] could potentially be defined both in `execution-hooks` hints - common to all jobs - and in `inputs` (would need another name) - job-specific. Same could be applied for the input sandbox.
    - [name=aldbr] we don't use the output data mechanism in LHCb, I am not sure to understand why.
    - [name=arrabito] we also don't use it because not flexible enough: need to add further metadata (for the output query?) and failover mechanism?
    - [name=mexanick] we could create a specific CTAO module to upload data as we want.

- [name=loxeris] doesn't understand how cwl outputs and output data are associated
  - [name=mexanick]: a post-processing hook could parse the cwl to get an idea of the outputs, or could know in advance what to expect. Example: a workflow always giving one output and one log with 2 post-processing steps: 1 dealing with the output, the other to analyze any issue in the log.
 


## AOB