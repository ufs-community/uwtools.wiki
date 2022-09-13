Welcome to the Planning Documents for the workflow-tools wiki!

Table of Contents
1. [Toolbox MVP Document](#Toolbox-MVP-Document)
2. [Topic subtitle](#Topic-subtitle-1)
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