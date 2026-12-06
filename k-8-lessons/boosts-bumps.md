---
title: "Boosts, Bumps, and Algorithms: Conditional Control Structures in a Board Game"
subjects: Computer Science, Math
authors: Michelle Pealo
duration: 50
grades: 3-4
tags:
---

<!-- This header can be generated if we want to -->
# Boosts, Bumps, and Algorithms: Conditional Control Structures in a Board Game

*by Michelle Pealo*

`⬡ Subject/Topic: Computer Science, Math` · `⬡ Duration: 50 min` · `⬡ Grade Band: 2`

---

## Summary

In this unplugged lesson, students read an interactive story based on a familiar folk tale structure. They then decompose another folk tale into relevant story elements and build their own interactive story in which the characters, setting, and plot are selected by conditional control structures. Students will use randomization and reader choices to determine the conditions used in the story.

| **Grade Level:** 2 | **Topic Area:** Algorithms & Programming | **Estimated Lesson Duration:** 45 min |
| ------------------ | ---------------------------------------- | ------------------------------------- |

---

## Learning Objectives

> The students will be able to . . .
> 1. Construct a game board on a modified number line that includes boosts and obstacles for movement along the number line.
> 2. Plan an algorithm using pseudocode to guide another student or a computer in navigating the number line.
> 3. Describe observed patterns in moving around a 120-chart.

---

## Standards Alignment

| Subject Area     | Standards                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| Computer Science | • **Virginia SOLs:** 2.AP.2; 3.AP.2<br>• **CSTA K-12 Standards:** E2-ALG-PS-01; E3-ALG-PS-01      |
| Math (VDOE)      | • **2.NS.1:** utilize flexible counting strategies to determine and describe quantities up to 200 |

---

## Materials

- Whiteboard or chart paper and markers
- Sample early childhood board game with a path, such as *Candy Land* or *Sorry!*
- *[[boosts-bumps-game-board-paths.pdf|Game Board Paths]]* (one uniquely-numbered 10-space path for each pair of students)
- Space to assemble the paths to make a 120-chart that the class can view (consider taping to the board or chart paper)
- Tokens or player pieces to mark positions during game play
- Numbered spinners for game play (you can also use dice)
- *[[boosts-bumps-sample-game-algorithm.pdf|Sample Game Algorithm]]* for teacher reference
- Optional: printed *[[boosts-bumps-120-chart.pdf|120-charts]]* (one for each pair or small group of students) for students to record the full game board

---

## Vocabulary

| Term           | Definition                                                                                                                                                   |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| algorithm      | A finite, specific set of step-by-step instructions designed to solve a problem or perform a task.                                                           |
| event          | An action or something that causes all of a program or only a certain portion of a program to run, e.g., mouse clicks on the run block.                      |
| loop           | A set of instructions that are repeated until a specified condition is met, or a predetermined number of repetitions has occurred.                           |
| plain language | A description of the steps and logic in simple terms that anyone can understand through the use of familiar analogies, real-life examples, and simple terms. |
| pseudocode     | An algorithm written in plain language instead of a programming language.                                                                                    |
| selection      | Using conditions to manage the sequence of a program's execution.                                                                                            |
| sequence       | The specific order in which instructions or steps are executed in an algorithm or program.                                                                   |


---

## Before the Lesson

This lesson uses a 120-chart as a game board. While most second graders have already used 100-charts or 120-charts in class, you may want to make sure they are familiar with the layout so that putting the game board together will go smoothly. Students should also be familiar with algorithms, events, and loops. They may not have experience with conditional control structures or selection at this stage, so you should plan to introduce this language.

---

## Lesson Outline

