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
      - description: "State loop and transitions"
        one: "No state code yet."
        two: "The loop reads letters, but not every transition sets the right state."
        three: "The loop and the state variable work for every transition."
      - description: "State diagram"
        one: "No diagram yet."
        two: "A diagram is started, but arrows or labels are missing."
        three: "A diagram with four states and labeled A and B arrows matches the code."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question or a blocker is described, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted more than 5 days late or not before it closed."
        two: "Submitted 2 to 5 days late (10% off per day)."
        three: "Submitted on or before the due date and time."
      - description: "Documentation"
        one: "No notes on what runs or how to run it."
        two: "Notes say what you did, but not how to run it."
        three: "A short README or comments say what runs, how to run it, and what does not work yet."
      - description: "Files, organization and naming"
        one: "Files are missing, unnamed, or mixed with build output and old copies."
        two: "The needed files are there, but with extra junk or unclear names."
        three: "The needed files only, in a clear layout, with names that follow the style guide and the assignment."
  rubric:
    - weight: 10
      description: "Loop that reads the letter A or B and stops on any other letter"
      preemerging: "There is no input loop"
      beginning: "The loop runs, but it does not stop on another letter, or it stops on A or B"
      progressing: "The loop works, but it mishandles an edge case (for example lower-case letters, or the first input)"
      proficient: "The program asks for A or B in a loop and ends cleanly when any other letter is typed"
    - weight: 12
      description: "Single state variable (0 to 3); characters are not counted directly"
      preemerging: "The program counts the A and B characters (or uses more than the one variable)"
      beginning: "A state variable exists, but a counter is also kept, or it takes values outside 0 to 3"
      progressing: "The program uses only state, but the meaning of a value does not match the page (0 = both even, 1 = A odd, 2 = B odd, 3 = both odd)"
      proficient: "Only the variable state (0 to 3) is used, with the meaning given on the page, and starts at 0, and no character counts are kept"
    - weight: 14
      description: "Conditional sets the correct next state for every state and input (all 8 cases)"
      preemerging: "Transitions are missing or the program does not run"
      beginning: "About half the transitions are right"
      progressing: "Seven of the eight, or all eight with one input-order bug"
      proficient: "Every combination of current state and input (A or B) sets the correct new state, tested on sample inputs and shown to agree with the rules"
    - weight: 14
      description: "State diagram: four states, one A arrow and one B arrow from each, matching the code"
      preemerging: "No diagram is provided"
      beginning: "A diagram is provided, but states are missing or arrows are unlabeled"
      progressing: "All four states and arrows are drawn, but one or two arrows disagree with the code"
      proficient: "A readable diagram shows states 0 to 3 and from each an arrow labeled A and an arrow labeled B to the same next state the program uses"
    - weight: 8
      description: "Socket program sends the characters one at a time to a server"
      preemerging: "There is no socket program"
      beginning: "A socket connects, but the characters are not sent one at a time"
      progressing: "Characters are sent one at a time, but a stray newline or other byte is sent too"
      proficient: "A client connects over a socket and sends each typed character individually until it quits"
    - weight: 8
      description: "Server responds with the current state number after each character"
      preemerging: "There is no server"
      beginning: "The server accepts characters but replies with something other than the state"
      progressing: "The server replies with the state, but it is wrong for some inputs, or the client does not show it"
      proficient: "The server runs the same state machine and sends back the state number reached after every character, and the client prints it"
    - weight: 4
      description: "Submitted on time"
      preemerging: "Submitted more than 5 days after the due date, in final exams week (nothing is accepted then), or not before the deliverable closed 10 days after the due date"
      beginning: "Submitted 2 to 5 days after the due date, so 20% to 50% was taken off under the late policy (10% per day)"
      progressing: "Submitted within 1 day after the due date, so 10% was taken off under the late policy"
      proficient: "Submitted on or before the due date and time, with no late penalty"
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no source files attached)"
      beginning: "Submitted, but two or more things are wrong: the course submission page in Canvas not used as the directions say, wrong file type, more than one conflicting submission, or links that do not open"
      progressing: "Submitted in the right place and form with one small problem: a file is missing or the README link does not open"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it"
    - weight: 5
      description: "Documentation"
      preemerging: "No README or comments, so a grader cannot tell how to build or run the program"
      beginning: "A README or comments exist but leave out how to build and run it, or restate the code line by line (the README also says how to run the client and server and where the diagram is)"
      progressing: "A README with build and run steps and comments or docstrings on most functions, with one gap (the README also says how to run the client and server and where the diagram is)"
      proficient: "A README that says how to build and run the program and what to expect (the README also says how to run the client and server and where the diagram is), plus comments or docstrings that explain the non-obvious parts of every function and class"
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing (the state machine program, the socket client and server, the state diagram and a README)"
      beginning: "Two or more required items are missing or will not open (the program, the client, the server, the diagram, the README)"
      progressing: "Every required item is present, but one will not open, is empty, or is the wrong version"
      proficient: "Every required item is present, opens, and is the final version: the state machine program, the socket client and server, the state diagram and a README"
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in unrelated material: build output and compiled files, and photos of the diagram taken in a way that includes other items, IDE and operating system files, copies of old versions, or secrets such as passwords or keys"
      beginning: "Several unneeded items are included (for example build output and compiled files, and photos of the diagram taken in a way that includes other items, IDE or operating system files, or duplicate and old copies)"
      progressing: "One unneeded item is included (for example a stray backup, an IDE folder, or a hidden system file)"
      proficient: "Only the required items are included: no build output and compiled files, and photos of the diagram taken in a way that includes other items, no IDE or operating system files, no duplicate or old copies, no large data files, and no passwords or keys"
    - weight: 3
      description: "Organization"
      preemerging: "Files are in one unsorted pile, code is not grouped in a way a reader can follow, and formatting is inconsistent"
      beginning: "Some structure is visible, but the local program, the client and the server kept apart, with the diagram beside them is unclear or formatting changes from file to file"
      progressing: "The local program, the client and the server kept apart, with the diagram beside them is clear with minor lapses in ordering, indentation or consistent formatting"
      proficient: "The local program, the client and the server kept apart, with the diagram beside them is clear and logical, code is in a sensible order (setup, main logic, helpers), and indentation and formatting are consistent in every file"
    - weight: 3
      description: "Naming"
      preemerging: "Names are random or misleading (for example temp1, a, test2) and the submission has no recognizable name"
      beginning: "Many names do not follow the style guide or hide what a file, class or function does (the variable is named state)"
      progressing: "Names follow the style guide with a few exceptions (the variable is named state)"
      proficient: "Files, classes, functions and variables follow the style guide and say what they do, and the submission is named the way the assignment asks (course, assignment and your name or pseudonym) (the variable is named state)"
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

## What to Turn In

1. Your state machine program, written in the language you choose (say which in your README), with the loop and conditional that track the four states.
2. Your socket client and your socket server, in separate source files.
3. Your state diagram, as an image or pdf (a clear scan or photo of a hand drawing is fine if it shows only the diagram).
4. A `README` that says how to run the program, the client and the server, and where the diagram is.
5. Name your files and the folder or zip `<assignment>-<lastname>` (for example `fsm-mongan.zip`), since this page does not give its own naming rule, and use the style guide for names inside your code.
6. Submit one zip file in Canvas on the course submission page for this assignment. Do not include build output, compiled files, IDE or operating system files, old copies, or large data files. If you submit a repository, add a `.gitignore` so these stay out.
