# IT PAT 
# Specification Document
## Escape The House



## 1. Problem summary
My game is a mystery game, which includes puzzles, challenges, and a storyline that ties all of these aspects together. My target audience for this game is anyone who enjoys mystery games, puzzles or just wants to escape boredom. The goal of this game is to solve a murder on a train set in the time period of the 1950s. To do this the user must complete all the minigames within the compartments and find the clues along the way. While the player does this, small portions of the storyline will be revealed and the user must try to uncover the mystery of the murder on the train.

A brief summary of the storyline is the player is on a train in which a murder takes place. The player will meet various characters with different backgrounds and using these characteristics and the clues provided along the way the user must catch the killer.

## 1.2 Motivation and Research:
### 1.2.1 Existing solution:
There are similar games that currently exist: 
* Escape game: 50 rooms 1
> Have to play minigames in order to get out of the room
* Murder in the Alps 
> Have to play minigames in order to obtain clues to catch a murderer

***

### 1.2.2 How my project is similar to the current available programs:
My game is similar to these programs in the sense that the main goal is the same: to find clues through playing minigames. Examples of the similarities is the door code and being able to find the numbers to the door all throughout the game and the spot the clue minigames.

***

### 1.2.3 How my project will differ from the current available programs: 
My motivation for this project was to create a game that had many mini-games within it and to link them all together in one big storyline. This storyline is what makes my game different from the other games mentioned because it is more thought-provoking and makes the user want to continue playing. Another reason my game is different is that it has many parts to it, such as logical parts and mindless parts. It is an all-in-one game, which is precisely what I wanted it to be.




## 3. Specifications of Program Functionality:
### BASIC FUNCTIONALITY:
### 3.1 General:
* Each screen leads back to one of the main screens
* Each game has its own permanent storage file and backend class
* Changing between screens also has its own backend class and will use the permanent storage
### 3.2 UserScreen:
* Allows the player to make new users that will start from the beginning of the game
* Allows the player to pick between the existing users they have made
### 3.3 NewUserScreen:
* Where a user can create a new instance of the game
### 3.4 DataSheetScreen:
* Will be where the user can view the data they obtained from various minigames and conversations they have had at a specific point in time
### 3.5 AreaInfoMiniScreen:
* Will display information about the previously selected area
### 3.6 HowToPlayScreen:
* Displays information on how to play the selected game
### 3.7 SpeechMiniScreen:
* Must display the obtained information and storyline about the area the user selected previously

### COMPARTMENT SECTION 1:
### 3.8 Compartment1Screen:
* Links everything for this section of the game
* Allows the user to choose where they would like to go
### 3.9 RiddleScreen:
* Displays a riddle
* Allows the user to input an answer
* Must have an answer button that will trigger an input check to see if the answer inputted is the correct answer
* If the answer is correct then TaskCompletedScreen will be opened
* If the answer is wrong then the input area is cleared and a progress bar will be added to. If the progress bar is completed(3 wrong answers), the TaskFailed screen will be opened
### 3.10 HangmanScreen:
* Allows the user to input an answer into the letter guess box
* Will present the user with a string of “_”
* Will display the right and wrong letter guesses in their respective places
### 3.11 PuzzleScreen:
* Allows the user to play a puzzle game (sorting out torn picture fragments)
### 3.12 DoorCodeScreen:
* The door code screen for the first compartment
* Will allow the user to input three numbers
* If it is correct, then the user will be presented with a clue
* If it is incorrect, then the 3 boxes will be cleared and the user can try again




## 4. Specifications of interface
### 4.1. Theme
Dark pink - #F20544
Purple brown - #590219
Light blue - #7ABFA6
Gold - #F2BE5C
Light pink - #F2836B
Dark grey - #D0C195
Light grey - #E2D9B3
Silver - #ECEAD3
Light turquoise - #C9DCAF
Lilac - #BF9E86

***

### 4.2. Font
Title - Magnetic, Size = 18
Heading -  Metro Retro, Size = 14
Normal text - Drive-In, Size = 11

***

### 4.3. UI Component




## 5. Specifications of help
* The user is provided with a hint button in all the games that will provide them with a clue to aid them within that minigame.
* The minigames that the user needs to do are clearly highlighted so that the user can see that they are tasks there to complete.
* All screens have a help button which tells the user how to play that specific minigame and the rules and regulations for it.




## 6. Specifications of permanent data storage
### Users
* ID - a unique identifier for each user assigned at creation
* Username - what the user chose to name this game instance

***

### TaskMessages
* Task - what task it is for
* Before - information for before the game
* Clues - clue obtained after game
* How to play - how to play the game

***

### RoomsCompleted
* ID - a unique identifier for each user assigned at creation
* Puzzle - a boolean of if this task has been completed or not
* Hangman - a boolean of if this task has been completed or not
* Door code - a boolean of if this task has been completed or not
* Riddle -  a boolean of if this task has been completed or not

***

### Characters
* Name - The name of the character in the game
* Speech - what the character says in the game to the user

***

### Help
* Game - The game in question
* Clue - small clue to help the user




## 7. Hardware and software requirements
### 7.1 Programmer Requirements
**7.1.1 Software**
* Windows 7 Professional (and later versions) Operating System
* Java 15 or later versions
* Netbeans 12 or later versions
* Google Docs
* MySQL (get the proper name and version)
* Java MySQL Connector (get the proper name)

**7.1.2 Hardware**
* Processor: Intel ® CoreTM i7 – 3520M CPU @ 2.90GHz
* RAM: 8.00 GB
* Hard disk Space: Minimum 2 GB

***

### 7.2 User Requirements
**7.2.1 Software**
* Windows 7 Professional (and later versions) Operating System
* Java 15 or later versions
* Netbeans 12 or later versions

**7.2.2 Hardware**
* Processor: 1.90GHz or faster
* RAM: minimum 4.00 GB
* Hard disk Space: Minimum 50 MB

