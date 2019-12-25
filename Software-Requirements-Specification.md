# Software Requirements Specification

# 1. INTRODUCTION
## 1.1 Purpose
The purpose of this document is to describe the serious game called "Mind Garden". We aim to create a platform which contains different kind of serious games to address many mental skills of children to improve it. The name "Mind Garden" we came up with is simple yet an effective way to express ourselves for our future users because we want to choose a specific object which is recognizable for children, and in our opinion, it is an excellent way to create a game concept using plants. This document mainly focuses on the requirements of the project containing; software functionalities identified constraints and performance requirements. Moreover, this document explains how users interact with the game's user interface.

## 1.2 Scope of Project

Within the formal education, for most people, being a student is not entertaining. Entertainment is not an aspect of education, but it can be useful to employ in educational settings. Education is a significant and essential part of our lives. It is preparing for our future, choosing our proficiency. This problem could destroy an outstanding amount of potential for lots of people. This problem creates an unhappy environment in working places and decreases the quality and productivity of life and working spaces.


Using serious games, we are not only making education entertaining, but we also accustom students for licensed education by understanding which learning the student prone. So it is an excellent way to boost the mental skills of children. Creating one serious game to address children's attention is nearly impossible, so in our game, we are creating a game platform that contains different types of serious games. So, the purpose of "Mind Garden" is preparing children for education in every way possible. These games will dedicate what is the best learning style of our users, improve their other learning styles, boost their mental skills, and prepare them for education. It will be a standalone application. The innovative side of our application is that it is endless. Game developers could always come up with more types and more designs of serious games that could be implemented on our platform. The ability to add more types and more designs of serious games could increase relevancy to our application and address more users and developers. So it is a never stopping platform. The planned actor is a player. There will be an NPC (Non-Played Character) as a mascot to make users feel familiar with the game. It is there for teaching rules of games, explaining interfaces, objects, and creating a primary yet friendly relationship. Rewarding system of our game is connected to this NPC. After finishing tasks there will be a reward for our players to decorate the game mascot. This feature encourages players to play the game and decreases the possibility of boredom. Our game will contain four games that address different types of concepts using different types of learning methods. Obtained scores will be collected as data and create solutions for detected problems. Moreover, there will be a time limit for accessing the game. After reaching this limit, for daily, the player cannot access the game. This feature is important for averting game addiction.



## 1.3 Glossary
Player: A person who plays the game.

Unity3D: Cross-platform game engine developed by Unity Technologies.

Serious Game: A game designed for a primary purpose other than pure entertainment. 

NPC(Non-player Character): Characters in the game who cannot be controlled by the player.

Standalone application: Applications that are able to operate independently of other hardware or software.

Game Engine:  A software-development environment designed for developers to build video games.

## 1.4 Overview of the Document
The second part of this document describes the functionalities of "Mind Garden." It contains an informal requirements description. For technical requirement specification, there is a Requirement Specification chapter.

Requirement Specification chapter contains detailed information about the functionality of "Mind Garden". It contains technical terms about the game, so it is written mostly for software developers and game designers/developers.


To sum up, both sections explain and describe the functionalities of the product. The difference is there to address different audiences.

# 2.OVERALL DESCRIPTION 

## 2.1 Product Perspective
Mind Garden is a game platform that contains multiple serious games for improving the mental skills of children, determining which learning style is suitable for children, and creating a healthy, entertaining environment for children to prepare their mindset for education in a positive way. The game will have two paths to follow. The routine mode includes a set of games that the user must spare time to play it. Games will be played consecutively. These routines will measure daily improvement, and a graph will be generated according to the data. Training mode enables the user to play whatever game he/she wants to play. The process will not affect the graph, and it is an excellent way to train and improve players' talent for specific games. Games have different objectives and play styles, so they address different types of mental skills. The main aspects of our games are mathematics, grammar, science, and memory. These aspects are the foundations of most of the proficiency.

