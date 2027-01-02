---
layout: assignment
permalink: /Assignments/FSM
title: "CS475: Computer Networks - Finite State Machine"


info:
  coursenum: CS475
  points: 100
  purpose: "A network protocol is a state machine: it remembers where a conversation stands and decides what to do next from that state and the next message. Here you build the smallest useful one, with one variable and a loop, draw it, and then run it across a socket the way a real server does."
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
      - description: "State loop, transitions and diagram"
        one: "No state code or diagram yet."
        two: "The loop reads letters, or a diagram is started, but transitions or arrows are missing or wrong."
        three: "The loop and the state variable work for every transition, and a diagram with four states and labeled A and B arrows matches the code."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question or a blocker is described, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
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
      proficient: "The program uses only the variable state (0 to 3), with the meaning given on the page, starts it at 0, and keeps no character counts"
    - weight: 13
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
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 5
      description: "Documented"
      preemerging: "The README is missing, and the code has no comments."
      beginning: "A README exists but does not say how to run the state machine, the client and the server."
      progressing: "The README says how to run all three and where the diagram is, but the code has no comments on the transitions, or nothing says what AI tools you used."
      proficient: "The README says which language you used, how to run the state machine, the client and the server, and where the diagram is. Comments explain each transition, and a last line says what AI tools you used and how, or that you used none."
    - weight: 3
      description: "All required files included"
      preemerging: "Most of the required files are missing."
      beginning: "Two or more of these are missing or will not open: the state machine, the client, the server, the diagram and the README."
      progressing: "Every file is there, but one will not open, is empty, or is the wrong version."
      proficient: "One zip holds the state machine program, the socket client, the socket server (in separate source files), the state diagram and the README. Each opens and is the final version."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The zip is buried in build output, old copies and system files."
      beginning: "Several unneeded items are included, such as compiled files, IDE folders or old copies."
      progressing: "One unneeded item is included, such as a stray backup or a hidden system file."
      proficient: "Only the required files are in the zip, with no build output, compiled files, IDE or system files, old copies, large data files or passwords."
    - weight: 3
      description: "Well organized"
      preemerging: "The files and code have no clear structure."
      beginning: "The files are findable, but the code mixes the state logic, the input loop and the socket code together."
      progressing: "The layout is clear, with one small lapse, such as the diagram in a folder the README does not mention."
      proficient: "The state logic, input loop and socket code are easy to tell apart, and the files sit in a layout the README describes."
    - weight: 3
      description: "Properly named"
      preemerging: "Names are random or misleading (temp1, a, test2)."
      beginning: "Many names hide what a file, function or variable does."
      progressing: "Names say what they do, with a few exceptions. The variable is named state."
      proficient: "Files, functions and variables say what they do and follow the style guide. The variable is named state. File names follow the ones this page gives, or else one reasonable convention of your own, used for every file."
    - weight: 10
      description: "Revision from the first draft"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no source files attached)"
      beginning: "Submitted, but two or more things are wrong: it is not in the place the directions name, it is the wrong file type, there is more than one conflicting submission, or links do not open"
      progressing: "Submitted in the right place and form with one small problem: a file is missing or the README link does not open"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it"

tags:
  - automata
  - programming

---

## What to Do

You will write a program that tracks the parity of `A` and `B` letters without counting them. Then you will draw the same machine and send it over a socket. Work in this order.

1. Write a loop that asks the user for a letter. It keeps going while the letter is `A` or `B` and stops on any other letter.
2. Add one variable, `state`, set to `0` before the loop. It always holds an integer from `0` through `3`, and you may not keep any other count of the letters. Its meaning is:

   | `state` | `A` letters so far | `B` letters so far |
   |---|---|---|
   | `0` | even | even |
   | `1` | odd | even |
   | `2` | even | odd |
   | `3` | odd | odd |

3. Inside the loop, add a conditional that looks at the letter and the current `state`, and sets the new `state`. There are eight cases (four states, two letters). Here is one to copy the pattern from: in state `0`, an `A` makes the `A` count odd and leaves the `B` count even, so the new state is `1`. Work out the other seven the same way, and print `state` after each letter.
4. Draw a diagram with four circles (the states). From each circle draw one arrow labeled `A` and one labeled `B` to the state your program moves to. A clear photo of a hand drawing is fine.
5. Write a socket client and a socket server in separate source files. The client sends the letters one at a time. The server runs the same state machine and sends back the state number after each letter, and the client prints it. The [Socket Programming activity]({{ site.lia_viewer_url }}{{ site.raw_pages_url }}Activities/liascript-socket.md) shows the pattern for a client and a server.
6. Write the README.

## What to Turn In

Submit one zip on the course submission page for this assignment in Canvas. It holds:

- Your state machine program, in the language you choose. Say which in the README.
- Your socket client and your socket server, in separate source files.
- Your state diagram, as an image or pdf.
- A `README` that says how to run the program, the client and the server, and where the diagram is.

This page does not prescribe file names. Name your files clearly and use the same convention for all of them. Leave out build output, compiled files, IDE and operating system files, old copies and large data files. If you use a repository, add a `.gitignore`.

## How It Is Graded

The rubric below has one row for each requirement above, plus rows for turning the work in on time, documenting it, including every file, leaving out anything extra, organizing it, naming it, and using the feedback on your first draft. The Proficient column is a checklist: if your work matches every entry, you have full credit.

## Self-Check

Run these inputs through your state machine, typing one letter at a time and ending with any other letter. The state after the last `A` or `B` should match:

| Letters typed | Final `state` |
|---|---|
| `A` | `1` |
| `B` | `2` |
| `A`, `B` | `3` |
| `A`, `A` | `0` |
| `A`, `A`, `B` | `2` |
| `B`, `A`, `B`, `B` | `3` |

Then check that:

- Your program never keeps a count of the letters.
- Every one of the eight cases is in your conditional, and your diagram has the same eight arrows.
- The server prints the same states as your local program for the same input.
