To run unit/integration tests, navigate to the root project directory and use the command 'pytest'


* need to have pytest installed for this to run, along with the pytest dependency plugin
* pandoc must be available on your $PATH (good practice anyway for running stuff)
* the tests should be run from the same environment in which analysis would be done (i.e., snakemake available, STAR, etc)
* the config file should also be updated locally to make sure paths are correct for your environment
* finally, you obviously need to have the FASTQs, mini count table, contrasts, and metadata files for testing.
