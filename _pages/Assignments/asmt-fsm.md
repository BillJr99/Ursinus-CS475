---
layout: assignment
permalink: /Assignments/FSM
title: "CS475: Computer Networks - Finite State Machine"


info:
  coursenum: CS475
  points: 100
  goals:
    - To implement a finite state machine as a loop with a conditional
    - To relate state machines to network protocols
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but not how you will test them."
        three: "A clear plan: the steps, the data you need, and how you will check it works."
      - description: "Working start"
        one: "Little or no code runs yet."
        two: "Part of the program runs, or it runs only on the simplest case."
        three: "The core of the program runs on a simple case, and you can show it."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question or a blocker is described, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
  rubric:
    - weight: 54
      description: Algorithm Implementation
      preemerging: The algorithm fails on the test inputs due to major issues, or the program fails to compile and/or run
      beginning: The algorithm fails on the test inputs due to one or more minor issues
      progressing: The algorithm is implemented to solve the problem correctly according to given test inputs, but would fail if executed in a general case due to a minor issue or omission in the algorithm design or implementation
      proficient: A reasonable algorithm is implemented to solve the problem which correctly solves the problem according to the given test inputs, and would be reasonably expected to solve the problem in the general case
    - weight: 27
      description: Code Quality and Documentation
      preemerging: Code commenting and structure are absent, or code structure departs significantly from best practice, and/or the code departs significantly from the style guide
      beginning: Code commenting and structure is limited in ways that reduce the readability of the program, and/or there are minor departures from the style guide
      progressing: Code documentation is present that re-states the explicit code definitions, and/or code is written that mostly adheres to the style guide
      proficient: Code is documented at non-trivial points in a manner that enhances the readability of the program, and code is written according to the style guide
    - weight: 9
      description: Writeup and Submission
      preemerging: An incomplete submission is provided
      beginning: The program is submitted, but not according to the directions in one or more ways (for example, because it is lacking a readme writeup)
      progressing: The program is submitted according to the directions with a minor omission or correction needed
      proficient: The program is submitted according to the directions, including a readme writeup describing the solution        
      
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
tags:
  - automata
  - programming
  
---

Write a program that asks the user to type either a letter `A` or a letter `B`, in a loop.  They may type any other letter when finished.   You are to determine whether the number of `A` and `B` characters entered are each odd (for example, 1 `A` and 3 `B` characters).  However, you may not count the characters directly.  Instead, you have a single variable called `state` which you may set to an integer from `0` through `3`.  Here are the rules for this variable:

- Let `0` represent that the number of `A` and `B` characters are each even.  
- Let `1` represent that the number of `A` characters is odd while the number of `B` characters is even.  
- Let `2` represent that the number of `A` characters is even while the number of `B` characters is odd.  
- Let `3` represent that the number of `A` and `B` characters are each odd.  

Implement this program with a loop and a conditional that checks the input character and the current state value, setting the new state value appropriately each time through the loop.

Then, draw a diagram representing these states, and from each state, draw an arrow labeled `A` and one labeled `B` to the appropriate next state that you wrote in your program.

When finished, implement a socket program that sends these characters one at a time to a server, who responds with the current state number reached by reading this character.
