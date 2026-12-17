---
layout: assignment
permalink: /Assignments/TFTP
title: "CS475: Computer Networks - TFTP Protocol"


info:
  coursenum: CS475
  points: 100
  goals:
    - To implement a protocol according to its RFC
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but not how you will test them."
        three: "A clear plan: the steps, the data you need, and how you will check it works."
      - description: "State machine sketch"
        one: "No sketch yet."
        two: "A sketch is started, but not every message type has an action and response."
        three: "A sketch gives action, response and next expected message for each message."
      - description: "Server handles an RRQ"
        one: "No server code yet."
        two: "The server runs and reads an RRQ, but does not send file data."
        three: "The server answers an RRQ with DATA blocks or an ERROR."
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
      description: "State machine sketch: action, response and next expected message for each message type"
      preemerging: "No state machine sketch is provided"
      beginning: "A sketch exists, but it does not show the response or the next expected message"
      progressing: "A sketch covers most message types (RRQ, WRQ, DATA, ACK, ERROR), with one gap"
      proficient: "A sketch shows, for each message received, the action taken, the response sent and the message expected next"
    - weight: 10
      description: "Server handles an RRQ: reads the filename and sends 512-byte DATA blocks; sends ERROR if the file is missing"
      preemerging: "The server does not run or cannot read a request"
      beginning: "The server reads an RRQ but does not send file data, or sends the wrong format"
      progressing: "The server sends data and ERROR, but a case fails (for example a file that is an exact multiple of 512 bytes)"
      proficient: "The server reads the filename from the RRQ, sends the file in numbered 512-byte DATA blocks, ends on a short block, and sends an ERROR packet if the file does not exist or cannot be read"
    - weight: 8
      description: "Server handles a WRQ: ACKs and writes the received file"
      preemerging: "WRQ is not handled"
      beginning: "A WRQ is accepted, but no ACK is sent or the file is not saved"
      progressing: "The file is received and saved, but block numbers or the final ACK are wrong in some case"
      proficient: "The server replies with ACK 0, receives DATA, ACKs each block number, and writes the complete file"
    - weight: 10
      description: "Messages packed per RFC 1350 in network byte order"
      preemerging: "Messages do not follow the RFC format"
      beginning: "Some messages are right, but opcodes, block numbers or null-terminated strings are wrong"
      progressing: "All messages are right, but byte order is wrong in some case"
      proficient: "Opcodes, block numbers, filenames and modes are packed with DataInputStream and DataOutputStream or ByteBuffer in big-endian order exactly as the RFC says"
    - weight: 8
      description: "Server serves several clients at the same time using threads"
      preemerging: "Only one client can be served, and the server exits after it"
      beginning: "Threads exist, but a second client waits for the first"
      progressing: "A thread serves each client, but shared state (such as a port or file) is mishandled"
      proficient: "Each accepted request is handed to its own thread so several clients transfer at once without interfering"
    - weight: 10
      description: "Client (part two): sends RRQ and WRQ and completes transfers"
      preemerging: "No client is provided"
      beginning: "The client sends a request, but cannot complete a transfer"
      progressing: "The client can read or write a file, but not both"
      proficient: "The client sends RRQ and WRQ, handles DATA, ACK and ERROR, and downloads and uploads whole files"
    - weight: 6
      description: "Interoperates with a standard tftp client or server"
      preemerging: "No interoperability test is shown"
      beginning: "A test is shown, but it fails"
      progressing: "It works in one direction only"
      proficient: "Your server works with a standard tftp client and your client with a standard server, shown in output"
    - weight: 4
      description: "Runs from a non-privileged port"
      preemerging: "The server only runs on port 69"
      beginning: "A port option exists, but it does not work"
      progressing: "The port can be changed, but only by editing the code"
      proficient: "A command-line option chooses a non-privileged port (above 1024) for the server and client"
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
      beginning: "A README or comments exist but leave out how to build and run it, or restate the code line by line (the README also lists how to start the server and client, the port option, and how you tested interoperability)"
      progressing: "A README with build and run steps and comments or docstrings on most functions, with one gap (the README also lists how to start the server and client, the port option, and how you tested interoperability)"
      proficient: "A README that says how to build and run the program and what to expect (the README also lists how to start the server and client, the port option, and how you tested interoperability), plus comments or docstrings that explain the non-obvious parts of every function and class"
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing (the server source, the client source, the state machine sketch and a README)"
      beginning: "Two or more required items are missing or will not open (server, client, sketch, README)"
      progressing: "Every required item is present, but one will not open, is empty, or is the wrong version"
      proficient: "Every required item is present, opens, and is the final version: the server source, the client source, the state machine sketch and a README"
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in unrelated material: build output and compiled files (such as .class files, dist or build folders) and test files that were transferred, IDE and operating system files, copies of old versions, or secrets such as passwords or keys"
      beginning: "Several unneeded items are included (for example build output and compiled files (such as .class files, dist or build folders) and test files that were transferred, IDE or operating system files, or duplicate and old copies)"
      progressing: "One unneeded item is included (for example a stray backup, an IDE folder, or a hidden system file)"
      proficient: "Only the required items are included: no build output and compiled files (such as .class files, dist or build folders) and test files that were transferred, no IDE or operating system files, no duplicate or old copies, no large data files, and no passwords or keys"
    - weight: 3
      description: "Organization"
      preemerging: "Files are in one unsorted pile, code is not grouped in a way a reader can follow, and formatting is inconsistent"
      beginning: "Some structure is visible, but the server code, the client code and the shared message code kept in clear packages or folders is unclear or formatting changes from file to file"
      progressing: "The server code, the client code and the shared message code kept in clear packages or folders is clear with minor lapses in ordering, indentation or consistent formatting"
      proficient: "The server code, the client code and the shared message code kept in clear packages or folders is clear and logical, code is in a sensible order (setup, main logic, helpers), and indentation and formatting are consistent in every file"
    - weight: 3
      description: "Naming"
      preemerging: "Names are random or misleading (for example temp1, a, test2) and the submission has no recognizable name"
      beginning: "Many names do not follow the style guide or hide what a file, class or function does (for Java: UpperCamelCase classes, lowerCamelCase methods)"
      progressing: "Names follow the style guide with a few exceptions (for Java: UpperCamelCase classes, lowerCamelCase methods)"
      proficient: "Files, classes, functions and variables follow the style guide and say what they do, and the submission is named the way the assignment asks (course, assignment and your name or pseudonym) (for Java: UpperCamelCase classes, lowerCamelCase methods)"
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
tags:
  - tftp
  
