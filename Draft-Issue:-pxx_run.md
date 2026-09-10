The scripts for running jobs in polycrystalx need to be consolidated.  Currently, `pxx_job` is used for single jobs and `pxx_suite` is used for suites of jobs.  We should have a single unified job running script: `ppx_run`.  

As it is currently, `pxx_job` is run with `mpi_run` and takes it input from the `jobs/__init__.py` file; while `pxx_suite` is run directly and calls `mpi_run`.  Its input is specified on the command line.  

The new `pxx_run` command should handle both cases. 