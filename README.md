# *GreenDrop* Development Report

Welcome to the documentation pages of _GreenDrop_!

This Software Development Report, tailored for LEIC-ES-2024-25, provides comprehensive details about _GreenDrop_, from high-level vision to low-level implementation decisions. It's organised by the following activities.

* [Business modelling](#business-modelling)
  * [Product Vision](#product-vision)
  * [Features and Assumptions](#features-and-assumptions)
  * [Elevator Pitch](#elevator-pitch)
* [Requirements](#requirements)
  * [User stories](#user-stories)
  * [Domain model](#domain-model)
* [Architecture and Design](#architecture-and-design)
  * [Logical architecture](#logical-architecture)
  * [Physical architecture](#physical-architecture)
  * [Vertical prototype](#vertical-prototype)
* [Project management](#project-management)
  * [Sprint 0](#sprint-0)
  * [Sprint 1](#sprint-1)
  * [Sprint 2](#sprint-2)
  * [Sprint 3](#sprint-3)
  * [Final Release](#final-release)

Contributions are expected to be made exclusively by the initial team, but we may open them to the community, after the course, in all areas and topics: requirements, technologies, development, experimentation, testing, etc.

Please contact us!

Thank you!

* Carolina Ferreira (up202303547@up.pt)
* Constança Ferreira (up202306850@up.pt)
* Francisco Tomaz (up202309456@up.pt)
* Maria Inês Pinho (up202306659@up.pt)
* Narciso Barroso (up202305431@up.pt)

> 2LEIC03T3 - ES 2024/25

---
## Business Modelling

Business modeling in software development involves defining the product's vision, understanding market needs, aligning features with user expectations, and setting the groundwork for strategic planning and execution.

### Product Vision

Our app promotes the completion of eco-friendly tasks so that users earn water droplets used to maintain and grow their own virtual trees.

### Features and Assumptions

- __Own new trees__ - where a user can buy their trees.

- __Virtual garden__ - a place where you can see all the trees you purchased and are taking care of.

- __Tasks page__ - a place where you can see daily tasks to accomplish and also create your own, by template or simply one chosen by you.

- __Water virtual trees__ - spend water droplets on growing your plants

- __Groups of friends__ - groups where you can chat with your friends and complete tasks as a group

- __User profile__ - where a user can edit their biography and see the number of planted trees, droplets spent and current droplet count.

### Elevator Pitch

Imagine turning your everyday green actions into a fun, rewarding experience.

With GreenDrop, the app that makes sustainability engaging and interactive, it is possible. Every time you recycle, reduce waste, save water and more, you earn water droplets. Use them to grow and nurture virtual trees, building your own lush forest while making a real-world impact.

With challenges, rewards, and a community of eco-conscious users, GreenDrop transforms small daily habits into a movement for a greener future.
In GreenDrop, every small action counts. Watch your tree flourish as you build healthier habits for yourself and a brighter future for the planet!

## Requirements

### User Stories

- [As a User I want to be able to access a set of eco-friendly tasks/goals for the day so that I try to lead a greener lifestyle.](https://github.com/LEIC-ES-2024-25/2LEIC03T3/issues/3#issue-2905574560)
- [As a User I want to be able to checkmark which tasks I have completed so that I can earn droplets for each fulfilled task.](https://github.com/LEIC-ES-2024-25/2LEIC03T3/issues/4#issue-2905605119)
- [As a User I want to be able to see how many droplets of water I have so that I can water my tree.](https://github.com/LEIC-ES-2024-25/2LEIC03T3/issues/2#issue-2905572703)
- [As a User I want to be able to water my virtual tree so that it doesn't perish.](https://github.com/LEIC-ES-2024-25/2LEIC03T3/issues/1#issue-2905572272)
- [Read more...](https://github.com/orgs/LEIC-ES-2024-25/projects/64/views/1)

### Domain model

<p align="center" justify="center">
  <img src="docs/diagrams/domain-model.png" width=600/>
</p>

Our app gives users the opportunity to grow their own virtual garden by doing eco-friendly activities. Each activity earns them droplets that can be used to grow and buy trees.

User - Stores user information (username, password and email).<br>
Task - User's daily goal is to complete tasks so they can earn droplets. Each task, when checked, provides one to many droplets.<br>
Tree - Stores the name and type of the trees the user owns. Each user can have many trees in addition to the one he starts with.<br>
Level - Keeps track of the current level of a tree and stores the visual representation of it in that specific level<br>
Droplet - It's the "currency" of the app, allows the user to upgrade and buy trees

## Architecture and Design

### Logical architecture

<p align="center" justify="center">
  <img src="docs/diagrams/logical-view.jpeg" width=600/>
</p>

The application contains the User Interface, the pages the user interacts with. Which communicates with the Business Logic, that manipulates and manages user Data. The Firebase Database stores information about the app. Google Account is used to log into the application.

### Physical architecture

<p align="center" justify="center">
  <img src="docs/diagrams/physical-view.jpeg" width=600/>
</p>

Following the Logical Architecture, maintaining the same dependencies, we can develop the Physical Architecture. The Mobile Device contains the Flutter Application, Logic and Local Storage. The Firebase Service not only contains the Firebase (API), but also allows storage of user's information with Google Authentication.

### Vertical prototype

<p align="center" justify="center">
  <img src="docs/mockups/prototype.gif" height=300/>
</p>

## Project management

You can find below information and references related with the project management:

* Backlog management: Product backlog and Sprint backlog in a [Github Projects board](https://github.com/orgs/LEIC-ES-2024-25/projects/64/views/1);
* Release management: [v0](https://github.com/LEIC-ES-2024-25/2LEIC03T3/releases/tag/v0), [v0.1](https://github.com/LEIC-ES-2024-25/2LEIC03T3/releases/tag/v0.1), [v0.2](https://github.com/LEIC-ES-2024-25/2LEIC03T3/releases/tag/v0.2), [v0.3](https://github.com/LEIC-ES-2024-25/2LEIC03T3/releases)

### Sprint 0

> **Goal:** Lay the foundation for the project by setting up the structure and initial design elements.

### Sprint 1

> **Goal:** Start implementing core app features and lay the groundwork for backend services.

#### Project Board

<p align="center" justify="center">
  <b>Start of Sprint 1</b>
  <img src="docs/sprints/sprint1_start.png"/>
  <b>End of Sprint 1</b>
  <img src="docs/sprints/sprint1_end.png"/>
</p>

#### Sprint Retrospective

##### What went right

  - We organized the work equally between the team and each member completed their assigned tasks
  - We managed our time well and were able to reach our goal for this sprint

##### What went wrong

  - We are behind schedule regarding the testing of our features, more focus is needed on that part

##### What should start

  - We need to start thinking on a larger scale - build an app that people want to buy
  - Manage our data more effectively

### Sprint 2

> **Goal:** Establish the core functionality of the application by implementing user account creation, personalized and dynamic tasks, profile access, and integrating Firebase for backend support, while laying the groundwork for the visual identity through initial design updates.

#### Project Board

<p align="center" justify="center">
  <b>Start of Sprint 2</b>
  <img src="docs/sprints/sprint2_start.png"/>
  <b>End of Sprint 2</b>
  <img src="docs/sprints/sprint2_end.png"/>
</p>

#### Sprint Retrospective

##### What went right

  - Once again, our task distribution and organization surpassed our expectations
  - We were able to achieve more than we planned

##### What went wrong

  - We weren't able to conclude all tests, there is still space to provide better results

##### What should start

  - We plan on working on details that are still not how we want them and improve what is already implemented

### Sprint 3

> **Goal:** Refine the existing features, polish the visual identity, and prepare the application for its final release.

#### Project Board

<p align="center" justify="center">
  <b>Start of Sprint 3</b>
  <img src="docs/sprints/sprint3_start.png"/>
  <b>End of Sprint 3</b>
  <img src="docs/sprints/sprint3_end.png"/>
</p>

#### Sprint Retrospective

##### What went right

  - Our task distribution and overall work kept being very efficient
  - We significantly improved communication between members

##### What went wrong

  - We weren't able to fully organize our goals this sprint due to having many other projects to do

##### What should start

  - Last refinement before release!

### Final Release

Everything's ready! :)
