The scripts for running jobs in polycrystalx should be consolidated.  Currently, `pxx_job` is used for single jobs and `pxx_suite` is used for suites of jobs.  The `pxx_job` is run with `mpirun`, while `pxx_suite` runs directly from the command line and calls `mpirun`.  Both scripts take the name of a python module (usually `jobs`  or `jobs.batch`) as an argument. The `pxx_job` always looks for a `job` attribute in the module, while the `pxx_suite` scripts takes an attribute name, defaulting to `job_keys`.  

It would be very easy to have single script that runs a single job or a suite of jobs, specifying the input module and attribute names with the same defaults.

I suggest the new script be called  `ppx_run`.  The command line arguments should be:
- positional arguments:
  + input_module: module with inputs (name or path)
  + attribute: name of attribute to run; defaults to `job` for a single job and to `job_keys` for a suite of jobs

- options:
  + -h, --help: show help message and exit
  + -n N: number of processes to use
  + -s, --suite: run a suite of jobs; if not specified then run a single job

It will be much simpler for the user to have a single, consistent interface for running jobs.
