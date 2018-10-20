## Purpose
This document completely describes our system at the architecture level, including subsystems and their services, tested hardware, data management, access control, and boundary conditions. This document provides a foundational guide for further implementation details all the way to an executable solution.

Note that this is a "live" document that should be incrementally expanded and refined during review.

## Audience
The audience for this document includes the chief architect and lead members in charge of the development of each subsystem.

# 1. Introduction
_We will now provide a brief overview of the function of the system and the reasons for its development, its scope, and references to the development context (e.g., reference to the problem statement written by the client, references to existing systems)._
   ### 1.1 Purpose of the system
   Promote self-driven and lifelong learning by helping kids develop a rewarding sense of mastery of math concepts and autonomy in their math (and math discovery) skills.

   We hope to meet the demands of this scope through creating an open source system gallery that engages students in math activities that are applicable to the student's current math curriculum.
   ### 1.2 Design Goals
  - Provide a simple user experience of applets alongside a lightweight server.
  - Use well thought of names for files and classes, and describe all JavaScript objects using flow types.
  - Create a robust system to allow for easy addition of applets in the future.
  - Engage in good system design principles such as:
   - Minimize duplication of code
   - Use of composition rather than inheritance
   - Create classes with well-defined properties and states
  [//]: # (End List)
   ### 1.3 Definitions, acronyms, and abbreviations
   #### Applets
   Accessed by a route from the homepage of the client system, an applet encompasses a principle in math and engages a student in a unique application of that principle. The system primarily depends on several independent applets.

# 2. Proposed software architecture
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
# 3. Subsystem architectures
### For each subsystem identified in section 3.2, give the
1. subsystem architecture: its design, either as a known pattern or a new design;
2. the subsystem interface or API; and (
3. a brief description of the implementation plan for the subsystem.

# 4. Glossary
_A glossary of all entities defined and used in the software, to ensure consistency in the design and implementation._
