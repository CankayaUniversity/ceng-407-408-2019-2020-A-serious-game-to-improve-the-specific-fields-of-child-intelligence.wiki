# 1.Introduction
## 1.1 Version Control
![Version Control](https://user-images.githubusercontent.com/47613498/84569954-d6df2480-ad92-11ea-9da4-ee1c48a0c645.png)
## 1.2 Overview
Features of Mind Garden specified in the SRS document will test the game. Buttons, and objects of the game will be tested.
## 1.3 Scope
This document contains the test plan of the use cases, test cases, and test design features. 
## 1.4 Terminology
![Terminology](https://user-images.githubusercontent.com/47613498/84570010-1e65b080-ad93-11ea-988a-4978f4effe4a.png)
# 2.Features To Be Tested
Each section lists the main features to be checked and provides a brief overview of them all. At the end of this document there will be a Test Design Specification added for each major feature.
## 2.1 Graphical User Interface (GUI)
Graphical User Interface parts used in this project. We separated the GUI in 4 parts
which are Main Menu, Settings, Routine Mode, and Select Game Mode. These parts also have
some common parts. GUI parts contain testing of GUI components such as objects, buttons and sliders.
## 2.2 Settings (ST)
This part contains test cases and test plans for Settings. Settings contain buttons, sliders
and checkboxes. The testing of these features will be expected from the participants. The testing
of this requirement will come off later in this document. 
## 2.3 Routine Mode (RTM)
This section includes test scenarios and test plans for Routine Mode. Routine Mode
includes objects, pause and resume options. Participants must check whether the objects'
buttons and mechanics work correctly. Testing these requirements will occur later in this
document.
## 2.4 Select Game Mode (SGM)
This part contains test cases and test plans for Select Game Mode. Select Game Mode
contains objects, pause and continue options. . Participants must check whether the objects'
buttons and mechanics work correctly. The testing of these requirements will come off later in
this document.

# 3.Item Pass/Fail Criteria
## 3.1 Exit Criteria
* %100 of the test cases are executed
* %99 of the test cases passed
* All High and Medium Priority test cases passed
# 4 References
[1] [Online]. Available: https://github.com/CankayaUniversity/ceng-407-408-2019-2020-
A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/Software-DesignDocument. [Accessed 21 March 2020].
[2] [Online]. Available: https://github.com/CankayaUniversity/ceng-407-408-2019-2020-
A-serious-game-to-improve-the-specific-fields-of-child-intelligence/wiki/SoftwareRequirements-Specification. [Accessed 21 March 2020].
# 5.Test Design Specifications
## 5.1 Graphical User Interface (GUI)
### 5.1.1 Subfeatures To Be Tested
#### 5.1.1.1 Play Routine Mode (GUI.SRTM_BTN) 
Player enters the routine game mode by clicking the Routine Mode button.
#### 5.1.1.2 Play Select Game Mode (GUI.SSGM_BTN)
Player enters the select game mode by clicking the Select Game button.
#### 5.5.1.1.3 Quit Button (GUI.QT_BTN) 
Player can close the game with selecting Quit button. 
#### 5.5.1.1.4 Pause Button (GUI.P_BTN)
If the player is in routine mode, he can stop the game with the Pause button.
#### 5.5.1.1.5 Resume Button (GUI.RSM_BTN)
Player can resume game with selecting the Continue button.
#### 5.5.1.1.6 Change Volume Setting Button (GUI.CVS_BTN)
Player can changes volume by selecting the Volume Setting button.
#### 5.5.1.1.7 Music On/Off Button (GUI.MOF_BTN)
Player clicks the Music On/Off button and turns the music off and on.
#### 5.5.1.1.8 Wardrobe Button (GUI.MWB_BTN)
Player clicks to access Mascot's wardrobe for clothing of Mascot.
#### 5.5.1.1.9 Settings Button (GUI.ST_BTN)
Player clicks the Settings button and displays settings panel.
### 5.1.2 Test Cases
![Test Cases](https://user-images.githubusercontent.com/47613498/84570217-9385b580-ad94-11ea-9104-dac6b46d2003.png)
![Test Cases2](https://user-images.githubusercontent.com/47613498/84570223-b0ba8400-ad94-11ea-8e84-d504c4c3f8f5.png)
## 5.2  Routine Mode (RTM)
### 5.2.1 Subfeatures To Be Tested
#### 5.2.1.1 Interact with Objects (RTM.IO)
Player can interact with game objects. 
### 5.2.2 Test Cases
![Test Case3](https://user-images.githubusercontent.com/47613498/84570305-5968e380-ad95-11ea-9811-e6d8cbccd493.png)
## 5.3 Select Game Mode (SGM)
### 5.3.1 Subfeatures To Be Tested
#### 5.3.1.1 Choose Category (SGM.CC)
Player can choose any category. Player can choose any game from chosen category. 
## 5.3.2 Test Cases
![Test Case4](https://user-images.githubusercontent.com/47613498/84570355-b4023f80-ad95-11ea-8095-0bf753ec1bd7.png)
# 6.Detailed Test Cases
## 6.1 GUI.SRTM_BTN.01
![6.1](https://user-images.githubusercontent.com/47613498/84570391-f166cd00-ad95-11ea-8d93-6ba9fcccc01b.png)
## 6.2 GUI.SSGM_BTN.01
![6.2](https://user-images.githubusercontent.com/47613498/84570413-0d6a6e80-ad96-11ea-90a1-6dc0d2085562.png)
## 6.3 GUI.QT_BTN.01
![6.3](https://user-images.githubusercontent.com/47613498/84570470-59b5ae80-ad96-11ea-83a7-530aebcc15fa.png)
## 6.4 GUI.P_BTN.01
![6.4](https://user-images.githubusercontent.com/47613498/84570495-95507880-ad96-11ea-9da9-f2f30ac00371.png)
## 6.5 GUI.RSM_BTN.01
![6.5](https://user-images.githubusercontent.com/47613498/84570493-941f4b80-ad96-11ea-930b-6976c15480c0.png)
## 6.6 GUI.CVS_BTN.01
![6.6](https://user-images.githubusercontent.com/47613498/84570494-94b7e200-ad96-11ea-9451-3b6cf9d7e609.png)
## 6.7 GUI.MOF_BTN.01
![6.7](https://user-images.githubusercontent.com/47613498/84570548-e1032200-ad96-11ea-9d47-9ae9758893b7.png)
## 6.8 GUI.MWB_BTN.01
![6.8](https://user-images.githubusercontent.com/47613498/84570550-e19bb880-ad96-11ea-975c-be5991a1c883.png)
## 6.9 GUI.ST_BTN.01
![6.9](https://user-images.githubusercontent.com/47613498/84570551-e19bb880-ad96-11ea-8a81-62be66df4119.png)
# 7.Test Results
## 7.1 Individual Test Results
![Test Results](https://user-images.githubusercontent.com/47613498/84570607-317a7f80-ad97-11ea-8c55-d7f6d6111ccf.png)
![Test Results](https://user-images.githubusercontent.com/47613498/84570608-32abac80-ad97-11ea-868b-01cbb9595b9c.png)
# 8.Summary of Test Results
![Summary](https://user-images.githubusercontent.com/47613498/84570644-730b2a80-ad97-11ea-8f9f-10b77009b2b1.png)

We have executed 9 test cases and all of them are passed. 
# 9.Exit Criteria
We have executed all test cases and 100% of test cases are passed. All of the high and medium priority test cases are passed. Exit criteria is met.

![Exit Criteria](https://user-images.githubusercontent.com/47613498/84570679-a3eb5f80-ad97-11ea-8545-92769b9fa62f.png)