STATUS: Alpha

FSExec is short for **F**ile**S**ystem **Exec**ution engine

FSExec is unix script execution engine. No, it's not a new shell, or a scripting language. It's more of a meta-framework that orchestrates execution of scripts. 

The basic value proposition is that shell scripts can get pretty big and messy quickly. So the idea is to break a complicated script into smaller more compact scripts, and then FSExec coordinates the invocation of those scripts. 

Essentially, FSExec is a sort of command-line workflow engine. 

Most workflow engines involve a lot of configuration. Ugly, long XML files, or JSON files, or worse. Those suck, and the complexity one tries to avoid in a long script file then just bleeds over into the configuration file. FSExec uses an abstract version of the "convention over configuration" approach of RubyOnRails:

Represent the workflow in a directory structure and file system files. 

Filesystems are natural organizers of data and code. After all, that was their very purpose. UNIX, whose fundamental organizing concept is "the file", also provides lots of tools and OS facilities for them. So files and directory structures can be natural organizers of complex scripting tasks. Dare I say, perhaps even a bit "self-documenting" to some degree. 

Here is an example FSExec "workflow" that cats a file, filters it, and upcases it. This could be done with a single line unix command by piping between cat $FILE | grep $FILTER | tr... but here it is in FSExec:

- [cat-filter-upcase]
  - [01-readfile]
    - cat.sh
  - [02-filter]
    - grep.sh
  - [03-upcase]
    - tr.sh

The 






The goals:

- provide a natural way to reuse small scripts / commands / utilities in atomic units
- compose those units into more complicated tasks


Lots of workflow engines also kind of do this, but they always become mired in ugly proprietary tools, super-ugly configuration / export files, and custom execution engines. Ok, the last one is kind of hard to avoid.

A good idea is to separate the configuration from code in things like this. To this end, FSExec will support "merging" of directory trees: 

- the code tree: a directory tree with all the execution code
- the config tree (optional): a different (optional) directory tree that sets environment variables and execution-specific information that the code tree needs to do it's thing.
- the input tree (optional): contains input data or execution-run specific info

This will help with using the same FSExec-organized processing script across different environments when being deployed.

FSExec also tries to help glue together heterogenous execution utilities: command line, languages, programs, etc.

Unfortunately, I'm writing the first version for the JVM... it would be nice to do some more environment-optimized version, but it was written on the JVM...

