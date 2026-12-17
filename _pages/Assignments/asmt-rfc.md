---
layout: assignment
permalink: /Assignments/RFC
title: "CS475: Computer Networks - Introduction to the RFC"


info:
  coursenum: CS475
  points: 100
  goals:
    - To explain the basic components of an RFC
  rubric:
    - weight: 14
      description: "Explain, in your own words, what an RFC is and its major common components and structure"
      preemerging: "No explanation, or it is copied text"
      beginning: "It names what an RFC is but not its components or structure"
      progressing: "It explains what an RFC is and lists most components, but does not say what you notice about structure"
      proficient: "In your own words, explains what an RFC is, names the major common components (such as abstract, status, introduction, specification, security considerations, references) and what you notice about their structure"
    - weight: 12
      description: "How RFCs separate what an implementation must do from what it may do, and the risks of non-standard optional behavior"
      preemerging: "Neither is addressed"
      beginning: "One is addressed in general terms"
      progressing: "Both are addressed, but the risks are generic or lack an example"
      proficient: "Explains the requirement words (MUST, SHOULD, MAY), and gives specific risks such as interoperability failures or security issues for handling an optional item in a non-standard way"
    - weight: 10
      description: "Review of the listed RFCs (FTP, DNS, HTTP 1.1, SMTP, XMPP, SSH)"
      preemerging: "No sign any RFC was read"
      beginning: "One or two of the six are referred to"
      progressing: "Most are referred to, but only by name"
      proficient: "Answers use evidence from several of the listed RFCs (for example, a quoted requirement or section) so it is clear they were read"
    - weight: 12
      description: "Registrar protocol: the questions and answers needed to learn course availability and register"
      preemerging: "No questions and answers"
      beginning: "A few questions, with no answers or no standard form"
      progressing: "Most needed steps (find a course, register, confirm) are given as standardized exchanges, with a gap"
      proficient: "A complete standardized set of questions and answers covers availability, registration and confirmation, identical in every conversation"
    - weight: 10
      description: "Errors that can occur and the messages for each"
      preemerging: "No errors are considered"
      beginning: "One error (such as a full class) is named"
      progressing: "Several errors are named, but without distinct messages"
      proficient: "Several errors (class full, unknown course, schedule conflict, and others) each have their own message"
    - weight: 12
      description: "Flow chart: states, arrows as messages, and registering course after course until finished"
      preemerging: "No flow chart"
      beginning: "A diagram exists, but arrows are not messages or the loop is missing"
      progressing: "A flow chart with messages as arrows, but registration cannot continue one course at a time, or an error path is missing"
      proficient: "A flow chart whose arrows are messages sent or received lets a student register, learn the result, and continue one course at a time until finished"
    - weight: 6
      description: "Message format: an opcode (unique number) followed by information, written down"
      preemerging: "No message format"
      beginning: "Messages have no opcodes"
      progressing: "Opcodes exist, but they are not unique or the rest of the format is missing"
      proficient: "Every message has a unique opcode and a stated format for the rest of its content, and the format is written down"
    - weight: 4
      description: "Submitted on time"
      preemerging: "Submitted more than 5 days after the due date, in final exams week (nothing is accepted then), or not before the deliverable closed 10 days after the due date"
      beginning: "Submitted 2 to 5 days after the due date, so 20% to 50% was taken off under the late policy (10% per day)"
      progressing: "Submitted within 1 day after the due date, so 10% was taken off under the late policy"
      proficient: "Submitted on or before the due date and time, with no late penalty"
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no document attached)"
      beginning: "Submitted, but two or more things are wrong: the course submission page in Canvas, as a written submission not used as the directions say, wrong file type, more than one conflicting submission, or links that do not open"
      progressing: "Submitted in the right place and form with one small problem: the flow chart is missing or does not open"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas, as a written submission), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it"
    - weight: 5
      description: "Documentation"
      preemerging: "The written work has no structure and cannot be followed"
      beginning: "The written work is hard to follow: answers are not tied to the questions, or the message format is not stated"
      progressing: "The written work is clear with one gap (for example one answer is not labeled, or the message format is described only in part)"
      proficient: "Answers are labeled to match the questions, each in complete sentences, and the message format you chose is written down so someone else could use it"
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing (the written answers, the flow chart and the message format description)"
      beginning: "Two or more required items are missing or will not open (answers, flow chart, message format)"
      progressing: "Every required item is present, but one will not open, is empty, or is the wrong version"
      proficient: "Every required item is present, opens, and is the final version: the written answers, the flow chart and the message format description"
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in unrelated material: drafts, photos of unrelated notes, and copied RFC text beyond short quotes, IDE and operating system files, copies of old versions, or secrets such as passwords or keys"
      beginning: "Several unneeded items are included (for example drafts, photos of unrelated notes, and copied RFC text beyond short quotes, IDE or operating system files, or duplicate and old copies)"
      progressing: "One unneeded item is included (for example a stray backup, an IDE folder, or a hidden system file)"
      proficient: "Only the required items are included: no drafts, photos of unrelated notes, and copied RFC text beyond short quotes, no IDE or operating system files, no duplicate or old copies, no large data files, and no passwords or keys"
    - weight: 3
      description: "Organization"
      preemerging: "Sections are in no order, and the flow chart is on a separate unlabeled page or unreadable"
      beginning: "Some sections can be found, but the order or layout hides which part answers which question"
      progressing: "Sections are in the order of the assignment, with minor layout problems (small or crowded diagram)"
      proficient: "Sections follow the order of the assignment (RFC questions, then protocol design), the flow chart is legible, and formatting is consistent"
    - weight: 3
      description: "Naming"
      preemerging: "The file has a default or unclear name (such as Document1), with no name or pseudonym"
      beginning: "The name does not say what the file is, or items inside are unlabeled"
      progressing: "The file name or headings give the course and assignment, with a small inconsistency"
      proficient: "The file is named for the course, the assignment and your name or pseudonym, headings match the questions, and the diagram and message formats are labeled"
      
