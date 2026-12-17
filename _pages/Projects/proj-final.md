---
layout: assignment
permalink: /Projects/Final
title: "CS475: Computer Networks - Final Project"


info:
  coursenum: CS475
  points: 100
  goals:
    - To demonstrate the fundamental concepts of networking in a unified project
    - To work effectively as a member of a small group using collaborative tools for software development
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Problem and scope"
        one: "The problem or the goal is unclear."
        two: "The problem is stated, but the scope is too big or too vague to finish."
        three: "A clear problem and a scope you can finish in the time left."
      - description: "Plan and milestones"
        one: "No plan for the remaining work."
        two: "A plan, but the steps or dates are missing."
        three: "Steps with dates and who does what, ready to check against."
      - description: "Evidence of progress"
        one: "No work to show yet."
        two: "Some work to show, but little of it supports the plan."
        three: "Work you can show that supports the plan, with what you learned so far."
      - description: "Submitted on time"
        one: "Submitted more than 5 days late or not before it closed."
        two: "Submitted 2 to 5 days late (10% off per day)."
        three: "Submitted on or before the due date and time."
      - description: "Documentation"
        one: "No notes on the protocol or how to run the work so far."
        two: "Notes exist, but they do not say how to run the work or who did what."
        three: "A short README or notes say what works, how to run it, and who did what."
      - description: "Files, organization and naming"
        one: "Files are missing, unnamed, or mixed with build output and old copies."
        two: "The needed files are there, but with extra junk or unclear names."
        three: "The needed files only, in a clear layout, with the names the assignment specifies, or else a reasonable, consistent convention of your choosing."
  rubric:
    - weight: 4
      description: "Approved proposal: group names, project summary and each member's responsibilities, sent by each student"
      preemerging: "No proposal was sent, or it was sent after the 3-day deadline and the project was assigned"
      beginning: "A proposal was sent, but without one of: names, summary or responsibilities"
      progressing: "A proposal with all three was sent, but not by every member or after approval was needed"
      proficient: "Every student sent the identical proposal (names, summary, responsibilities) within 3 days, and it was approved by the instructor before work began"
    - weight: 12
      description: "Protocol implemented with at least two peers that interact (for example client and server)"
      preemerging: "The program fails to compile or run, or there is only one peer"
      beginning: "Two peers exist, but they cannot complete an exchange"
      progressing: "Two peers interact for the main workflow, with a defect in one case"
      proficient: "At least two peers interact correctly through the protocol you designed, and the program runs from the README steps"
    - weight: 10
      description: "Multiple simultaneous connections using threaded socket programming"
      preemerging: "Only one connection works"
      beginning: "Threads exist, but a second client blocks"
      progressing: "Multiple connections work, but with a race or shared-state defect"
      proficient: "Several connections are served at the same time using threads, shown in a test"
    - weight: 10
      description: "Correctness on test inputs and in the general case"
      preemerging: "Fails on the test inputs due to major issues"
      beginning: "Fails on test inputs due to minor issues"
      progressing: "Correct on test inputs, but would fail in a general case"
      proficient: "Correct on test inputs and reasonably expected to work in the general case"
    - weight: 8
      description: "Protocol description: message units"
      preemerging: "Message units are not described"
      beginning: "Some messages are named with no fields"
      progressing: "Messages are described with fields, but not all"
      proficient: "Every message unit (its fields, sizes, formats and meaning) is described so another person could implement it"
    - weight: 8
      description: "Protocol description: workflow"
      preemerging: "The workflow is not described"
      beginning: "The workflow is described in general terms"
      progressing: "The workflow is described, but errors or ending are missing"
      proficient: "The full workflow (setup, exchange, errors and ending) is described, with a diagram or ordered steps, at a level another person could implement"
    - weight: 8
      description: "Live presentation: summary, demo, broader impacts, challenges and methods; every student speaks"
      preemerging: "No presentation, or it was not about the project"
      beginning: "A summary only, or not every student spoke"
      progressing: "A summary, demo and broader impacts, with every student speaking"
      proficient: "A summary, a working demo, broader impacts, challenges overcome and how the team developed the system, with every student speaking"
    - weight: 6
      description: "Version control: each student's meaningful contributions (or initials in comments)"
      preemerging: "No evidence of who contributed"
      beginning: "Contributions from only one student"
      progressing: "Several students contributed, but some commits are not meaningful"
      proficient: "Every student has meaningful commits (or initialed code sections if version control is not used)"
    - weight: 4
      description: "Submitted on time"
      preemerging: "Submitted more than 5 days after the due date, in final exams week (nothing is accepted then), or not before the deliverable closed 10 days after the due date"
      beginning: "Submitted 2 to 5 days after the due date, so 20% to 50% was taken off under the late policy (10% per day)"
      progressing: "Submitted within 1 day after the due date, so 10% was taken off under the late policy"
      proficient: "Submitted on or before the due date and time, with no late penalty"
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no source files attached)"
      beginning: "Submitted, but two or more things are wrong: the course submission page in Canvas or the repository link the instructor names (one per team) not used as the directions say, wrong file type, more than one conflicting submission, or links that do not open"
      progressing: "Submitted in the right place and form with one small problem: a file is missing or the README link does not open, or the team members are not all listed"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas or the repository link the instructor names (one per team)), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it; all team members (2 to 3) are named"
    - weight: 5
      description: "Documentation"
      preemerging: "No README or comments, so a grader cannot tell how to build or run the program"
      beginning: "A README or comments exist but leave out how to build and run it, or restate the code line by line (the README also gives the protocol description, how to run it, and who did what)"
      progressing: "A README with build and run steps and comments or docstrings on most functions, with one gap (the README also gives the protocol description, how to run it, and who did what)"
      proficient: "A README that says how to build and run the program and what to expect (the README also gives the protocol description, how to run it, and who did what), plus comments or docstrings that explain the non-obvious parts of every function and class"
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing (all source files, the README, the protocol description, the presentation slides and the group proposal)"
      beginning: "Two or more required items are missing or will not open (source, README, protocol description, presentation)"
      progressing: "Every required item is present, but one will not open, is empty, or is the wrong version"
      proficient: "Every required item is present, opens, and is the final version: all source files, the README, the protocol description, the presentation slides and the group proposal"
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in unrelated material: build output and compiled files (such as .class files, __pycache__, node_modules), IDE and operating system files, copies of old versions, or secrets such as passwords or keys"
      beginning: "Several unneeded items are included (for example build output and compiled files (such as .class files, __pycache__, node_modules), IDE or operating system files, or duplicate and old copies)"
      progressing: "One unneeded item is included (for example a stray backup, an IDE folder, or a hidden system file)"
      proficient: "Only the required items are included: no build output and compiled files (such as .class files, __pycache__, node_modules), no IDE or operating system files, no duplicate or old copies, no large data files, and no passwords or keys"
    - weight: 3
      description: "Organization"
      preemerging: "Files are in one unsorted pile, code is not grouped in a way a reader can follow, and formatting is inconsistent"
      beginning: "Some structure is visible, but the client, server and shared code in clear folders, with the presentation and documents kept apart is unclear or formatting changes from file to file"
      progressing: "The client, server and shared code in clear folders, with the presentation and documents kept apart is clear with minor lapses in ordering, indentation or consistent formatting"
      proficient: "The client, server and shared code in clear folders, with the presentation and documents kept apart is clear and logical, code is in a sensible order (setup, main logic, helpers), and indentation and formatting are consistent in every file"
    - weight: 3
      description: "Naming"
      preemerging: "Names are random or misleading (for example temp1, a, test2) and the submission has no recognizable name"
      beginning: "Many names do not follow the style guide or hide what a file, class or function does"
      progressing: "Names follow the style guide with a few exceptions"
      proficient: "Files, classes, functions and variables follow the style guide and say what they do, and the files use the names the assignment specifies, or else a reasonable, consistent convention of your choosing"
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
tags:
  - project
  
