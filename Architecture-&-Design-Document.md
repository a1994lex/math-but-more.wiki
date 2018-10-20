## Purpose
This document completely describes our system at the architecture level, including subsystems and their services, tested hardware, data management, access control, and boundary conditions. This document provides a foundational guide for further implementation details all the way to an executable solution.

Note that this is a "live" document that should be incrementally expanded and refined during review.

## Audience
The audience for this document includes the chief architect and lead members in charge of the development of each subsystem.

# 1. Introduction
_The first section of the SDD is an Introduction. Its purpose is to provide a brief overview of the function of the system and the reasons for its development, its scope, and references to the development context (e.g., reference to the problem statement written by the client, references to existing systems, feasibility studies, and the RAD)._
   ### 1.1 Purpose of the system
   ### 1.2 Design Goals
   ### 1.3 Definitions, acronyms, and abbreviations
   ### 1.4 References
   ### 1.5 References
   ### 1.6 Overview
# 2. Current software architecture
_This section describes the current state of affairs, from a system insiders perspective. Particular attention and detail should be given to any portions of the current system that may be incorporated into the new one ("legacy" code)._
# 3. Proposed software architecture
_This section describes the top level software architecture for the system under development._
   ### 3.1 Overview
_The overview presents an architectural overview of the system, the "10,000 foot" perspective. AKA: the executive summary._
   ### 3.2 Subsystem decomposition
_Name the top-level subsystems comprising the system, along with a description of the responsibilities of each subsystem._
   ###  3.3 Software/hardware mapping
_Describe how subsystems are assigned to hardware and off-the-shelf components. Also list and explain issues introduced by multiple nodes and software re-use._
   ### 3.4 Persistent data management
_Describe the persistent data stored by the system and the data management infrastructure required for it. This section should include the description of data schemes, the selection of a database, and a description of the encapsulation of the database._
   ###  3.5 Access control and security
_Describe the user model of the system in terms od an access matrix. This section also describes security issues, such as the selection of an authentication mechanism, the use of encryption, and management of keys._
   ### 3.7 Boundary conditions
_List and describe the boundary conditions: startup, shutdown, and error behavior of the system._
# 4. Subsystem architectures
## 4.1 Applets
### General
### Angles
### Homography
### Robot Maze
### Translation Matrix
### Word Problems
### Negation Reflex
This app will start up with an array of randomly generated pair of integers that will be used for the round. It will finish when the problems are done or the time is up. To play again a button will be pressed to reset the array and timer.
The old problems should not be in the list (unless they are re-randomly generated).
The user should not have to click on a text field to input the number or press enter after a suitably long number has been input, it should be input automatically when a number key and the "-" key is pressed, but not when any other type of key is pressed. (this may be a hard problem).
### For each subsystem identified in section 3.2, give the
1. subsystem architecture: its design, either as a known pattern or a new design;
2. the subsystem interface or API; and (
3. a brief description of the implementation plan for the subsystem.

# 5. Identify Hard Problems


