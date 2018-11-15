# Conceptual Overview
"Math, But More" will be a web app that provides a library of games and interactive demos illustrating how mathematics concepts apply to real-life situations/careers.
## Behavioral Design Goals
* Main Goal: **Promote self-driven and lifelong learning** by helping kids develop a rewarding sense of mastery of math concepts and autonomy in their math (and math discovery) skills.
* Keep the users engaged in the app 
  * Teachers shouldn't have to convince their students to use it!
  * Employ [Nir Eyal's Hook Model](https://www.startupgrind.com/blog/how-to-use-the-hooked-model-to-turn-your-product-into-a-habit/) to keep users engaged
    * Appeal to kids' desire for entertainment (Trigger)
    * Be extremely intuitive and easy to use (Action)
    * Actually be entertaining to use (Reward)
    * Clearly indicate the students' achievements (Investment)
    * Appeal to newfound sense of mastery and autonomy (Internal Trigger)
* Promote [perceived self-efficacy](https://www.uky.edu/~eushe2/Bandura/Bandura1993EP.pdf) and sense of mastery
  * Write copy-text to promote curiosity and discovery (e.g. in applet descriptions)
  * Write copy-text to promote growth mindset and perceived self-efficacy (e.g. upon user success _or failure_ within an applet)
# Functionality & Characteristics
## General
* Will follow [Material Design](https://material.io/) guidelines (with occasional justified digression, e.g. avoiding Material Design's infatuation with [mystery meat icons](https://medium.freecodecamp.org/material-design-and-the-mystery-meat-navigation-problem-65425fb5b52e))
* Color scheme:
  * Primary app color (for app bar, buttons, etc.): [#00206F](https://www.color-hex.com/color/00206f) (dark blue)
  * Secondary colors: (for tags, accents, etc.): [#AAFF66](https://www.color-hex.com/color/aaff66) (light lime green), [#FFCC66](https://www.color-hex.com/color/ffcc66) (light orange)
    * Some accents will be done using a gradient between the two secondary colors
* UI design will follow Mortensen's Law:
   > The number of steps required to perform an action should be inversely proportional to the frequency with which that action is taken.
## Landing Page
* Simple list of applets available at this time.
  * Later on, we will add a landing page which allows a user to choose a grade level, and from there direct the user to the simple list of applets, only providing the applets needed for the user's grade level)
* Page stores selection in cookie and assumes that selection on future visits
* [Hero image](https://uxplanet.org/images-that-dont-stink-how-to-choose-pictures-for-a-landing-page-391a05ebde73)? (App mascot?)
* Testimonials / Reviews / Acclaim from real teachers
* Link to "About" page
## Applets List
* [Card](https://material.io/design/components/cards.html) for each applet
  * Thumbnail
  * Description
  * Subject(s) (click => shows only apps with that subject)
  * Type ("Game" or "Applet") (click => shows only apps of that type)
  * "Play"/"Launch" button
* Sidebar
  * Option to change selected age range (updates cookie accordingly)
  * Link to "About" page
## Applet Pages
* Applet
* Instructions
* Sidebar
### Word Problems
Provides procedurally-generated parametrized word problems in different subjects.
### Homography
An interactive demonstration of [homography](https://en.wikipedia.org/wiki/Homography_(computer_vision)), as well as an explanation of how it is used in computer vision.
### Transformation Matrices
An interactive demonstration of simple transformation matrices as they apply to various shapes. The user can change the matrix that is applied and the shape to which it is applied, and see the result in real-time.
### Programmable Robot
A game in which the user programs a robot to get through a (concrete, not abstract) maze.
### angles.yum
A game in which the user controls a segment of a circle with its angle value listed, and must "consume" other angles to reach exactly 360 degrees (and then 720, etc).
### Negation Reflex
This is a mini-game that encourages the user to do math that involves negative numbers quickly. The numbers are randomly determined and placed in text boxes. The user tries to answer 10 problems in a short period of time. 
# Milestones
## 12 November
* [Applets list page](#applets-list) completed 
* Four applets completed (see [descriptions](#applet-pages))
## 10 December
* [Landing page](#landing-page) completed 
* All six applets completed, with the first four being polished (i.e. better styling, and user experience flow) (see [descriptions](#applet-pages))
# Technologies & Tools
## Frontend (General)
* React
  * Maybe [MUI](https://www.muicss.com/docs/v1/css-js/customization) or [Material-UI](https://material-ui.com/)
* [Flow](https://flow.org/en/) or [Prop-types](https://www.npmjs.com/package/prop-types) (for enforcing stronger variable types)
* Redux
* [LESS](http://lesscss.org/)
* [Prettier](https://github.com/prettier/prettier) (for code styling)
## Backend (General)
* Amazon Web Services
* NodeJS
## Applets
### Word Problems Applet
* A map of questions with the keys being the questions and the data on the other end being the answers
* Looking for an API of word problems, as that would be more dynamic and less work but we've had no such luck so far
* Might just scrape problems from an open textbook (like [this](https://open.umn.edu/opentextbooks/textbooks/algebra-and-trigonometry) or [this](https://open.umn.edu/opentextbooks/textbooks/college-algebra-2015) or [this](https://open.umn.edu/opentextbooks/textbooks/college-trigonometry) and parametrize them
  * In this case, we'd store the problem description, ranges for the parameters, and the parametric solution in a JSON file. We could store the parametric solution as a string containing Javascript, and evaluate it using `eval()`
### Back-Mapping / Homography Applet
* [React DnD](https://github.com/react-dnd/react-dnd) (drag and drop library for React)
* a homography algorithm (basically its photoshop in 3D) it requires matrix manipulation on 3 counts (interpolation, backwards mapping, and geometric testing)
* the focus will only be on .jpg images as the biggest amount of work is converting an image to a matrix; the matrix math can be done with the math.js library in react
### Transformation Matrices Applet
* this is similar to the homography applet in terms of critical functionality, however the focus for this is rotating, translating, and scaling an image
* There are no limits to the degree an image can be manipulated, however the image is bound to an SVG path frame.
### Programmable Robot in Maze Applet
* Velocity, time, and angle projections will be input for programming a robot through a given path with user-created JS and widgets.
* This applet is perhaps the most different form the other applets, because it is run on a game engine featuring PixieJS which utilizes WebGL for animations and graphics.
* This code is currently incompatible with the react app we are implementing so it will be run on a separate endpoint and viewed in an iFrame on the react app.
### Angles.yum Applet
* Mouse hover detection over a game board triggers the movement of a dynamic growing pie chart image.
* Game pieces will be added to the board randomly, which are angle measurements in both degrees and radian.
* As angles are eaten by the piechart, the pie chart grows accordingly.
* An algorithm will be implemented that will determine target angles that the pie chart must achieve, and points will be awarded. 
### Negation Reflex
* This has to do with adding and subtracting numbers that may or may not be negative, its a confusing concept for middle schoolers
* Allows users to input an answer to the problem given and then compare the results with the correct answer.
# Other
## Optional fancy features
* [App Mascot](https://medium.com/@rick.enrico/how-a-brand-mascot-can-make-your-business-more-personable-24320364a635)? 
* A way to filter applets
  * An anthropomorphized calculator named "Clicky"
## What We're NOT Building
* An "edutainment" games site (e.g. CoolMathGames)
* A social network
* An app with a teacher-side interface
