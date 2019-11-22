# Software Requirements Specification

# 1. INTRODUCTION
## 1.1 Purpose
The purpose of this document is to describe the serious game called "Game Tree." We aim to create a platform which contains different kind of serious games to address many mental skills of children to improve it. The name "Game Tree" we came up with is simple yet an effective way to express ourselves for our future users because we want to choose a specific object which is recognizable for children, and in our opinion, it is an excellent way to create a game concept using trees. This document mainly focuses on the requirements of the project containing; software functionalities identified constraints and performance requirements. Moreover, this document explains how users interact with the game's user interface.

## 1.2 Scope of Project
Before license education, for most people, being a student is not entertaining. Entertainment is not an aspect of education, but it can be useful using it. Education is a significant and essential part of our lives. It is preparing for our future, choosing our proficiency, etc. This problem could destroy a really good amount of potential for lots of people. This creates an unhappy environment in working places and decreases the quality and productivity of life and working spaces. 

Using serious games, we are not only making education entertaining, but we also accustom students for licensed education by understanding which learning the student prone. So it is an excellent way to boost the mental skills of children. Creating one serious game to address children's attention is nearly impossible, so in our game, we are creating a game platform that contains different types of serious games. So, the purpose of "Game Tree" is preparing children for education in every way possible. We shall design and create games that must be verified by a pedagogue. These games will dedicate what is the best learning style of our users, improve their other learning styles, boost their mental skills, and prepare them for education. It will be a standalone application. The innovative side of our application is that it is endless. Game developers could always come up with more types and more designs of serious games that could be implemented on our platform. The ability to add more types and more designs of serious games could increase relevancy to our application and address more users and developers. So it is a never stopping platform.

Three planned actor is children. There will be an NPC(Non-Played Character) as a mascot to make users feel familiar with the game. It is there for teaching rules of games, explaining interfaces, objects, and creating a basic yet friendly relationship. Our game will contain four games that address different types of concepts using different types of learning methods. Obtained scores will be collected as data and create solutions for detected problems. Parents or users themselves will be informed due to collect data, which specifies outcomes like positive, reliability, proclivity, etc. Users can sign in to the game using the chosen nickname, email address, and password. 

## 1.3 Glossary

## 1.4 Overview of the Document
The second part of this document describes the functionalities of "Game Tree." It contains an informal requirements description. For technical requirement specification, there is a Requirement Specification chapter.

Requirement Specification chapter contains detailed information about the functionality of "Game Tree". It contains technical terms about the game, so it is written mostly for software developers and game designers/developers.

To sum up, both sections explain and describe the functionalities of the product. The difference is there to address different audiences.

# 2.OVERALL DESCRIPTION 

## 2.1 Product Perspective
Game Tree is a game platform that contains multiple serious games for improving the mental skills of children, determining which learning style is suitable for children, and creating a healthy, entertaining environment for children to prepare their mindset for education in a positive way. The game will have two paths to follow. The routine mode includes a set of games that the user must spare time to play it. Games will be played consecutively. These routines will measure daily improvement, and a graph will be generated according to the data. Training mode enables the user to play whatever game he/she wants to play. The process will not affect the graph, and it is an excellent way to train and improve players' talent for specific games. Games have different objectives and play styles, so they address different types of mental skills.
The main aspects of our games are mathematics, grammar, science, and memory. These aspects are the foundations of most of the proficiency.
### 2.1.1 Development Methodology
During the development process, we have planned to use Scrum, which is an agile software development methodology. Our game contains sub-games that are fast-moving development projects. Scrum is efficient for creating fast-moving development projects. Also, observing individual effort is easy. This feature enables us to determine problems like distribution of tasks, possible discord in compliance, etc. Scrum divides main work into sprints, which mean tasks that have a period to finish. Every sprint includes its planning, building, testing and reviewing. Every sprint belongs to a different game. There are three main roles in the scrum which are product owner, scrum master, and development team. Product owner builds a list of requirements for the product. Scrum Master is responsible for managing the development team and process. The development team includes developer members who work on the product according to sprints. The development team should have a meeting every day to give information about finished, ongoing and uninitiated features which planned in sprints. With scrum we can:
* Manage events in case of any problems in the planned events.
* Meetings ensure constant feedback about product to create awareness about the current position.
* Building quality products is possible at the scheduled time.
* Planning phase is more flexible to ensure avoiding any clash.

                                             Table 1. Scrum Table
![Sprint Table](https://user-images.githubusercontent.com/47613498/69412008-22f74880-0d1f-11ea-8b76-edab0d57b3b3.png)


Scrum Table includes four sprints. In every sprint, we have a set of tasks. We have four states for our tasks. “Uninitiated” means that the state does not have any progress. “Ongoing” means that the state has a progress but not finished. “Finished” means that the state is complete and ready for testing. “Pitfall” means that the state has problems and the current task manager cannot deal with it.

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