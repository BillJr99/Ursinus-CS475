---
layout: assignment
permalink: /Assignments/RFC
title: "CS475: Computer Networks - Introduction to the RFC"


info:
  coursenum: CS475
  points: 100
  purpose: "Every protocol on the Internet is defined in a document called an RFC. Learning to read one, and then to write the beginnings of your own, prepares you to implement real protocols in the rest of the course."
  goals:
    - To explain the basic components of an RFC
  rubric:
    - weight: 13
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
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 5
      description: "Documented"
      preemerging: "The written work has no structure and cannot be followed."
      beginning: "The written work is hard to follow: answers are not tied to the questions, or the message format is not stated."
      progressing: "The written work is clear with one gap, such as one unlabeled answer, or nothing says what AI tools you used."
      proficient: "Answers are labeled to match the questions, each in complete sentences, the message format you chose is written down so someone else could use it, and a last line says what AI tools you used and how, or that you used none."
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing."
      beginning: "Two or more of these are missing or will not open: the written answers, the flow chart and the message format description."
      progressing: "Every item is present, but one will not open, is empty, or is the wrong version."
      proficient: "The written answers, the flow chart and the message format description are all present, open, and are the final version."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in drafts, unrelated notes and copied RFC text."
      beginning: "Several unneeded items are included, such as drafts, photos of unrelated notes or long passages copied from an RFC."
      progressing: "One unneeded item is included, such as a stray draft or a long quote."
      proficient: "Only the required items are included: no drafts, unrelated notes, copied RFC text beyond short quotes with the RFC number, or old copies."
    - weight: 3
      description: "Well organized"
      preemerging: "Sections are in no order, and the flow chart is on a separate unlabeled page or unreadable."
      beginning: "Some sections can be found, but the order hides which part answers which question."
      progressing: "Sections follow the order of the assignment, with minor layout problems such as a small or crowded diagram."
      proficient: "Sections follow the order of the assignment (RFC questions, then protocol design), the flow chart is legible, and formatting is consistent."
    - weight: 3
      description: "Properly named"
      preemerging: "The file has a default or unclear name (such as Document1)."
      beginning: "The name does not say what the file is, or items inside are unlabeled."
      progressing: "The file name and headings are clear, with a small inconsistency."
      proficient: "File names follow the ones this page gives, or else one reasonable convention of your own, used for all your course files. Headings match the questions, and the diagram and message formats are labeled."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no document attached)"
      beginning: "Submitted, but two or more things are wrong: it is not in the place the directions name, it is the wrong file type, there is more than one conflicting submission, or links do not open"
      progressing: "Submitted in the right place and form with one small problem: the flow chart is missing or does not open"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas, as a written submission), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it"

tags:
  - rfc

---

## What to Do

You will read about real protocols, and then design a small one.

### Part 1: Read Some RFCs

1. Read the first few sections of at least three of these Request for Comments (RFC) documents. Each one describes the message formats and workflow of a protocol.

   - FTP: [RFC 959](https://tools.ietf.org/html/rfc959)
   - DNS: [RFC 1034](https://tools.ietf.org/html/rfc1034)
   - HTTP 1.1: [RFC 2616](https://tools.ietf.org/html/rfc2616)
   - SMTP: [RFC 2821](https://tools.ietf.org/html/rfc2821)
   - XMPP: [RFC 3920](https://tools.ietf.org/html/rfc3920)
   - SSH: [RFC 4250](https://tools.ietf.org/html/rfc4250)

   The spoof [RFC 2324](https://tools.ietf.org/html/rfc2324) describes an HTTP-like protocol for controlling a coffee pot. It is a good place to start, because it has the same parts as a real one.
2. Answer these questions in your own words, with evidence from the RFCs you read, such as a short quote or a section number:

   - What is an RFC? What major components do they share, and what do you notice about their structure?
   - How does an RFC tell an implementation what it *must* do from what it *may* do?
   - If a program handles an optional part of a protocol in a non-standard way, what are the risks?

### Part 2: Design a Protocol

Imagine that registering for classes did not use a web page. You would call the Registrar on the telephone and say which classes you want. The Registrar would tell you whether you can take them and, if so, register you and confirm your schedule. To work efficiently, the Registrar wants every conversation to be exactly the same, with the same questions and the same kind of answers.

1. Write the questions and answers you would exchange to learn which courses are available and to register for one.
2. List the errors you expect (for example, a class might be full), and the messages that report each one.
3. Draw a flow chart. A student registers for a course, learns whether it worked, and continues one course at a time until finished. Each arrow between states is a message sent or received.
4. Give each message an opcode (a unique number), followed by more information in a format you choose: more numeric codes, text, or both. Write down the format you chose.

## What to Turn In

Submit on the course submission page for this assignment in Canvas:

- Your written answers about RFCs, labeled to match the questions, as a written submission or as one pdf or docx file.
- Your answers to the Registrar questions, with your flow chart as an image or pdf that is easy to read.
- A description of the message format you chose, written so that someone else could use it.

This page does not prescribe file names. Name your files clearly and use the same convention for all of them. Do not paste long passages from the RFCs. Short quotes with the RFC number are fine.

## How It Is Graded

The rubric below has one row for each question and each design item above, plus rows for turning the work in on time, documenting it, including every item, leaving out anything extra, organizing it, and naming it. The Proficient column is a checklist: if your work matches every entry, you have full credit.

## Self-Check

Before you submit, check that:

- You can explain what an RFC is without looking at your notes.
- You give an example of a MUST, a SHOULD and a MAY from an RFC you read.
- Every conversation in your protocol would go the same way, with each error having its own message.
- Every arrow in your flow chart is a message with an opcode, and the chart ends when registration is finished.
- Another student could use your message format to write a program, without asking you what you meant.
