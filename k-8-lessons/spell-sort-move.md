---
title: "Spell It, Sort It, Move It: Moving Along Strings"
authors: Michelle Pealo
short: Students categorize letters in “strings” of text according to attributes and use those attributes as conditions to be met when traveling along the word or phrase.
long: In this unplugged lesson, students learn that a word or phrase can be a "string" of text, a line of characters in a particular order. Students sort and label the letters in their strings by attributes such as consonant or vowel, curved or straight, and tall or short. Then they assign a number value to each attribute (for example, vowels = 2, consonants = 1) and use those values to hop along the string, moving the matching number of spaces for each letter. Along the way, they practice classifying, following rules, and noticing how the same string can lead to different paths depending on the values chosen.
grades: "1"
subjects: Computer Science, English
standards: 1.AP.1, 1.AP.2
tags:
---

# Spell It, Sort It, Move It: Moving Along Strings

by Michelle Pealo

`⬡ Subject/Topic: Algorithms & Programming` · `⬡ Duration: 45 min` · `⬡ Grade Band: 1'

---

## Summary

In this unplugged lesson, students learn that a word or phrase can be a "string" of text, a line of characters in a particular order. Students sort and label the letters in their strings by attributes such as consonant or vowel, curved or straight, and tall or short. Then they assign a number value to each attribute (for example, vowels = 2, consonants = 1) and use those values to hop along the string, moving the matching number of spaces for each letter. Along the way, they practice classifying, following rules, and noticing how the same string can lead to different paths depending on the values chosen.

| **Grade Level:** 1 | **Topic Area:** Algorithms & Programming | **Estimated Lesson Duration:** 45 min |
| ------------------ | ---------------------------------------- | ------------------------------------- |

---

## Learning Objectives

> [!abstract] The students will be able to . . .
> 1. Identify a word or phrase as a “string” of text.
> 2. Categorize and label individual letters according to their attributes (e.g., consonant/vowel, curved/straight, hard/soft, tall/short).
> 3. Follow an algorithm that assigns a value to each attribute and moves along the string according to that value.

---

## Standards Alignment

| Subject Area     | Standards                                                                                                     |
| ---------------- | ------------------------------------------------------------------------------------------------------------- |
| Computer Science | • **Virginia SOLs:** 1.AP.1; 1.AP.2<br>• **CSTA K-12 Standards:** E1-ALG-PS-01; EK-ALG-ML-02                  |
| English          | • **Virginia SOLs:** 1.FFR.2; 1.FFR.3<br>• **Common Core:** CCSS.ELA-Literacy.L.1.6; CCSS.ELA-Literacy.RF.1.2 |

---

## Materials

- Whiteboard or chart paper and markers
- *[[spell-sort-move-letter-cards.pdf|Letter Cards]]*
- *[[spell-sort-move-cvce-cards.pdf|CVC/CVCe Cards]]*
- *[[spell-sort-move-segmenting-frames.pdf|Segmenting Frames]]* handout
- Pencils
- Optional: Clipboards for students to use during the word hunt

---

## Vocabulary

| Term       | Definition                                                                                                                                                                                                                           |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| algorithm  | Finite and specified set of step-by-step instructions designed to solve a problem or perform a task.                                                                                                                                 |
| attribute  | Characteristic or quality that helps us describe and differentiate objects or data (i.e., color, size, shape, weight, position, number, or texture).                                                                                 |
| classify   | To put things into groups based on common attributes, like color, shape, size, or type.                                                                                                                                              |
| pseudocode | An algorithm written in plain language instead of a programming language.                                                                                                                                                            |
| string     | A string is a series of letters, numbers, or symbols. It can represent things like a name, address, or song title. Common operations with strings include finding their length, joining them together, and extracting parts of them. |

---

## Before the Lesson

Students engaging in this lesson should be able to name each letter and be familiar with vowels and consonants. You may want to prepare for the “sometimes y” question or to choose strings without y. Letter shape vocabulary like curved, straight, tall, and short may also be unfamiliar, so model them with a few letters first (b, d, and l are tall; a, c, and e are short; o and s are curved; l and t have straight lines). Throughout the lesson, name the computer science ideas explicitly so students and observers can see the CS science at work: strings are data, sorting letters by attributes is classification, and following the hop rules is an algorithm.

---

## Lesson Outline

| #   | Activity                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Annotations & Notes                                                                                                                                                                                                                                                                                                                                                                                                                    |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Access prior understanding of classification by attributes.** In pairs, have students sort letters and/or words by their attributes. They can use the *[[spell-sort-move-letter-cards.pdf\|Letter Cards]]* to create an open sort, in which students decide on and name the categories that they create (rounded/straight lines, tall/short, vowel/consonant, etc.), and they can use the *[[spell-sort-move-cvce-cards.pdf\|CVC/CVCe Cards]]* to complete a closed sort, in which the categories are pre-selected for them. You can also substitute other sorts to match the needs of your students.<br><blockquote>Noticing attributes can help us make decisions about text when we read, write, and play!</blockquote> | Possible categories for an open letter sort: consonant / vowel; round lines / straight lines / both round and straight<br>Possible categories for a closed word sort: CV / CVC (open vs. closed syllable); CVC / CVCE (short vs. long vowel pattern)                                                                                                                                                                                   |
| 2   | **Segment words by letter or sound.** Model finding one or two words around the room and writing them into frames in the *[[spell-sort-move-segmenting-frames.pdf\|Segmenting Frames]]* handout. <br><br>![[spell-sort-move-sample.png]]<br><br>Introduce the idea of each word being a **string**, or a series of letters, numbers, or symbols. Text strings can be long or short, single words or combinations of words.                                                                                                                                                                                                                                                                                                   | If your students are used to putting letter combinations into segmenting boxes, they should do that here for consistency. Otherwise, it is fine for them to put a single letter in each box as the focus is not noticing the attributes of the letters.<br><br><br><br><br><br><br>A string can be any line of characters in order, including a phrase or even nonsense letters, but for this activity, focus on words and/or phrases. |
| 3   | **Play a game using a string as a game path.** Introduce an algorithm for playing a game that uses the word strings you just created as game paths. You will try to get from the first letter to the last letter of the string.<br><blockquote>Starting on the first letter of a string:<br><ol><li>Check the letter in the box<br></li><li>If it is a consonant, move forward 2 spaces.<br></li><li>If it is a vowel, move back 1 space.</li></ol><br>Repeat (it’s a loop!)</blockquote><br>Test the algorithm with a few of your model words to make sure students understand how to follow the algorithm.<br>![[spell-sort-move-animation.gif]]                                                                           | Emphasize that the class chooses the values (vowels = 2 or vowels = 3) in the algorithm, and that changing them changes the path. A program’s output depends on its rules.                                                                                                                                                                                                                                                             |
| 4   | **Go on a text string hunt around the classroom or school.** Have students spend about 10 minutes searching for interesting words or phrases and copying them into frames on the *[[spell-sort-move-segmenting-frames.pdf\|Segmenting Frames]]* handout. They should use the class algorithm on these strings to find out how a player could travel along the string as a game path. <br><blockquote><ul><li>Can you find a string that you can reach the end of quickly?<br></li><li>Can you find a string that you can never reach the end?</li></ul></blockquote>                                                                                                                                                         | This activity could be repeated throughout the year in small groups or during centers.                                                                                                                                                                                                                                                                                                                                                 |
| 5   | **Debrief as a class.** Have students bring their completed *[[spell-sort-move-segmenting-frames.pdf\|Segmenting Frames]]* handouts back to a group gathering space and invite them to Think-Pair-Share to discuss their work. <br><blockquote><ul><li>Which text strings did you find that you could get to the end?<br></li><li>Were there text strings that were impossible to reach the end of?<br></li><li>What about those strings do you think made them that way?</li></ul></blockquote>                                                                                                                                                                                                                             | Some strings may result in a "forever loop," in which the arrangement of vowels and consonants could result in the same movements. In the word *nineteen*, the letter combination *t-e-e* forces the player to move (forward 2, then backward 1, then backward 1 again) forever.                                                                                                                                                       |
| 6   | **Journal Reflection / Exit Ticket:** Ask students to respond to the question below by circling their choice and (optional) recording their reasoning in a voice note.<br><blockquote>If you followed the same algorithm you used in today’s activity, which of the words below do you think you would get to the end of the fastest? Why?<br><ul><li>Collaboration<br></li><li>Communication<br></li><li>Character<br></li><li>Respect</li></ul></blockquote>                                                                                                                                                                                                                                                               | *Collaboration* and *Communication* result in forever loops as described above. *Character* takes 7 moves to get from the first to the last letter. *Respect* takes 5 moves.                                                                                                                                                                                                                                                           |


---

## Assessment Strategies
In addition to formative assessments (see [[#Lesson Outline]] above), you can use the following summative assessment.
### Assessment: Anecdotal Notes with Rubric

Throughout the lesson, observe and evaluate students’ language around pseudocode and the attributes of letters and words. You can use the rubric below or a similar one to take anecdotal notes.

|                | *Exemplary* | *Proficient*                                                                                                                                  | *Developing* |
| -------------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| **Attributes** |             | The student successfully categorizes individual letters and/or words according to their attributes and describes the attributes used to sort. |              |
| **Algorithms** |             | The student accurately follows an algorithm written in plain language (pseudocode).                                                           |              |
| **Vocabulary** |             | In partner and class discussion, the student correctly uses *algorithm*, *attribute*, and *classify* in context.                              |              |

---
## Some Accommodations & Extensions

### For ELL Students
Pre-teach key vocabulary (algorithm, attribute, pseudocode, etc.) with visuals and/or modeling; preview the pseudocode sequence.

### For Students With Physical or Cognitive Disabilities
Have pre-filled segmenting frames available; preview the pseudocode sequence.

### Extensions
You can enrich or extend concepts learned during this lesson with additional activities like the following:
* Set up a center or independent activity in which students “Spell It, Sort It, Move It” with words from a grade level appropriate text and/or with different attributes.
* Have students assign numerical values to different attributes, then build and solve addition and subtraction number sentences as they “Spell It, Sort It, Move It” along words.


---

> [!info]- License & Attribution
> This work is licensed under a [CC-BY-SA-NC 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).
> Attribute to "CodeVA 2026" or "M. Pealo for CodeVA 2026"