| #   | Activity                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Annotations & Notes                                                                                                                                                                                                                                                                                                                                                                                                                      |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Access prior understanding of game mechanics.** Create a class algorithm for moving a game piece along a simple game board track, like what might be used for the game Candy Land or Sorry! You might use an existing game from your classroom,  or draw a simple segmented path on the board. As the class describes the rules or steps for playing, write the procedure for one turn in pseudocode on the whiteboard or chart paper. <br><blockquote>What does the player do first?<br>How do you know which way to move?<br>How do you know how far to move?</blockquote>                                                                                                                                                                                                                                                                                   | Emphasize that the steps for a player’s turn should be done in a specific sequence: you have to roll a die or draw a card fist, then move the player piece according to the rules.                                                                                                                                                                                                                                                       |
| 2   | **Have students build their own game path.** Give each pair of students a *[[boosts-bumps-game-board-paths.pdf\|Game Board Path]]* (1-10, 11-20, and so on). Have each pair practice moving forward and backward on the track, relating this movement to addition and subtraction on a number line.<br><br>As a class, decide on a “boost” to use on the game board. Assign a symbol to mean “go forward ___ spaces” when you land on it and agree on a number of spaces to move forward.<br><br>Then, decide on a “bump” (or obstacle) to use on the game board. Assign a symbol to mean “go back ___ spaces” when you land on it and agree on a number of spaces to move backward.<br><br>Have each pair add one “boost” symbol and one “bump” symbol to their track and write an algorithm for how to use their track.<br><br>![[boosts-bumps-track.png]]<br> |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 3   | **Assemble the lines of 10 into a 120-chart and try out the game as a class on a full gameboard.** <br>![[boosts-bumps-board.png]]<br>Establish the starting position and the goal for the gameboard. As a class, write the algorithm for playing in **pseudocode**, or plain language. The pseudocode should read like instructions for playing the game. You can modify the *[[boosts-bumps-sample-game-algorithm.pdf\|Sample Game Algorithm]]* to reflect the symbols and moves your class agreed on in step 2.<br>                                                                                                                                                                                                                                                                                                                                           | Establish that the path goes from right to left on each line and that you are trying to get from the top left to the bottom right to win.<br><br><br><br><br>Since it can take a while to reach the end of the larger board with only small “boosts,” you can add a “big boost” symbol (go forward 10 or more) and a “big bump” (go back 10 or more) so that the game ends faster. Modify the pseudocode to reflect the new symbols.<br> |
| 4   | **Play the class game.** Play the game on the class game board. (You can have the class split into teams and play in a whole group, or have them copy the symbols onto blank *[[boosts-bumps-120-chart.pdf\|120-charts]]* to play in smaller groups of 2-4.)<br><blockquote>How would the pseudocode help a new player know what to do?<br><br>Are there places where the pseudocode is confusing?<br><br>How could we improve it?</blockquote><br>After playing, lead a think-pair-share in which students describe following the algorithm for completing a turn.<br>                                                                                                                                                                                                                                                                                          | Encourage students to notice and describe patterns in how the pieces move and ways to express that movement.                                                                                                                                                                                                                                                                                                                             |
| 5   | **Debrief.** Ask students to respond to the prompts below through discussion, a journal entry, or an exit ticket.<br>![[boosts-bumps-exit.png]]<br><ul><li>Imagine your piece is on space 24. If you roll a 2, where should you end up?</li><br><li>How else could you describe how your piece moves? *Hint: think of addition and subtraction!*</li></ul><br>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                          |


---

## Assessment Strategies

In addition to formative assessments (see Outline above), you can use the following summative assessment.
### Anecdotal Notes with Rubric

Throughout the lesson, observe and evaluate students’ language around the folk tales and decomposition and writing process. You can use the rubric below or a similar one to take anecdotal notes.

|                                       | *Exemplary* | *Proficient*                                                                                                                                                                                             | *Developing* |
| ------------------------------------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| **Conditional Control Structures**    |             | The student identifies at least two examples of a conditional control structure within the context of the lesson. The student is able to explain how the condition affects an outcome of the story.      |              |
| **Story Decomposition**               |             | The student identifies the primary character(s), setting, and key events in their selected folk tale.                                                                                                    |              |
| **Story Representation (Pseudocode)** |             | The student creates a functional interactive story written in pseudocode including a beginning, middle, and end frame, and at least 2 branching paths that allow the story to develop in diverging ways. |              |

---

## Some Accommodations & Extensions


**For ELL Students:** Preview vocabulary words and/or folk tale examples; annotate Goldilocks story cards to support vocabulary development.

**For students with physical or cognitive disabilities:** Create visual or illustrated versions of the story cards; adapt Story Elements Flowchart to meet individual needs.

**Extensions:**
- Read “Choose Your Own Adventure” book(s) as a class and discuss conditionals in the storyline(s).
- Have students create original stories that use a list of their vocab words
- Turn student stories into interactive programs using *[Twine](twine-trail-guide)*.

---

> [!info]- License & Attribution
> This work is licensed under a [CC-BY-SA-NC 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).
> Attribute to "CodeVA 2026" or "Pealo for CodeVA 2026"
