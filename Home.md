STATUS: Alpha... I wrote an initial version of this on a contract, but it kind of sucked. This is a newer, better one hopefully for public consumption.

FSExec is short for **F**ile**S**ystem **Exec**ution engine

FSExec is unix script execution engine. No, it's not a new shell, or a scripting language. It's more of a meta-framework that orchestrates execution of scripts. 

The basic value proposition is that shell scripts can get pretty big and messy quickly. So the idea is to break a complicated script into smaller more compact scripts, and then FSExec coordinates the invocation of those scripts. 

Essentially, FSExec is a sort of command-line workflow engine. 

Most workflow engines involve a lot of configuration. Ugly, long XML files, or JSON files, or worse. Those suck, and the complexity one tries to avoid in a long script file then just bleeds over into the configuration file. FSExec uses an abstract version of the "convention over configuration" approach of RubyOnRails:

Represent the workflow in a directory structure and file system files. 

Filesystems are natural organizers of data and code. After all, that was their very purpose. UNIX, whose fundamental organizing concept is "the file", also provides lots of tools and OS facilities for them. So files and directory structures can be natural organizers of complex scripting tasks. Dare I say, perhaps even a bit "self-documenting" to some degree. 

Example

Here is an example FSExec "workflow" that cats a file, filters it, and upcases it. This could be done with a single line unix command by piping between cat $FILE | grep $FILTER | tr... but here it is in FSExec:

    [cat-filter-upcase]
      [01-readfile]
        cat.sh
      [02-filter]
        grep.sh
      [03-upcase]
        tr.sh

In the example above, []'s are used to indicate a file is a directory. Indentation / spacing indicates a file or directory is a child of the less-indented directory above it.

[cat-filter-upcase] is the root containing directory of the workflow. 

[01-readfile] is the subdirectory for step 1 of the workflow. The "01" both orders the step as the first substep of the workflow, and indicates to FSExec that this directory represents a substep. If there were other directories, like [lib] or [jar] that was needed for execution of the current step, that would be ignored by FSExec when it "compiled" the directory structure to determine the flow of tasks. 

"cat.sh" is an executable shell file inside [01-readfile]. It just cat's a file to standard out

Likewise [02-filter] and [03-upcase] are substep directories, each with a simple shell file that takes the input from the previous step, executes, and outputs the output. 

Note that this flow operates in the default mode of FSExec that does sequential input/output between subtasks as they are executed. This is because you will typically use this for debugging/development/testing of flows. If you place a file named !FLOW_EXEC_PIPED! in the root of the flow, then the tasks will pipe output between the steps in a manner similar to unix pipes. 

This is an example of the general filesystem-centric philosophy of FSExec. Control flags and configuration are also represented in trigger files and purpose-specific configuration files with naming conventions.

Invoking Flows with Command Line Arguments

Since FSExec is itself a command line tool, it has a couple of arguments that configure its behavior. However it is necessary to preserve the ability to pass command line arguments to the first step in the flow, as this is an important facility and pattern in UNIX. 

To this end, the command line arguments to FSExec are a bit wordy and intended to be easily distinguished from the arguments used by the flow:

    fsexec -fsexec <path_to_flow_root_dir> <remaining args to first step of flow>

The fsexec arguments are filtered out from the overall argument list before passing the arg list to the first step of the flow. 

    -fsexec - path to the base directory of the flow's code (required... hm maybe we can assume current dir)
    -fsexec-work - path to the optional working direction (but you should almost always provide this)
    -fsexec-config - path to the optional config base directory
    -fsexec-input - path to the optional input base directory
    -fsexec-output - path to the optional output base directory

These arg names may be a bit too long, I might cut them down a bit


Goals

The goals of the project:

- provide a natural way to reuse small scripts / commands / utilities in atomic units
- compose those units into more complicated tasks
- use the filesystem to more naturally represent the structure and document the function of a script
- help naturally use / glue / orchestrate heterogenous execution environments, such as shell files, java programs, javascript programs, python, perl, ruby, etc. Use the strengths of each environment.
- orchestrate the execution without having to write code
- allow the natural deployment of code via github, or heck, just FTP
- using a configuration directory tree, provide facilities for naturally separating the core code from the environment/machine/host-specific configuration information. See "merging code, configuration, and input"
- as usual for these things, be useful for simple examples, but "powerful" and "flexible". I apologize for using those over-abused weasel words...
- be reasonably performant, but I'm not trying to beat raw UNIX pipe speed or compiled C++ code

Unfortunately, I'm writing the first version for the JVM... it would be nice to do some more environment-optimized version, but it was written on the JVM... It does provide decent facilities for process management combined with relatively robust threading and I/O while being fairly cross-platform across UNIX environments. If this takes off in popularity, I'd be open to a rewrite in C++ or other languages if it provides better speed. 

Merging Code, Configuration, and Input/Work/Ouput

A generally good idea is to separate code from configuration and the input it processes. FSExec accomplishes this by providing the ability to give FSExec a configuration directory tree and an input directory as well as the "code" directory tree that has all the scripts. 

The configuration directory tree contents are "merged/overlaid" with the code directory tree. The configuration directory tree then can provide host-specific or environment-specific (dev/test/prod) or whatever variation that would change where the code directory tree's scripts load input, how it processes it, etc. 

FSExec can also be invoked with an input directory location, and output directory location, and a work directory location. These and the configuration directory are not strictly required to run an FSExec flow, but they do structure the associated data needed by a well-formed FSExec flow. 

Possible Use Cases

- Test orchestration: setup, invoke, tear down
- System administration tasks (I've cron'd an autorestart flow)
- Extract/Transform/Load
- data processing flows

Other / TODO / planned features

- environment setup
- execution modes: multithreaded Map/reduce or Fork/Join processing, sequential, piped
- flow control: stop, jump, loop
- invoke subflow (workflows have this)
- error + finally
- pre + post
- exec / resume
- exotic: auto-checkout flow from github before running
- ..... multi-machine? jsch or other ssh remote processing
- document useful tools
- cool examples? 



