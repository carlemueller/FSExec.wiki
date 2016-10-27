FSExec is a project that tries to modularize command-line scripts and tasks using the filesystem as a natural organization mechanism.

STATUS: Alpha

The goals:

- provide a natural way to reuse small scripts / commands / utilities in atomic units
- compose those units into more complicated tasks

Filesystems are natural organizers of data. And with github, they are natural organizers of code as well as distributions. Filesystems have lots of natural tools to aid development: file explorers, integrated tools in text editors, as well as IDEs.

Lots of workflow engines also kind of do this, but they always become mired in ugly proprietary tools, super-ugly configuration / export files, and custom execution engines. Ok, the last one is kind of hard to avoid.

A good idea is to separate the configuration from code in things like this. To this end, FSExec will support "merging" of directory trees: 

- the code tree: a directory tree with all the execution code
- the config tree (optional): a different (optional) directory tree that sets environment variables and execution-specific information that the code tree needs to do it's thing.
- the input tree (optional): contains input data or execution-run specific info

This will help with using the same FSExec-organized processing script across different environments when being deployed.

FSExec also tries to help glue together heterogenous execution utilities: command line, languages, programs, etc.

Unfortunately, I'm writing the first version for the JVM... it would be nice to do some more environment-optimized version, but it was written on the JVM...

