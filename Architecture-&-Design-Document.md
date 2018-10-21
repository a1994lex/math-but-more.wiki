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
   ### 1.3 Definitions, acronyms, and abbreviations
   #### Applets
   Accessed by a route from the homepage of the client system, an applet encompasses a principle in math and engages a student in a unique application of that principle. The system primarily depends on several independent applets.

# 2. Proposed software architecture
_This section describes the top level software architecture for our system under development._
   ### 2.1 Overview
   The software proposed is a simple web gallery where teachers may direct their students to visit and explore different math activities designed to help the students mentally process and enjoy math concepts being learned at their grade level. For the initial system, version 1.0, the results and data of our system applets will not provide any persistent data for a user model.
  ### 2.2 Subsystem decomposition
  #### Client
   - Applets
      - Angles
      - Homography
      - Robot Maze
      - Translation Matrix
      - Word Problems
      - Negation Reflex
   - Homepage
      - Organization
   - Redux Store
  #### Server
   - AWS

   ### 2.4 Persistent data management
   For version 1.0 there will be no persistent data, and therefore the system will not need persistent data management. We won't use a database. We hope that with more time, for version 2.0 we will be able to design a database model with a user table and a class table.
   ###  2.5 Access control and security
   The system is currently being developed in a public repository on [GitHub](https://github.com/a1994lex/math-but-more), where any additions to the master branch must be reviewed by at least one other collaborator.


# 3. Subsystem architectures
## 4.1 Applets
_Applets define the user experience and each is independently designed with our system goals in mind._
### 4.1.1 Angles
#### Requirements
- React-Spring: To show animations in the game component.
- Problem Generator: To generate random radian additions
- Svgs: To represent the gameboard and the game pieces
#### Breakdown:
The Game is comprised of one main svg 'game board' which the user can hover their mouse across in order to determine where there game piece (the pie shape) travels. The pie svg will dynamically change as it eats 'radian' and 'degree' game pieces. This will be done by splitting the applet into key components such as PieShape, Board, GameProblem, and GamePiece relying on a the state of the Game component.
#### Wireframe
[[images/angles-wireframe.png]]
### 4.1.2 Homography
#### Requirements
- Math.js: to complete all the matrix multiplication
- A checker for .jpg files
- A converter from .jpg to matrix and back
#### Breakdown:
The applet will take an image that is given to it, confirm that it is a .jpg as that is all it is meant to handle.  Then convert the image to a matrix and apply interpolation, backwards mapping, and geometric tests on it to move that image into a second image (similar to Photoshop but 3 dimensional)
[[images/homography.jpg]]
### 4.1.3 Robot Maze
#### Requirements
- A game engine
- 3d graphics animation that adjust for position
- an event loop that updates with every position change and contains game logic
#### Breakdown:
The applet will contain an avatar that can move in 4 directions and must traverse a maze they are located in to the end.  They will have an overhead view to traverse properly
[[images/mazeGame.jpeg]]
### 4.1.4 Translation Matrix
#### Requirements
- Math.js for matrix multiplication
- A checker for .jpg files
- a converter from .jpg to matrix and back
#### Breakdown:
The applet with take an image given to it along with parameters for translation, scaling, and rotation.  Then it will convert the image to a matrix and apply the parameters; outputting the results to screen for the user to see
[[images/matrixTransforms.jpeg]]
### 4.1.5 Word Problems
#### Requirements
- Possibly an API for the word problems
- If we can't find an API, the applet will draw from a selection of word problems drawn from open math textbooks (like [these](https://open.umn.edu/opentextbooks/subjects/7)). The word problems will be parametrized and stored in JSON, along with parametric solutions stored as strings containing JSON functions. When the program selects a problem from this JSON problem set, it'll generate random parameters and run the parametric solution on those parameters to find the correct answer, and will compare the students' input to this calculated value
#### Breakdown:
A random word problem will be generated when a student goes to this screen and then attempts to solve it.  If the student needs more help solving the problem, suggestions and tips will appear.
### 4.1.6 Negation Reflex
This app will start up with an array of randomly generated integer pairs that will be used for the round. It will finish when the problems are done or the time is up. To play again a button will be pressed to reset the array and timer.
The old problems should not be in the list (unless they are re-randomly generated).
The user should not have to click on a text field to input the number or press enter after a suitably long number has been input, it should be input automatically when a number key and the "-" key is pressed, but not when any other type of key is pressed. (this may be a hard problem).
[[https://drive.google.com/file/d/1cPmhUswtPj3ZJKwvGLdZXyTSX1cU1Xm5/view?usp=sharing]]
# 4. Glossary
_A glossary of all entities defined and used in the software, to ensure consistency in the design and implementation._
# 5. Identify Hard Problems
- One difficulty I foresee is converting images to matrices as there are very few resources for doing so in JavaScript.
- An API that has word problems we can use would be nice, but as of yet we have not found one.