### 2.1.1 Development Methodology
During the development process, we have planned to use Scrum, which is an agile software development methodology. Our game contains sub-games that are fast-moving development projects. Scrum is efficient for creating fast-moving development projects. Also, observing individual effort is easy. This feature enables us to determine problems like distribution of tasks, possible discord in compliance. Scrum divides main work into sprints, which mean tasks that have a period to finish. Every sprint includes its planning, building, testing, and reviewing. Every sprint belongs to a different game. There are three main roles in the scrum, which are product owner, scrum master, and development team. The product owner builds a list of requirements for the product. Scrum Master is responsible for managing the development team and process. The development team includes developer members who work on the product, according to sprints. The development team should have a meeting every day to give information about finished, ongoing, and uninitiated features which planned in sprints. With scrum we can:
* Manage events in case of any problems in the planned events.
* Meetings ensure constant feedback about product to create awareness about the current position.
* Building quality products is possible at the scheduled time.
* Planning phase is more flexible to ensure avoiding any clash.

      Table 1. Scrum Table
![Sprint Table](https://user-images.githubusercontent.com/47613498/69412008-22f74880-0d1f-11ea-8b76-edab0d57b3b3.png)


Scrum Table includes four sprints. In every sprint, we have a set of tasks. We have four states for our tasks and we declare 3 week time period for each sprint. “Uninitiated” means that the state does not have any progress. “Ongoing” means that the state has a process but not finished. “Finished” means that the state is complete and ready for testing. “Pitfall” means that the state has problems, and the current task manager cannot deal with it.

## 2.2 User Characteristic
### 2.2.1 Player
The player must have fundamental knowledge about portable mobile devices (tablets, smartphones). The player must not look screen closer than thirty centimeters. The player must not have anxiety and epilepsy problems caused by screen changes and sounds. The player must have fundamental knowledge about reading and writing to play primary school applications. The player must be at least four years old or higher.


# 3.REQUIREMENTS SPECIFICATION
## 3.1 External Interface Requirements
### 3.1.1 User Interfaces
The user interface will be worked on the Android operating system.
### 3.1.2 Hardware Interfaces
Android: OS 4.1 or later; ARMv7 CPU with NEON support or Atom CPU; OpenGL ES 2.0 or later [1]. 
### 3.1.3 Software Interfaces
There are no external requirements for the software interface.
### 3.1.4 Communications interfaces
There are no external requirements for communication interfaces.
## 3.2 Functional Requirements
### 3.2.1 Main Menu Interface Use Case

**<u> Use Case: </u>**
* Select Game Mode                                         
* Login / Register
* Settings Menu
* Gameplay

**<u> Diagram: </u>**
![Main Menu](https://user-images.githubusercontent.com/47613498/71449548-9f86a800-275f-11ea-93f3-ac27cb657c5b.png)

                                      Figure 1.Main Menu Interface Use Case Diagram

**<u> Brief Description: </u>**

The use case diagram of the main menu is shown in Figure 1. The player can use the “Select Game Mode”, “Settings Menu”, “Wardrobe” functions in the main menu. As a player opens the game, he/she will encounter with the main menu. If the player opens the game for the first time, the player has to give basic information first. If the player has existing information, the player can access the game. After access to the game, the player can use select game mode function to select a preferred game mode to play. Game settings can be changed by using the “Settings Menu” button. The player can adjust the look of the mascot using the “Wardrobe” button.



**<u> Initial Step by Step Description: </u>**
1. Player can start the system. If there is no initial information about the player, the player must enter initial information.

2. If the player selects, select game mode button player can select which game mode he/she wants to play.

3. If the player selects the settings menu button player is directed to the settings menu.

4. Player can select the wardrobe button to design the mascot.

### 3.2.2 Settings Menu Use Case

**<u> Use Case: </u>**
* Audio Settings
* Adjust master volume
* Adjust music volume
* Language Selection
* Apply Changed Settings
* Discard Changed Settings

**<u> Diagram: </u>**
![Settings Menu](https://user-images.githubusercontent.com/47613498/69435745-34f1df00-0d51-11ea-9841-cf42935fcfab.png)

                                       Figure 2.Settings Menu Use Case Diagram

**<u> Brief Description: </u>**

The use case diagram of the settings screen is shown in Figure 2. The player can change the “Audio Settings”, “Language Selection”, "Apply changed settings", "Discard changed settings" in various tabs respectively. In audio settings, tab users are permitted to change various volume settings. “Adjust master volume” function applied for changing the overall volume level of the game by moving along the volume slider. “Adjust music volume” function used for changing the background music of the game by moving along the volume slider. The player can change the language of the game by the "Language Selection" tab. The user can apply the changes by using the "Apply changed settings" tab, or the player can discard the changes by using the "Discard changed settings" tab.


**<u> Initial Step by Step Description: </u>**
1. If the player selects, audio settings button player can adjust master volume and adjust the music volume.
2. If the player selects the language selection button, the player can choose one of the existing languages.
3. If the player selects apply changed settings button, all changes are saved.
4. If the player selects the discard changed settings button, all changes are discards.

### 3.2.3 In-Game Features Use Case

**<u> Use Case: </u>**
* Interact with Objects
* Interact with Game Engine
* Pause Game

**<u> Diagram: </u>**

![In-game](https://user-images.githubusercontent.com/47613498/69435764-3f13dd80-0d51-11ea-94c5-b31e96b82a64.png) 

                                         Figure 3.In-game Features Use Case Diagram

**<u> Brief Description: </u>**

Figure 3 is in-game features use case diagram. In this diagram, when the player select game mode to play, he/she interact with objects and game engine. When the player plays the game, he/she can pause at any time. If the player pauses the game, the game is stopped, and the pause game menu is displayed. Pause game menu includes resume the game, open settings menu, and return to main menu functions.


**<u> Initial Step by Step Description: </u>**
1.	When the player playing the game, he/she interact with game objects and game engine.
2.	If the player selects the pause game button pause game menu is shown up. <br>
  a. 	If the player selects resume the game function on pause game menu, the game resume from where it is left. <br>
  b.	If the player selects an open settings menu on the pause game menu, the player is directed to the settings menu. <br>
  c.	If the player selects to return to the main menu on the pause game menu, the player leaves the current game and directed to the main menu.
## 3.3 Performance Requirement

The application created by using the Unity game engine. The versions of the Unity game engine 2019 are supported. Higher versions must be supported by the application too. The operating system must be based on later versions of the android.
## 3.4 Software System attributes

### 3.4.1 Portability

The project does not require any additional technological devices rather than smartphones or tablets. That improves the portability of the project. The project developed using Unity 3D. The Unity 3D works on various platforms. Therefore, it provides advantages for portability to various platforms.

### 3.4.2 Performance
Games can not be playable unless the player enters initial information.

### 3.4.3 Usability
The project does not include complex hardware components. Thus, the installation and configuration of the project are fundamental as long as the required system requirements (mentioned in the documentation) are satisfied.


### 3.4.4 Maintainability
New features, add-ons, and improvements made for the system with developing the technology. For this purpose, object-oriented programming will be applied to make modifications, reduce maintenance costs, and make improvements.

### 3.4.5 Safety Requirement
Since the project is developed for kindergarten children, it contains some requirements. These requirements for the player are: Should not play the game more than the recommended time. Must be at least four years old.

## References
[1] 	"Unity Real-Time Development Platform," Unity Technologies, [Online]. Available: 
https://unity3d.com/unity/system-requirements. [Accessed 22 November 2019].

[2] 	"IEEE Recommended Practice for Software Requirements Specifications," IEEE Computer Society, 1998. 

