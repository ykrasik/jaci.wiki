# Structure
This is the general structure of Jaci:

[[images/structure.png]]

### Command Hierarchy Definition
The [CommandHierarchyDef](https://github.com/ykrasik/jaci/blob/master/jaci-core/src/main/java/com/github/ykrasik/jaci/hierarchy/CommandHierarchyDef.java) is an intermediate object, constructed from Command Definition Classes (classes with annotated methods) using a [ReflectionClassProcessor](https://github.com/ykrasik/jaci/blob/master/jaci-core/src/main/java/com/github/ykrasik/jaci/reflection/ReflectionClassProcessor.java).  

The idea is to have a re-usable hierarchy of commands that can be used in many implementations.  
Each implementation (CLI/GUI) processes this CommandHierarchyDef and creates an implementation-specific CommandHierarchyDef. 

### CLI Command Hierarchy
The [CLI Command Hierarchy](https://github.com/ykrasik/jaci/blob/master/jaci-cli-core/src/main/java/com/github/ykrasik/jaci/cli/hierarchy/CliCommandHierarchy.java) is a CLI-specific Command Hierarchy that uses CLI-specific directories and commands.  
It is used by the CLI Implementation. 

### CLI Implementation
A general, platform-independent implementation of a CLI.  
Requires platform-specific Service Provider Interfaces ([CliOutput](https://github.com/ykrasik/jaci/blob/master/jaci-cli-core/src/main/java/com/github/ykrasik/jaci/cli/output/CliOutput.java), [CommandLineManager](https://github.com/ykrasik/jaci/blob/master/jaci-cli-core/src/main/java/com/github/ykrasik/jaci/cli/commandline/CommandLineManager.java)) in order to be complete.

### Platform-Specific CLI Implementation
A CLI implementation for a specific platform.  
For example, [LibGdxCli](https://github.com/ykrasik/jaci/blob/master/jaci-libgdx-cli/src/main/java/com/github/ykrasik/jaci/cli/libgdx/LibGdxCli.java)