---

In this project, you will propose a topic of your choosing and a group of at least 2 and up to 3 total members.  The project must be approved by the instructor before it may commence, but the topic is entirely up to you.  Multidisciplinary projects with a broader impact are encouraged, and you are welcome to collaborate with a stakeholder outside the department for inspiration on potential projects (this person is not to contribute code, only disciplinary context).

You may use git or another version control system to coordinate between your team.  **Each student shall contribute by checking in meaningful contributions to the project on the version control system.  If a version control system is not used, code sections should be commented with the initials or recognized pseudonym of the student.**

You may design, document, implement a protocol of your choosing, including the message units and the protocol workflow.  Your implementation will have at least two peers (for example, a client and a server) that interact with one another.  Your project should support multiple simultaneous connections via threaded socket programming.  Some possible projects might include:

- A secure chat program that allows users to chat with the entire group, or to a specific destination
- A game played by multiple people, such as a card or board game

Finally, prepare as a team a project presentation that you will present live to the class for final presentations.  **Each student must have a speaking role** at the presentation.

## Group Formation

To form a group, students should draft a text document including the names of all students in the group, a summary of the proposed project, and a breakdown of each student's responsibilities on the team.  **Each student** should send this identical document to me for approval via e-mail.  I will respond via e-mail to the **entire** group notifying them that the project has been approved, and which members are on the team.  If I add or remove members from the team, I will notify the entire group via e-mail.  This shall constitute agreement of the project responsibilities by all members of the team.

Students who do not submit the proposal document described above (even if they are named in another group's proposal) within 3 days of the project hand-out date will be assigned to a group and notified via e-mail.

Should a member of the team fail to participate to the standards set in the proposal document described above, one or more members of the group shall notify that student via e-mail of specific tasks from the proposal document that have been agreed to, along with a deadline to communicate with the group (copy me on the e-mail message).  If the student does not respond within 2 days of that message, the group should notify me via e-mail, and I will investigate and, if appropriate, I may re-organize the team by moving one or more members to other groups (whom I will notify via e-mail), or by removing the student from the group (whom I will notify via e-mail).  

## What to Turn In

1. Your project source code for every peer (for example the client and the server), with each team member's contribution visible in the version control history or in initials in the code comments.
2. A `README` that gives your protocol description (message units and workflow), how to build and run the project, and who did what.
3. Your presentation slides, as a pdf or pptx file. Every team member presents live in class.
4. Your approved group proposal (the names, summary and responsibilities document), included with the first draft.
5. One submission per team: a zip file in Canvas, or the repository link if the instructor names one. Name all team members (2 to 3) in the submission.
6. Name your files clearly and use the same naming convention throughout; this page does not prescribe names. For the first draft, submit your current state of the same items by its due date; the final submission is the finished version. Do not include `__pycache__`, `node_modules`, or other build output. Do not include build output, compiled files, IDE or operating system files, old copies, or large data files. If you submit a repository, add a `.gitignore` so these stay out.
