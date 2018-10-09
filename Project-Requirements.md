# Project Requirements
## Conceptual Overview
### Summary
"Math, But More" will be a web app that provides a library of games and interactive demos illustrating how primary-school mathematics concepts apply to real-life situations/careers.
### Behavioral Design Goals
* Main Goal: **Promote self-driven and lifelong learning** by helping kids develop a rewarding sense of mastery of math concepts and autonomy in their math (and math discovery) skills.
* Keep the users engaged in the app 
  * Teachers shouldn't have to convince their students to use it!
  * Employ [Nir Eyal's Hook Model](https://www.startupgrind.com/blog/how-to-use-the-hooked-model-to-turn-your-product-into-a-habit/) to be engaging and (productively) habit-forming 
    * Appeal to kids' desire for entertainment (Trigger)
    * Be extremely intuitive and easy to use (Action)
    * Actually _be_ entertaining to use (Reward)
    * Indicate the students' past achievements (Investment & Reward)
* Promote [perceived self-efficacy](https://www.uky.edu/~eushe2/Bandura/Bandura1993EP.pdf) and sense of mastery
  * Write copy-text to promote curiosity and discovery (e.g. in applet descriptions)
  * Write copy-text to promote growth mindset and perceived self-efficacy (e.g. upon user success _or failure_ within an applet)
## Functionality & Characteristics
### General
* Will follow Material Design guidelines (with reasonable digression, e.g. to avoid [mystery meat icons](https://medium.freecodecamp.org/material-design-and-the-mystery-meat-navigation-problem-65425fb5b52e))
* Primary app color (for app bar, buttons, etc.): 
### Landing Page
* Grade range selection
  * Page stores selection in cookie and goes straight to that page on future visits
* Hero image? (App mascot?)
* Testimonials / Reviews / Acclaim from real teachers
### Applets List
* Cards for each applet
  * Thumbnail
  * Description
  * Subject(s) (click => shows only apps with that subject)
  * Type ("Game" or "Applet") (click => shows only apps of that type)
  * "Play"/"Launch" button
* Sidebar
### All Applet Pages
* Applet
* Sidebar
## Technologies & Tools
### Frontend (General)
* React
* FlowTypes (for enforcing stronger variable types)
* Redux
* LESS
* Prettier (for code styling)
### Backend (General)
* Amazon Web Services
* NodeJS
* FlowTypes (for enforcing stronger variable types)
### Word Problems Applet
* Find a word problem API?
### Back-Mapping / Homography
* React DnD (drag and drop library for React)
* Finn's homography algorithm
### Transformation Matrices
### Programmable Robot in Maze
### Angles.yum
## Other
### Optional fancy features
* App Mascot? 
  * An anthropomorphized calculator named "Clicky"
### What We're Not Building
* An "edutainment" games site (e.g. CoolMathGames)
* A social network
* An app with a teacher-side interface