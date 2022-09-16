# Welcome to the Planning Documents for the workflow-tools wiki!

## Table of Contents
1. [Toolbox MVP Document](#Toolbox-MVP-Document)
2. [Component Configuration Management - UFS Weather Model](#Component-Configuration-Management---UFS-Weather-Model)
3. [Topic subtitle](#Topic-subtitle-2)


# Toolbox MVP Document
## Overview
The Unified Workflow is creating a toolbox of standalone tools that can be applied to common technical challenges faced in the implementation of any numerical weather prediction workflow. These tools will be Python-based and will follow modern best practices to determine design and interoperability. Taking this approach, the team will be able to deliver tools on a semi-regular cadence in an effort to add value for UFS Apps as early as possible in the development cycle.

## Users
* UFS Apps Teams: global_workflow, SRW, HAFS, UFS Weather Model
* UW Team

## The UW Toolbox
The tools that the UW Team plans to prioritize over the next several PIs aim to simplify and unify the approach to the general problems (listed below) faced by users of NWP systems. Here are a few of high-level requirements of such a tool box.

### Requirements
General requirements for all tool are as follows. Specific requirements for each tool are specified in the next section.

* Each tool has its own user interface.
* Each tool follows Python standards and design best practices for object-oriented coding. This includes, but is not limited to
  * PEP-8 standards as checked by pylint
  * DRY Principle
  * Separation of Concerns
  * Composition Over Inheritance
  * YAGNI
  * SOLID
* Each tool can be called as a utility from existing bash and Python scripts in workflows.
* Only approved 3rd-party libraries will be adopted, and must be installable via pip (for NCO use)
* Documentation should be included with each tool. 
* Each tool is thoroughly tested by unit and functional tests.
* Tools must interact with a variety of methods of configuration, including global environment variables from the user's shell.
* Each tool fails, as necessary, with informative user feedback, and exits with 0 exit status when successful.
* Each tool performs appropriate logging at various levels – debug, log, quiet, etc.

### The Tools
* Model configuration management
  * These tools will give users the ability to treat configuration files as templates (using Jinja2-type templating) or in the case of dictable (stored in key/value pairs) configuration files, take full control over the key/value contents by providing any key/value pair to update, add, or remove settings to meet their needs.
  * The existing UFS Weather Model configuration files are summarized here: [UFS Weather Model Configuration File Types](https://confluence-epic.woc.noaa.gov/display/UW/UFS+Weather+Model+Configuration+File+Types?src=contextnavpagetreemode).
  * Benefits
    * Apps can source configuration files directly from the UFS Weather model regression tests, reducing the overhead with maintaining copies in App code
    * All configuration settings can be stored in a single language (YAML is the standard), reducing need for users to learn which syntax to use for which type of configuration data.
* Schema tool for configuration validation
  * This tool will provide the basic infrastructure for using the 3rd-party Schema package to validate that a given configuration file meets the needs of a given Schema-enabled tool. For a component to be Schema-enabled, it will need to provide it's requirements for each of its configuration options in a Python data file that defines acceptable entries, data types, bounds checking, etc.
  * Benefits
    * Users can perform cheap sanity checks to see whether their configuration file should work with the tool that is being configured
    * When applied to the model configuration files, no model compilation would be required, and no HPC resources would be required.
    * Unifies the approach for validating the configuration of any tool in the UW Toolbox.
* Batch job card creation
  * This tool enables a user to generate a job card as configured by the Application system.
  * Benefits
    * Users of Rocoto-based systems can readily provide "sandbox" cases to colleagues for easier debugging, along with a job submission script identical to settings used by Rocoto. 
    * Provides a unified approach to build these files for Apps that do not use Rocoto.
* Data ingest
  * Along with a file mover that knows how to move files between various common data archives (disk, HPSS, NODD, cloud storage, FTP, etc.), this tool will interface to a database (not necessarily relational) of the known file locations for data needed by UFS Applications.
  * Benefits
    * Unifies the language around how external data is retrieved
    * Unifying the knowledge base of common datasets reduces the maintenance.
    * Testing data retrieval can be decoupled from workflow tests, reducing HPC resources needed to test end-to-end applications.
    * Decouples dataset definition from tooling for easier user interactions.
* Workflow definition creation
  * Several workflow engines are used among the UFS Apps (ecFlow, Rocoto, and cylc), each communicating data related to user account settings, platform settings, resource requirements, and task dependencies in different languages. This tool will interface a common definition of such information (YAML is standard) into the necessary files for running a workflow with the desired engine.
  * Benefits
    * Reduced overhead in learning nuances of different workflow engines.
    * Ease of switching between workflow engines for the same App (often required in R2O transition)
* Run scripts
  * This set of tools unifies the way in which each app runs a given UFS component (weather model, GSI, pre-processing, etc.). 
  * Should be designed around the concepts of strict, contractual interfaces and flexible configuration.
  * Benefits
    * Can be replaced one-by-one without impact to existing workflows (requires an appropriate user interface, and following the NCO-required J-Jobs/ex-script relationships)
    * Unification of run scripts (in addition to unification of configuration) provides the same look and feel throughout all UFS Apps.
    * Provides a foundation for interchangeable parts when coupled with the standardization of component configuration.

## Basic Tool Design
Many of the standalone tools will follow a very basic and similar design pattern as in the diagram below. In most cases, a user might provide some template or base file, this could be a template or namelist for the configuration management, a YAML file of known data locations for data retrieval, or a YAML file for defining a default cold start workflow. For batch job card creation, this file wouldn't even be necessary.

The user will need to provide a Configuration Object (a Python dictionary) for all tools, and this will be standardized through the use of an interface that builds the dictionary from a variety of sources – a dictable file(s), user environment variables, and command-line arguments.

Once the user provides the desired Configuration Object and optional "base" file, the tool would parse the file, gather any configurables from it or from it's knowledge base of required configurables, and validate that the Configuration Object provided the necessary ones. Then it would render the necessary output (in memory) and provide an option to write the result to a file.

![Template Tool - Generic Tool Design](https://user-images.githubusercontent.com/75045865/189931243-b2687ef2-dd85-4206-87b7-7596fa7a414c.png)

### User Interface
The tools that follow this design will attempt to standardize the command line arguments. They will almost always need these common arguments:

* -i, -input to describe the input template or base file
* -o, -output to describe the path to the output file
* -c, -config to indicate path(s) to an input config file
* -s, -schema to describe any additional validation or defaults file
* --dry-run to write the result to standard out. do not write to output
* config.[key]=value positional arguments to specify command-line arguments that should be wrapped into the Configuration Object
* -h, help

## Goals and Milestones
### PI 6 (Mid Sep - Mid Nov 2023)
* Complete development on Stage II model configuration management tool
* Add UI to batch job card creator and file mover
* Complete development for file mover classes to include interfaces for URL, S3 buckets, and HPSS
* Add data location definitions for use with file mover 
* Prepare model configuration management tool for release

### PI 7 (Mid Jan - Mid Mar 2023)
* Begin work on validation framework
* Begin work on workflow definition creation
* Release tools for model configuration management, file mover, and batch job creator
* Incorporate tools into UFS Weather Model and Short Range Weather App






# [Component Configuration Management - UFS Weather Model](https://confluence-epic.woc.noaa.gov/display/UW/Component+Configuration+Management+-+UFS+Weather+Model)
Many components of UFS Applications are compiled Fortran codes and are configured with [Fortran namelists](https://cyber.dabamos.de/programming/modernfortran/namelists.html) – a set of key/value pairs of data organized into sections. These namelists are often generated by the configuration layer or run-time scripts of an application, depending on the data that is required. In this stage of development, we will focus on the needs of the UFS Weather Model, but keep in mind the requirements of other UFS components.

There is a clear "value add" if the UFS Apps can pull their “single source of information” from a set of namelists (and other config files) that have been tested via the regression tests of the component code. The goal is to provide unified, Python-based tools that would allow the UFS Apps to couple their namelist generation steps directly to those tested in the regression tests. This should reduce the duplication of effort (and information) kept in the workflow scripts and in the regression tests. It should also reduce the amount of time spent in managing changes to the configuration files when updating to newer versions of the UFS Weather Model. 

In the next sections, the management of namelists for the UFS Weather Model will be outlined. The regression test suite in the model repository, and each of the UFS Apps manages the namelist differently.

## UFS Weather Model
The regression test suite in the model is a bash-based system that calls on the [atparse](https://github.com/ufs-community/ufs-weather-model/blob/develop/tests/atparse.bash) utility to fill in flat namelist templates such as [tests/parm/control.nml.IN](https://github.com/ufs-community/ufs-weather-model/blob/develop/tests/parm/control.nml.IN) from values exported as environment variables. There is a set of ~26 namelist templates at the time of writing. The environment variables are set in corresponding bash test files like [tests/control](https://github.com/ufs-community/ufs-weather-model/blob/develop/tests/tests/control). The template is set to use the @[] string to indicate that the value should be replaced with a value set by an environment variable. The same templating mechanism is use for generating a whole variety of configuration files slurped in by the model at run time, depending on the specific application, configuration, and coupling status of the model. There is a need for each of these to be managed, and will require separate discussions about their requirements individually.

What happens if an environment variable does not exist?

The `atparse` utility contains a test function, but it is unclear whether it is routinely run as a part of test automation.


## HAFS
The HAFS repository maintains 4 namelist templates for global and regional experiments and their nests under the [parm/forecast](https://github.com/hafs-community/HAFS/tree/develop/parm/forecast) directories. Similarly to the templates in the ufs-weather-model regression test suite, these templates use the @[] string to fill in values from environment variables with atparse at runtime. This instance of atparse is kept as a copy of the (assumed) original and is named [ush/hafs_atparse.sh](https://github.com/hafs-community/HAFS/blob/develop/ush/hafs_atparse.sh) in the HAFS repository.

It is unclear whether [ush/hafs/namelist.py](https://github.com/hafs-community/HAFS/blob/develop/ush/hafs/namelist.py) is used to parse a namelist. It seems that the namelist.py tool recreates some of the functionality of the [f90nml](https://github.com/marshallward/f90nml) Python package, and does not appear to have unit tests.


## MRW
The [Global Workflow](https://github.com/NOAA-EMC/global-workflow) manages the FV3 namelist natively in bash. The contents of the namelist are defined as a string in [ush/parsing_namelists_FV3.sh](https://github.com/NOAA-EMC/global-workflow/blob/develop/ush/parsing_namelists_FV3.sh) and values (along with defaults) are set via bash environment variables. Groups of key/value pairs (not necessarily limited to fortran namelist groups) are set based on workflow-level flags (e.g., IAU, coupled chemistry, stochastic physics, etc.) to build out a full namelist for the specific configuration of the GFS or GDAS. The resulting string is piped to a namelist file in the appropriate working directory. Defaults are set via the standard bash methods of setting defaults for when specific environment variables have not been set.


## SRW
The SRW App manages namelists in the external repository [regional_workflow](https://github.com/ufs-community/regional_workflow) using a standalone Python tool called from bash, [ush/set_namelist.py](https://github.com/ufs-community/regional_workflow/blob/develop/ush/set_namelist.py), that leverages the f90nml package along with pyYAML to ingest a default namelist as a dictionary data structure, [ush/templates/input.nml.FV3](https://github.com/ufs-community/regional_workflow/blob/develop/ush/templates/input.nml.FV3) and applies changes to the dictionary as they are described in the YAML file, [ush/templates/FV3.input.yml](https://github.com/ufs-community/regional_workflow/blob/develop/ush/templates/FV3.input.yml). Each of the YAML sections is named for a set of physics to be used in the configuration. The YAML tracks only changes to the default, reducing required duplicated information common to all or many SRW configurations.

The set_namelist.py tool also provides options to ingest two namelists (ordered or not) and output the differences between them, as well as ingest a YAML and create a namelist from it.


## Requirements
* The tool must have the ability to treat an input file as a flat template file to fill in templated fields from environment variables.
* The tool must have the ability to treat an input file as a configuration file and fill in templated fields from environment variables or configuration settings.  
* The tool must be callable from bash scripts.
* The tool must be sufficiently fast and efficient as to not add significant computational overhead to the scripts employing it.
* The necessary 3rd party packages must be supported on Tier 1 platforms as part of spack stack.


## Staged Approach to Adding Functionality
### Stage 1: Transition to a python tool that leverages Jinja2 as templating language.
This stage essentially just replaces the use of the atparse utility in the regression test suite with the equivalent Python + Jinja2 tool that parses flat files and substitutes values in the necessary strings. This can be applied to all types of files that are currently templated with atparse .

This step does not provide a significant "value add" as it only provides a Python avenue to do the same thing that was previously handled by atparse . It will, however, provide a gateway to the Python tools that come in future feature enhancements of a namelist managing tool and strategy.

This approach is the least disruptive in terms of transitioning to a Python-based tool for templating in the model regression test suite. Given that none of the existing users are coupled to the namelists and configuration files in the regression test framework of the model, this stage should not provide any disruptions to model users.

### Stage 2: Provide a tool that parses the namelist "templates" tested in ufs-weather-model tests
This extension to a namelist management tool will enable a user (e.g., one of the UFS Apps) to read in a namelist stored in the regression test suite and either fill in the Jinja templates the same way they are filled in by the regression tests, AND/OR overwrite any fields that exist with values provided by their specific configuration. The additional Python package [f90nml](https://github.com/marshallward/f90nml) enables Python to parse a namelist file as a Python dictionary data structure. When namelists are ingested as data-structures, users have a more flexible way to edit any item in a namelist. This freedom comes with caveats – the flexibility associated with adding key/value pairs to a namelist raises the potential for namelists to be incompatible with model.


#### **Advantages:**
##### **Couple with tested configure files**
Users can directly couple with namelists managed in the regression suite to benefit from using tested configurations, while maintaining independence from adopting the variables necessary in the templated variables adopted by the regression suite, or the method by which it's filed in. For example, in the model namelist template, all values are filled in from capitalized environment variables of the same name:

```
&atmos_model_nml
    blocksize = 32
    chksum_debug = .false.
    dycore_only = .false.
    ccpp_suite = '{{ CCPP_SUITE }}'
/
```

The user can either choose to set environment variables with this name (e.g., `export CCPP_SUITE='FV3_GFS_v16'`), or can provide a dictionary-based configuration data structure matching the name of the key to be updated. Here's an example of a YAML file that would allow a user to fill in any settings that they may want to change given a "templated" namelist configuration file. 

```
atmos_model_nml:
  ccpp_suite: 'FV3_GFS_v16'
  blocksize: 48
```

Which should result in the following namelist section as intended:

```
&atmos_model_nml
    blocksize = 48
    chksum_debug = .false.
    dycore_only = .false.
    ccpp_suite = 'FV3_GFS_v16'
/
```

A similar argument can be made for any type of data file that has a parser relating its contents to a data structure in Python...YAML (and YAML like), JSON, Fortran, INI, etc.

##### Tooling to help compare namelists
This tool could easily be fitted with a capability to compare two namelists to provide an accurate account of differences. This is extremely useful when questions arise like "your namelist works, why doesn't mine?" and to address the difficulty that can come with comparing namelists between users who use inconsistent ordering of namelist entries. 

#### **Disadvantages:**
* While this method provides a more flexible way to couple configuration files with those tested in the regression suite, any modifications that are not  tested are prone to failing the internal validation checks when the model is run.
* Any key/value pairs kept in the users' spaces are subject to the same code maintenance overhead currently required of maintaining full namelists – they must check that entries remain consistent with those that are tested as part of the model regression test suite. These tests, however, become much cheaper when the user can write tests that compare the keys/values generated by UFS App scripts are consistent with those included in tested namelists. Reports like "your namelist contains 3 keys not contained in the regression test" could help code managers drill down to the source of problems earlier and with less frustration.


### Stage 3: Provide some mechanism of namelist validation.
This is the toughest of all. Each section of the model namelist is ingested in disparate portions of the model, from the dycore to the various physics packages and beyond. The namelist modules that read the namelist sections may give insight about the names of expected variables, or variable type, but the range checking and logic associated with each entry is scattered throughout the code, and can be triggered as a function of compile time or run time switches.
There seem to be two schools of thought on approaching this problem, and the stakeholder community has much discussion ahead about the eventual outcome of validating namelists in a standard way. The first hinges on collecting all of this information (variable names, types, and value bounds) into a single database of sorts outside the model, duplicating a LOT of information – a serious violation of the basic DRY (Don't Repeat Yourself) coding principle. The second school of thought is to somehow gather the information necessary from the the source code itself to be able to separate model validation from the execution of the model, a path that will likely take a huge refactoring of many of the constituent modules under the ufs-weather-model umbrella.
Given that one of these two methods could be viable in terms of defining the rules and regulations required of each entry in a namelist in the scope of Python memory, we would have a very valuable mechanism by which to validate namelists (and potentially several other types of configuration files) without the use of HPC resources.

## Outstanding Concerns and Questions
If we template everything in the configuration of an experiment, that just kicks the can to a different type of file where we keep the information about parameters that define an experiment.
Where and how do we manage the sections of the configure files certain subsets of users care about. For example, settings for HAFS that enable multiple moving nests are not necessary to the generation of configuration files for Global or SRW workflows.