---
layout: assignment
permalink: /Projects/Final
title: "CS475: Computer Networks - Final Project"


info:
  coursenum: CS475
  points: 100
  purpose: "You bring the term together by designing a protocol of your own, building both ends of it with threads and sockets, and explaining it to the class. Working in a small team on a problem you chose is also how network software gets built in practice."
  goals:
    - To demonstrate the fundamental concepts of networking in a unified project
    - To work effectively as a member of a small group using collaborative tools for software development
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Problem and scope"
        one: "No problem or scope yet."
        two: "A problem is named, but the scope or each member's role is unclear."
        three: "A clear problem, a scope the team can finish, and each member's role."
      - description: "Plan and milestones"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but no order or dates."
        three: "A clear plan with the protocol's messages, the workflow, and milestones for each member."
      - description: "Evidence of progress"
        one: "Nothing to show yet."
        two: "Some code or a protocol sketch, but it does not run or is not shared."
        three: "Working code or a protocol description that shows real progress, with each member's contributions visible."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
  rubric:
    - weight: 4
      description: "Approved proposal: group names, project summary and each member's responsibilities, sent by each student"
      preemerging: "No proposal was sent, or it was sent after the 3-day deadline and the project was assigned"
      beginning: "A proposal was sent, but without one of: names, summary or responsibilities"
      progressing: "A proposal with all three was sent, but not by every member or after approval was needed"
      proficient: "Every student sent the identical proposal (names, summary, responsibilities) within 3 days, and it was approved by the instructor before work began"
    - weight: 11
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
      description: "Live presentation: summary, demo, broader impacts, challenges and methods; every student speaks. If you present virtually, your overall project grade cannot exceed a B. If you do not present, it cannot exceed a C."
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
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 5
      description: "Documented"
      preemerging: "The README is missing, and the code has no comments."
      beginning: "A README exists but does not say how to build and run the project."
      progressing: "The README says how to build and run it, but the protocol description or who did what is missing, or nothing says what AI tools you used."
      proficient: "The README describes the protocol (message units and workflow), how to build and run the project, and who did what, and a last line says what AI tools you used and how, or that you used none. Comments explain the message handling."
    - weight: 3
      description: "All required files included"
      preemerging: "Most of the required files are missing."
      beginning: "The source for one peer, or the slides, is missing."
      progressing: "Every file is there, but one will not open, is empty, or is the wrong version."
      proficient: "The submission holds the source for every peer (for example the client and the server), the README, and the slides as a pdf or pptx file. The first draft also includes the approved proposal. Each opens and is the final version."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in build output, `node_modules` and old copies."
      beginning: "Several unneeded items are included, such as `__pycache__`, `node_modules` or compiled files."
      progressing: "One unneeded item is included, such as a stray backup or a hidden system file."
      proficient: "Only the source, the README and the slides are included: no build output, compiled files, `node_modules`, IDE or system files, old copies or large data files."
    - weight: 3
      description: "Well organized"
      preemerging: "The project has no clear structure."
      beginning: "The code works but the peers, the message code and the thread code are mixed together."
      progressing: "The code is split into files or classes, with one doing too much."
      proficient: "Each peer, the message format code and the thread code are easy to find from the README, and the slides follow the order the page gives."
    - weight: 3
      description: "Properly named"
      preemerging: "Names are random or misleading (temp1, a, test2)."
      beginning: "Many names hide what a file, class, method or variable does."
      progressing: "Names say what they do, with a few exceptions."
      proficient: "Files, classes, methods and variables say what they do and follow the style guide. File names follow the ones this page gives, or else one reasonable convention of your own, used for every file."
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
      progressing: "Submitted in the right place and form with one small problem: a file is missing or the README link does not open, or the team members are not all listed"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas or the repository link the instructor names, one per team), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it; all team members (2 to 3) are named"

tags:
  - project

---

## What to Do

You will propose a topic of your choosing, build it with a team, and present it. The topic is up to you, and I must approve it before you start. Multidisciplinary projects with a broader impact are encouraged. You are welcome to talk with a stakeholder outside the department for inspiration. That person gives disciplinary context only, and does not contribute code.

1. **Form a team** of at least 2 and up to 3 students (see Group Formation below).
2. **Design a protocol** of your choosing. Document it, including its message units and its workflow. Some possible projects are:

   - A secure chat program that lets users chat with the entire group, or with a specific destination
   - A game played by multiple people, such as a card or board game

3. **Implement it** with at least two peers that interact (for example, a client and a server). It must support multiple simultaneous connections, using threaded socket programming.
4. **Share the work in version control.** You may use git or another version control system. **Each student shall contribute by checking in meaningful contributions to the project on the version control system. If a version control system is not used, code sections should be commented with the initials or recognized pseudonym of the student.**
5. **Present as a team**, live to the class, in the final presentations. Cover a summary, a demo, the broader impacts, and the challenges and methods. **Each student must have a speaking role.**

### Group Formation

To form a group, students should draft a text document including the names of all students in the group, a summary of the proposed project, and a breakdown of each student's responsibilities on the team. **Each student** should send this identical document to me for approval via e-mail. I will respond via e-mail to the **entire** group notifying them that the project has been approved, and which members are on the team. If I add or remove members from the team, I will notify the entire group via e-mail. This shall constitute agreement of the project responsibilities by all members of the team.

Students who do not submit the proposal document described above (even if they are named in another group's proposal) within 3 days of the project hand-out date will be assigned to a group and notified via e-mail.

If a member of the team fails to participate to the standards set in the proposal document, one or more members of the group shall notify that student via e-mail of specific tasks from the proposal document that have been agreed to, along with a deadline to communicate with the group (copy me on the e-mail message). If the student does not respond within 2 days of that message, the group should notify me via e-mail. I will investigate and, if appropriate, I may re-organize the team by moving one or more members to other groups (whom I will notify via e-mail), or by removing the student from the group (whom I will notify via e-mail).

## What to Turn In

Submit once per team, as a zip file in Canvas or as the repository link if I name one. Name all team members (2 to 3) in the submission. It holds:

- Your project source code for every peer (for example the client and the server). Each member's contribution shows in the version control history or in initials in the code comments.
- A `README` with your protocol description (message units and workflow), how to build and run the project, and who did what.
- Your presentation slides, as a pdf or pptx file. Every team member presents live in class.
- With the first draft, your approved group proposal (the names, summary and responsibilities).

For the first draft, submit your current work on the same items by its due date. The final submission is the finished version. This page does not prescribe file names. Name your files clearly and use the same convention for all of them. Leave out build output, compiled files (such as `__pycache__`), `node_modules`, IDE and operating system files, old copies and large data files. If you use a repository, add a `.gitignore`.

## How It Is Graded

The rubric below has one row for each requirement above, plus rows for turning the work in on time, documenting it, including every file, leaving out anything extra, organizing it, naming it, and using the feedback on your first draft. The Proficient column is a checklist: if your work matches every entry, you have full credit.

## Self-Check

Before you submit, check that:

- Every member sent the identical proposal and received an approval reply.
- Two or more peers run and talk to each other, and a second client can connect while the first is still connected.
- The README describes each message unit and the workflow, so someone could write a compatible peer.
- The version control history, or the initials in comments, shows work from each member.
- Every member knows which part of the presentation is theirs.