---

## A tftp Server
You should construct a file transfer server that follows the TFTP protocol ([RFC 1350](https://tools.ietf.org/html/rfc1350)). Part one of this assignment involves constructing the server, while part two involves constructing the client.

Your programs should adhere to the published specifications so that they can inter-operate with existing clients and servers.  The protocol follows this state machine \[[^1]\]:

![TFTP State Machine](https://raw.githubusercontent.com/staskobzar/tftp-ragel/master/doc/tftp_fsm.png)

You could test your server with the tftp client available under most Unix (and Unix-like) operating systems (e.g. Solaris, Linux, OpenBSD, etc.). [Here](https://linuxhint.com/install_tftp_server_ubuntu/) is an article describing how to install and configure tftp on Ubuntu.  However, if you do, note that some extensions to tftp are implemented by modern clients, rendering this spec non-backwards compatible. You'll need to implement slightly different message formats to do so (look at the tftp OACK extensions).  You might, instead, copy your server implementation and write a small client for testing instead, which is also acceptable.

Your server should handle multiple clients at the same time.  You can accomplish this by putting your server code into a threaded routine, and starting the thread with the connection socket as soon as a connection is made by the primary server socket in `main()`.  

### The Protocol State Machine

Before you begin writing code, read the TFTP protocol RFC and sketch a state machine that indicates:

1. What action should be taken when each message is received
2. What response should be sent when each message is received
3. What message should be expected next

For example, upon receiving an `RRQ`, you should read the filename from the message and, if it exists, respond with a `DATA` packet containing the first 512 bytes of the file.  If the file does not exist (or you can't read it), you should respond with an `ERROR` packet and quit.

### Implementing the State Machine

This state machine can be implemented using a `do` loop and an `if` statement that checks the opcode of each message.  Depending on the opcode received, you'll know how to read the rest of the message, what to do, how to respond, and what to expect next.  Initially, you should expect to receive an `RRQ` or a `WRQ` message to kick things off - similarly, this is what you would send first (and you'll know what to expect in reply right away thanks to the state machine you've just made!).  

### Bit Packing with Java

You can use the [`DataInputStream`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/io/DataInputStream.html) and [`DataOutputStream`](https://docs.oracle.com/javase/7/docs/api/java/io/DataOutputStream.html) to send individual bytes, `short` integers, integers, etc., as part of your message format.  For example, to read a `String`, you can call `readChar()` in a loop until the character returned is equal to the null terminator `\0`.  You can append each character to a [`StringBuilder`](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html), and call its `toString()` method to obtain the resulting `String`.

#### Network (Big-Endian) Byte Order

When you write a `byte[]` array, you will want to be careful to put the array into network order before sending it with the `DataOutputStream.write(byte[], 0, n)` method.  Similarly, you'll want to re-order the bytes when you receive them from network byte order into your local computer architecture byte ordering.  Java facilitates this byte swapping with the [`java.nio.ByteBuffer`](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/nio/ByteBuffer.html) library, which you can use for this purpose.  For example:

```java
import java.nio.ByteBuffer;

// this operation is known as ntohl in C
int networkOrderToInt(byte[] data) {
    ByteBuffer buf = ByteBuffer.wrap(data);
    return buf.getInt(); // can be getShort, getLong, ...
}

// this operation is known as htonl in C
byte[] intToNetworkOrder(int data) {
    ByteBufer buf = ByteBuffer.allocate(4); // sizeof(int) is 4
    buf.putInt(data);
    return buf.array();
}
```

### Notes
The tftp service is using port 69 which requires superuser (administrator) access rights. Since you want to be able to run your server on machines where you may not have superuser privileges, you should include the option to run the server from another (non-privileged) port.

## What to Turn In

1. Your TFTP server source (Part 1) and your TFTP client source (Part 2), in the same language for both (this page uses Java).
2. Your state machine sketch from "The Protocol State Machine", as an image or pdf.
3. A `README` that says how to start the server and the client, how to choose a port other than 69, and how you tested that they work with other TFTP programs.
4. Name your files and the folder or zip `<assignment>-<lastname>` (for example `tftp-mongan.zip`), since this page does not give its own naming rule, and use the style guide for names inside your code.
5. Submit one zip file in Canvas on the course submission page for this assignment. Do not include `.class` files, `dist` or `build` folders, or the files you used to test transfers. Do not include build output, compiled files, IDE or operating system files, old copies, or large data files. If you submit a repository, add a `.gitignore` so these stay out.

[^1]: Image created by [staskobzar](https://github.com/staskobzar) under the [GPLv3 license](http://www.gnu.org/licenses/gpl-3.0.en.html).
