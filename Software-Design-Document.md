# Software Design Document

# Table of Contents
 - [1. INTRODUCTION](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#1-introduction)
   - [1.1 Purpose](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#11-purpose)
   - [1.2 Scope](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#12-scope)
   - [1.3 Glossary](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#13-glossary)
   - [1.4 Overview of Document](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#14-overview-of-document)

  - [2.ARCHITECTURE DESIGN](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#2architecture-design)
    - [2.1 Simulation Design Approach](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#21-simulation-design-approach)
    - [2.2 Architecture Design of Application](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#22-architecture-design-of-application)
    - [2.3 Activity Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#23-activity-diagram)
   - [3.USE CASE REALIZATIONS](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#3use-case-realizations)
     - [3.1 Brief Description of Figure 3](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document/#31-brief-description-of-figure-3)
   - [4.ENVIRONMENT](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document/#4-environment)
     - [4.1 Modelling Environmental](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document/#41-modelling-environment)
   - [References](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-Design-Document#references)
# 1. INTRODUCTION
## 1.1 Purpose
The purpose of this Software Design Document (SDD) is to detail the architectural and system design of the project titled as “Mind Garden”. The scope of this project is the improve the child intelligence and make entertainment a part of it. The concept of serious games allows using games for a primary purpose other than pure entertainment [1]. Mind Garden is a  serious game which are running on mobile devices.

The target audience of this project is kids on primary education. This game will create an opportunity to learn and practice on the different intelligence development techniques. Mind Garden aims to combine this process with entertainment.

In order to provide a better understanding, this SDD includes various diagrams such as UML class diagram, activity diagram, and use case realization diagram.
## 1.2 Scope
This document contains a complete description of the design of Mind Garden. To develop this game, detailed research is conducted about the kid's intelligence development techniques and appropriate approach to games for kids.

For developing this game Unity Game Engine will be used. Procedures for creating the two-dimensional environment, programming and designing will be performed on Unity Game Engine. For designing of scenes, sprites and tilemaps in Unity will be used. As a programming language, C# will be used and as an IDE we will be working on Visual Studio.

For designing part various assets from the Unity Asset Store and sources will be used. Blender will be used for designing 2D models.

Players will be faced with different game modes. All of these games will be challenging the player in different areas. These games will be more difficult in the progress of the game for the observe how player's skills, reactions, and approaches change during play this game.

## 1.3 Glossary

| Term | Definition |
| --- | --- |
| **Serious Games** | A game designed for a primary purpose other than pure entertainment [1]. |
| **UML Diagram** | A diagram based on Unified Modelling Language. |
| **Mobile Device** | A portable computing devices such as a smartphone or tablet computer. |
| **SDD** | Software Design Document |
| **Unity** | Cross-platform game engine developed by Unity Technologies. |
| **Sprite** | 2D Graphic objects. |
| **Tilemap** | A system that stores and handles Tile Assets for creating 2D levels.  |
| **Footage** | A raw, unedited material which obtained from a video or a game. |

## 1.4 Overview of Document
The second part of this document describes the Architectural Design of the project. Also, it contains a UML class diagram of system and architecture design of the game which describes actors, exceptions, basic sequences, priorities and postconditions. Finally, this section contains an activity diagram of the project.

The third section is the Use Case Realization. In this section, a block diagram of the system is displayed and explained.
 
The final section is related to the Environment. In this section, sample footage from pre-alpha is given and the game is described.

# 2.ARCHITECTURE DESIGN
## 2.1 Simulation Design Approach 
During the development process, we have planned to use Scrum, which is an agile software development methodology. Our game contains sub-games that are fast-moving development projects. Scrum is efficient for creating fast-moving development projects. Also, observing individual effort is easy. This feature enables us to determine problems like distribution of tasks, possible discord in compliance. Scrum divides main work into sprints, which mean tasks that have a period to finish. Every sprint includes its planning, building, testing, and reviewing. Every sprint belongs to a different game. There are three main roles in the scrum, which are product owner, scrum master, and development team. The product owner builds a list of requirements for the product. Scrum Master is responsible for managing the development team and process. The development team includes developer members who work on the product, according to sprints. The development team should have a meeting every day to give information about finished, ongoing, and uninitiated features which planned in sprints. With scrum we can:
* Manage events in case of any problems in the planned events.
* Meetings ensure constant feedback about product to create awareness about the current position
* Building quality products is possible at the scheduled time.
* Planning phase is more flexible to ensure avoiding any clash.

![Scrum](https://user-images.githubusercontent.com/47613498/69412008-22f74880-0d1f-11ea-8b76-edab0d57b3b3.png)
                             
                                        Figure 1.Scrum Board

Scrum Board includes four sprints. In every sprint, we have a set of tasks. We have four states for our tasks and we declare 3 week time period for each sprint. “Uninitiated” means that the state does not have any progress. “Ongoing” means that the state has a process but not finished. “Finished” means that the state is complete and ready for testing. “Pitfall” means that the state has problems, and the current task manager cannot deal with it.

### 2.1.1 Class Diagram

![UML Class Diagram](https://user-images.githubusercontent.com/47613498/71365093-0dd83880-25af-11ea-9052-d9776036347c.png)

                                      Figure 2.UML Class Diagram
## 2.2 Architecture Design of Application

### 2.2.1 Main Menu

**Summary:** This system is used by the player. Players can choose a game mode, can go to the options menu, choose to clothe mascot with arcane dust(the currency of the game) and exit from the game.

**Actor:** Player

**Precondition:** The player must have initial information.

**Basic Sequence:**
1.     The player must indicate that he/she is suitable for the application.
2.     The player must have initial information.
3.     The player can choose the routine game mode to play.
4.     The player can choose challenge game mode to play.
5.     The player can go to the options menu.
6.     The player can clothe the mascot with arcane dust(currency of the game).
7.     The player can exit from the application.

**Exception:** None.

**Post Conditions:** None 

**Priority:** High
### 2.2.2 Options Menu 
**Summary:** Player can adjust audio settings of the game and change language.

**Actor:** Player

**Precondition:** Player must have initial information.

**Basic Sequence:**
1.     The player can adjust the music volume.
2.     The player can adjust the master volume.
3.     The player can change language from a list.
4.     The player can apply changes.
5.     The player can discard changes.

**Exception:** None

**Post Conditions:**  Any applied changes are saved. To change the language player must restart the application.

**Priority:** Medium

### 2.2.3 Routine Mode

**Summary:** Player will play series of games. Players must play in routine mode one time in a day. The player can get to next game after current game finishes. The player can pause the game by opening options menu. The player can exit from application but it will give a warning.


**Actor:**  Player

**Precondition:** Player must interact with this button for the first time in a day.

**Basic Sequence:**
1.     The player can interact with game objects.
2.     The player can get to next game after current game finishes.
3.     The player can pause the game.
4.     The player can adjust master volume through the options menu.
5.     The player can adjust music volume through the options menu.
6.     The player can exit from the application.

**Exception:** Potential bugs in games and scene transition.


**Post Conditions:** After finishing routine mode players cannot access routine game mode again.


**Priority:** High

### 2.2.4 Challenge Mode

**Summary:** The actor is player. The player can choose any game to play to improve routine game mode.  The player can pause the game by opening the options menu. The player can exit from the application.

**Actor:** Player

**Precondition:** Player must have initial information.

**Basic Sequence:**
1.     The player can interact with game objects.
2.     The player can pause the game.
3.     The player can adjust master volume through the options menu.
4.     The player can adjust music volume through the options menu.
5.     The player can exit from the application.

**Exception:** Potential bugs.

**Post Conditions:** None

**Priority:** Medium

## 2.3 Activity Diagram

![Activity Diagram](https://user-images.githubusercontent.com/47613498/70788470-07251680-1da2-11ea-9e40-90cccba764be.jpg)

                                            Figure 3.Activity Diagram
# 3.USE CASE REALIZATIONS
**Mind Garden Project**


![Use Case Realizations](https://user-images.githubusercontent.com/48593949/71372998-d37a9580-25c6-11ea-8909-589f79fc398f.png)

                                            Figure 4.Use Case Realizations

## 3.1 Brief Description of Figure 4

Components of the Mind Garden Project are shown in Figure 4. All designed systems of the simulation are displayed in the block diagram in the figure. There are three main components of the system which have their sub-systems.

### 3.1.1 GUI Design

GUI design is responsible for interaction between the actors and the system. There are four sub-systems in this design which are Main Menu, Settings, Pause Menu and, Game Mode Selection. The Main menu is a start page. Settings include options for the game, you can change and show the settings. Pause Menu showed up when you pause the game. Game Mode Selection provide to choose game mode Challenge or Routine.

### 3.1.2 Environment Design

Environment Design is responsible for managing the environment in which the user interacts with objects. The NPC (mascot) motivates the player. The tilemaps and, sprites work on environment design.

### 3.1.3 Sound Design

The sound design module provides to avoid boring game time for the player. This sub-system includes Master Sound and Music Sound.
# 4. ENVIRONMENT
## 4.1 Modelling Environment
The Environment of the project will be developed using Unity3D and its tools. Additionally, the project will include some free assets from Unity’s Asset Store to develop the game quicker. To avoid boringness, the environment of the game will construct as much interactive as for children. For that purpose, the environmental design of the game should not contain violence and adult content. It must contain objects such that introduce kindergarten students to their surroundings like introducing to animals, fruits, and objects [2]. Furthermore, a mascot figure will be used as a guide liner for the player. That allows the game easy to understand.

# References

[1]D. Djaouti, J. Alvarez and J.-P. Jessel, "Classifying Serious Games: the G/P/S model," Handbook of Research on Improving Learning and Motivation through Educational Games: Multidisciplinary Approaches, 2011.

[2] Eridani, D. (2014). The Development of 3D Educational Game. Semarang: International Conference on Information Technology, Computer and Electrical Engineering (ICITACEE).
