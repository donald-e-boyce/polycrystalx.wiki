The scripts for running jobs in polycrystalx need to be consolidated.  Currently, `pxx_job` is used for single jobs and `pxx_suite` is used for suites of jobs.  We should have a single unified job running script: `ppx_run`.  

As it is currently, `pxx_job` is run with `mpi_run` and takes it input from the `job` attribute in the `jobs` module; while `pxx_suite` is run directly and calls `mpi_run`, taking its input from the command line as the attribute name of list of job keys defined in a module, usually the `jobs.batch` module.  The presence of the two different scripts is creating some unnecessary conflicts. In particular, if the `job` attribute is defined in the `jobs/__init__.py` file, it can interfere when loading a job suite from the batch file.  

Also, it is awkward that one script is called by `mpi_run` and the other calls `mpi_run`.  The interface should be consistent and can easily be unified into a single script, extending the `pxx_suite` design.

The new `pxx_run` command should handle both cases. I suggest the  following: