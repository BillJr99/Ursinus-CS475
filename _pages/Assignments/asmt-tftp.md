---
layout: assignment
permalink: /Assignments/TFTP
title: "CS475: Computer Networks - TFTP Protocol"


info:
  coursenum: CS475
  points: 100
  purpose: "Real protocols are written down as standards, and programs written by different people must follow them exactly to talk to each other. You implement a file transfer protocol from its RFC, so you practice reading a specification, building its messages bit by bit, and testing against software you did not write."
  goals:
    - To implement a protocol according to its RFC
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but not how you will test them."
        three: "A clear plan: the steps, the data you need, and how you will check it works."
      - description: "State machine sketch and RRQ handling"
        one: "No sketch or server code yet."
        two: "A sketch exists, or the server reads an RRQ, but not both, or the sketch lacks responses or next messages."
        three: "The sketch gives the action, response and next message for each type, and the server answers an RRQ with a DATA block or an ERROR."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question or a blocker is described, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
  rubric:
    - weight: 9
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
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 5
      description: "Documented"
      preemerging: "The README is missing, and the code has no comments."
      beginning: "A README exists but does not say how to start the server or the client."
      progressing: "The README says how to start both, but it leaves out the port option or how you tested, or nothing says what AI tools you used."
      proficient: "The README says how to start the server and the client, how to choose a port other than 69, and how you tested them with other TFTP programs. Comments explain each message type and state, and a last line says what AI tools you used and how, or that you used none."
    - weight: 3
      description: "All required files included"
      preemerging: "Most of the required files are missing."
      beginning: "The server or the client is missing."
      progressing: "Both programs are there, but the state machine sketch or the README is missing, or one file will not open."
      proficient: "The zip holds the TFTP server source (Part 1), the TFTP client source (Part 2) in the same language, the state machine sketch as an image or pdf, and the README. Each opens and is the final version."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The zip is buried in test transfer files, build output and old copies."
      beginning: "Several unneeded items are included, such as the files you used to test transfers or compiled files."
      progressing: "One unneeded item is included, such as a stray backup or a hidden system file."
      proficient: "Only the source, the sketch and the README are in the zip: no test transfer files, build output, compiled files, IDE or system files, old copies or large data files."
    - weight: 3
      description: "Well organized"
      preemerging: "The code has no clear structure."
      beginning: "The code works but the message handling, the file work and the thread code are mixed together."
      progressing: "The code is split into classes or methods, with one doing too much."
      proficient: "Message packing and unpacking, the per-client thread, and the state loop are separate pieces that follow the state machine you sketched."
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
      progressing: "Submitted in the right place and form with one small problem: a file is missing or the README link does not open"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it"

tags:
  - tftp

---

## What to Do

You will build a file transfer server that follows the TFTP protocol ([RFC 1350](https://tools.ietf.org/html/rfc1350)), and then a client. Follow the RFC exactly so your programs can work with existing clients and servers. This page uses Java, and you should use the same language for both parts. The RFC defines five message types, with these opcodes:

| Opcode | Message |
|---|---|
| 1 | Read request (`RRQ`) |
| 2 | Write request (`WRQ`) |
| 3 | `DATA` |
| 4 | `ACK` |
| 5 | `ERROR` |

### Part 1: The Server

1. Read the RFC, and sketch a state machine before you write code. For each message type, say what action to take, what response to send, and what message to expect next. For example, on an `RRQ`, read the filename. If the file exists, respond with a `DATA` packet holding the first 512 bytes. If it does not exist or you cannot read it, respond with an `ERROR` packet and quit. This diagram of the protocol \[[^1]\] may help:

   ![TFTP State Machine](https://raw.githubusercontent.com/staskobzar/tftp-ragel/master/doc/tftp_fsm.png)

2. Turn the sketch into code. A `do` loop with an `if` statement on each message's opcode is enough. The opcode tells you how to read the rest of the message, what to do, how to respond and what to expect next. The first message is an `RRQ` or a `WRQ`.
3. Pack and unpack messages. Java's [`DataInputStream`](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/io/DataInputStream.html) and [`DataOutputStream`](https://docs.oracle.com/javase/7/docs/api/java/io/DataOutputStream.html) read and write single bytes, `short` integers, integers and so on. TFTP strings end with a null byte, so to read one, call `readByte()` in a loop until you reach `0`, add each byte to a [`StringBuilder`](https://docs.oracle.com/javase/7/docs/api/java/lang/StringBuilder.html), and call `toString()`.
4. Use network (big-endian) byte order. Put a `byte[]` into network order before you send it with `DataOutputStream.write(byte[], 0, n)`, and reorder the bytes you receive into your computer's order. [`java.nio.ByteBuffer`](https://docs.oracle.com/en/java/javase/13/docs/api/java.base/java/nio/ByteBuffer.html) does the swapping:

   ```java
   import java.nio.ByteBuffer;

   // this operation is known as ntohl in C
   int networkOrderToInt(byte[] data) {
       ByteBuffer buf = ByteBuffer.wrap(data);
       return buf.getInt(); // can be getShort, getLong, ...
   }

   // this operation is known as htonl in C
   byte[] intToNetworkOrder(int data) {
       ByteBuffer buf = ByteBuffer.allocate(4); // sizeof(int) is 4
       buf.putInt(data);
       return buf.array();
   }
   ```

5. Handle a `WRQ`: `ACK` it and write the file you receive.
6. Serve several clients at the same time. Start a thread for each connection, as soon as the main server socket in `main()` accepts it.
7. Let the server run on a port other than 69. Port 69 is the standard TFTP port, but it needs superuser rights, and you will want to run on machines where you do not have them.

### Part 2: The Client

Write a client that sends an `RRQ` and a `WRQ` and completes the transfers. It uses the same message code as the server, and its state machine starts by sending the request instead of receiving it, so you know what to expect next from your sketch.

### Testing

Test your server with the `tftp` client on most Unix-like systems (Linux, OpenBSD, Solaris). [This article](https://linuxhint.com/install_tftp_server_ubuntu/) explains how to install it on Ubuntu. Modern clients add extensions (look up the `OACK` message), which this assignment does not include, so a modern client may not work with your server. If that happens, test with your own client instead, which is also acceptable. Say in your README which you used.

## What to Turn In

Submit one zip on the course submission page for this assignment in Canvas. It holds:

- Your TFTP server source (Part 1) and your TFTP client source (Part 2), in the same language.
- Your state machine sketch, as an image or pdf.
- A `README` that says how to start the server and the client, how to choose a port other than 69, and how you tested that they work with other TFTP programs.

This page does not prescribe file names. Name your files clearly and use the same convention for all of them. Do not include the files you used to test transfers. Leave out build output, compiled files, IDE and operating system files, old copies and large data files. If you use a repository, add a `.gitignore`.

## How It Is Graded

The rubric below has one row for each requirement above, plus rows for turning the work in on time, documenting it, including every file, leaving out anything extra, organizing it, naming it, and using the feedback on your first draft. The Proficient column is a checklist: if your work matches every entry, you have full credit.

## Self-Check

Start your server on a port above 1024, put a small file and a file longer than 512 bytes in its folder, and fetch both with a standard TFTP client or your own client. Then check that:

- The fetched files are byte for byte the same as the originals. On Unix, `cmp` compares them.
- Fetching a file that does not exist gives an `ERROR` and no crash.
- A `WRQ` from the client puts a correct copy of the file on the server.
- Two clients can fetch at the same time.
- Every message you send starts with the right two-byte opcode in network byte order.

[^1]: Image created by [staskobzar](https://github.com/staskobzar) under the [GPLv3 license](http://www.gnu.org/licenses/gpl-3.0.en.html).
