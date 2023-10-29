# [To do:](https://github.com/edogdu/software-engineering-course/wiki/Iteration-4:-Design#to-do)
1. Complete Software Design Ddocument (SDD) (below) and submit a PDF copy to Blackboard,
2. Continue implementation,
* Actively use GitHub for (a) source code development, (b) project management, (c) issue resolution. These will be graded according to individual team members' activity and participation.
* Update wiki pages for requirement and design changes during development.
* Make sure that your design and implementation are synced.
## [System Design Document (SDD)](https://github.com/edogdu/software-engineering-course/wiki/Iteration-4:-Design#system-design-document-sdd)
1. Introduction
* Purpose of the system
* Design goals
* Definitions, acronyms, and abbreviations
* References
* Overview
2. Current software architecture
* Explain the existing system (if you do not have, skip).
3. Proposed software architecture
* Overview
* Subsystem decomposition
A [UML Package Diagram](https://www.uml-diagrams.org/package-diagrams-overview.html) to depict the packages or subsystems in your system.
* Hardware/software mapping
A [UML Deployment Diagram](https://www.conceptdraw.com/examples/online-shopping-hardware-software-mapping) to depict what software components are deployed on what kind of hardware components.
* Persistent data management
A database model such as [Entity-Relationship Diagram](https://drawio-app.com/entity-relationship-diagrams-with-draw-io/) ([video](https://www.youtube.com/watch?v=lAtCySGDD48)) or a [NoSQL data model](https://docs.mongodb.com/manual/core/data-modeling-introduction/).
* Access control and security
Access matrix, which users access which parts of the software.
* Global software control
Describe how the global software control is implemented. In particular, this section should describe how requests are initiated and how subsystems synchronize. This section should list and address synchronization and concurrency issues.
* Boundary conditions
List and describe the boundary conditions: startup, shutdown, and error behavior of the system.
4. Subsystem services
UML Class Diagram for each subsystem in 3.ii
* Glossary
### Appendix. Project Plan

* Project tasks (product backlog) and time needed to implement with a deadline.