tags:
  - rfc
  
---

## The RFC

Review the following standard Request for Comments (RFC) documents, which describe the message formats and workflow of protocols.

- FTP: [RFC 959](https://tools.ietf.org/html/rfc959) 
- DNS [RFC 1034](https://tools.ietf.org/html/rfc1034) 
- HTTP 1.1: [RFC 2616](https://tools.ietf.org/html/rfc2616) 
- SMTP: [RFC 2821](https://tools.ietf.org/html/rfc2821) 
- XMPP: [RFC 3920](https://tools.ietf.org/html/rfc3920) 
- SSH: [RFC 4250](https://tools.ietf.org/html/rfc4250)

Describe, in your own words, what an RFC is.  What are the major components common to each RFC, and what do you notice about their structure?  How do RFC documents differentiate between what an implementing program *must* do, and what a program can optionally do? If an implementing program handles a protocol concept in an optional but non-standard way, what are the risks?

This spoof [RFC 2324](https://tools.ietf.org/html/rfc2324) describes an HTTP-like protocol for controlling a cofee pot, and is a great place to start when reading about the types of standards proposed by an RFC.

## Designing a Protocol

Imagine that the course registration process did not involve using a computer to sign up for classes using a web-page.  Instead, you called the Registrar on the telephone, and let them know which classes you wished to take.  In turn, the Registrar would inform you if you are able to take those classes, and, if so, would register you for those classes and confirm your schedule.

The Registrar wishes to do this as efficiently as possible, and so students would ask standardized questions (in other words, every student conversation should be exactly the same).  

1. What questions and answers might you ask of the Registrar to learn about course availability and to register for classes?
2. What errors might you anticipate (as an example, a class might be full), and what messages should be sent back and forth to note the different types of errors?
3. Diagram a **flow chart** that allows a student to register for a course, learn whether their registration was successful, and continue registering for courses, one-by-one, until the registration process is complete.  Each arrow connecting the states in your flow chart should represent a message sent or received.  Each message should have an opcode (a unique number), followed by more information in whatever format you choose (more numeric codes, text, or a combination of the two).  Write down the format you chose for your messages!

## What to Turn In

1. Your written answers about RFCs, labeled to match the questions, as a Canvas written submission or a single pdf or docx file.
2. Your answers to the three Registrar protocol questions, with your flow chart as an image or pdf that is easy to read.
3. A description of the message format you chose, written so that someone else could use it.
4. Name your files and the folder or zip `<assignment>-<lastname>` (for example `rfc-mongan.pdf`), since this page does not give its own naming rule, and use the style guide for names inside your code.
5. Submit in Canvas on the course submission page for this assignment. Do not paste long passages from the RFCs; short quotes with the RFC number are fine.
