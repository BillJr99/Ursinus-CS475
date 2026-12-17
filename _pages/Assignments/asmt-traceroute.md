---
layout: assignment
permalink: /Assignments/Traceroute
title: "CS475: Computer Networks - Traceroute"


info:
  coursenum: CS475
  points: 100
  goals:
    - To implement a socket-based client
    - To construct a message given a protocol specification format
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but not how you will test them."
        three: "A clear plan: the steps, the data you need, and how you will check it works."
      - description: "Ping packet built and checksum computed"
        one: "No packet code yet."
        two: "A packet is packed with struct, but the checksum is missing or wrong."
        three: "A ping packet is packed with a correct checksum."
      - description: "Reply received and fields printed"
        one: "No reply is received yet."
        two: "A packet is sent, but the reply is not unpacked or printed."
        three: "A reply is received, unpacked and its fields printed."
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
      description: "Build a ping (ICMP echo) packet with struct: type 8, code, checksum, id, sequence number"
      preemerging: "No packet is built, or it does not run"
      beginning: "A packet is built with struct, but a field is missing, the wrong size, or in the wrong byte order"
      progressing: "The packet format !BBHHh is right, but a field value (type, id or sequence number) is wrong or not set each time"
      proficient: "The packet is packed with the format !BBHHh in network byte order, type 8, the checksum field set to 0 before computing, an id and a sequence number"
    - weight: 10
      description: "Compute the ICMP checksum and insert it into the message"
      preemerging: "No checksum is computed"
      beginning: "A checksum is computed, but replies show the router rejected the packet because it is wrong"
      progressing: "The checksum is correct on a simple packet but fails in some case (for example an odd-length payload or a carry)"
      proficient: "The checksum is computed over the packet with the checksum field at 0, then packed into the message, and replies confirm it is accepted"
    - weight: 10
      description: "Send on a raw socket, await the reply and print the extracted fields"
      preemerging: "No packet is sent, or the program fails before any reply"
      beginning: "A packet is sent, but the reply is not read or not unpacked"
      progressing: "The reply is unpacked and printed, but with fields missing, or only for one server"
      proficient: "A raw socket sends the packet to a server of your choice, the reply is unpacked into the same structure, and its parameters (type, code, checksum, id, sequence number) are printed"
    - weight: 12
      description: "Encapsulate ping in a function and call it in a loop, incrementing sequence number and TTL on each packet"
      preemerging: "Ping is not in a function, and there is no loop"
      beginning: "A loop exists, but the TTL or the sequence number is not incremented, or variables such as checksum are not reset each time"
      progressing: "The function is called in a loop and both values increment, but one variable is not re-initialized (for example checksum starts as non-zero)"
      proficient: "Ping is a function; the loop increments the sequence number and TTL by 1 on each packet, and resets checksum to 0 and icmptype to 8 every time through"
    - weight: 8
      description: "Verify the reply: checksum and sequence number match"
      preemerging: "Replies are accepted with no checks"
      beginning: "One of the checksum or the sequence number is checked"
      progressing: "Both are checked, but a bad reply is only noted, not handled"
      proficient: "The reply checksum is computed and verified and its sequence number matches the one you sent, and a bad reply is reported and handled"
    - weight: 10
      description: "Loop control and hop output: continue on TTL Expired (code 11), stop on Echo Reply (code 0); print elapsed time and source IP"
      preemerging: "The loop never ends, or it stops after the first packet"
      beginning: "The loop ends on the wrong code, or hops are printed without time or source address"
      progressing: "The loop continues on code 11 and stops on code 0, but the elapsed time or source IP is missing for some hops"
      proficient: "The loop continues while code 11 is received, and for every hop, including the final Echo Reply (code 0), prints the elapsed time between send and receive and the source IP that replied"
    - weight: 6
      description: "Socket timeout and TTL limit"
      preemerging: "The program hangs when a node does not answer"
      beginning: "A timeout is set, but the exception is not handled"
      progressing: "Timeouts are caught and reported, but the loop has no stop when TTL reaches the limit"
      proficient: "sock.settimeout is set, the socket.timeout exception is caught with a message, and the loop also stops when TTL reaches a limit such as 16"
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
      beginning: "A README or comments exist but leave out how to build and run it, or restate the code line by line (the README also gives your answers to the bolded questions on the page and a sample traceroute run)"
      progressing: "A README with build and run steps and comments or docstrings on most functions, with one gap (the README also gives your answers to the bolded questions on the page and a sample traceroute run)"
      proficient: "A README that says how to build and run the program and what to expect (the README also gives your answers to the bolded questions on the page and a sample traceroute run), plus comments or docstrings that explain the non-obvious parts of every function and class"
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing (your Python source and a README with answers to the bolded questions)"
      beginning: "Two or more required items are missing or will not open (the Python source, the README, the bolded-question answers)"
      progressing: "Every required item is present, but one will not open, is empty, or is the wrong version"
      proficient: "Every required item is present, opens, and is the final version: your Python source and a README with answers to the bolded questions"
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in unrelated material: __pycache__, virtual environments and captured packet files (such as .pcap), IDE and operating system files, copies of old versions, or secrets such as passwords or keys"
      beginning: "Several unneeded items are included (for example __pycache__, virtual environments and captured packet files (such as .pcap), IDE or operating system files, or duplicate and old copies)"
      progressing: "One unneeded item is included (for example a stray backup, an IDE folder, or a hidden system file)"
      proficient: "Only the required items are included: no __pycache__, virtual environments and captured packet files (such as .pcap), no IDE or operating system files, no duplicate or old copies, no large data files, and no passwords or keys"
    - weight: 3
      description: "Organization"
      preemerging: "Files are in one unsorted pile, code is not grouped in a way a reader can follow, and formatting is inconsistent"
      beginning: "Some structure is visible, but folders for the ping code and the traceroute code, or one clearly organized script is unclear or formatting changes from file to file"
      progressing: "Folders for the ping code and the traceroute code, or one clearly organized script is clear with minor lapses in ordering, indentation or consistent formatting"
      proficient: "Folders for the ping code and the traceroute code, or one clearly organized script is clear and logical, code is in a sensible order (setup, main logic, helpers), and indentation and formatting are consistent in every file"
    - weight: 3
      description: "Naming"
      preemerging: "Names are random or misleading (for example temp1, a, test2) and the submission has no recognizable name"
      beginning: "Many names do not follow the style guide or hide what a file, class or function does (for Python: snake_case functions and variables)"
      progressing: "Names follow the style guide with a few exceptions (for Python: snake_case functions and variables)"
      proficient: "Files, classes, functions and variables follow the style guide and say what they do, and the submission is named the way the assignment asks (course, assignment and your name or pseudonym) (for Python: snake_case functions and variables)"
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  readings:
    - rtitle: "The ICMP Protocol RFC 792"
      rlink: "https://tools.ietf.org/html/rfc792"
    - rtitle: "The ICMP Protocol"
      rlink: "https://en.wikipedia.org/wiki/Internet_Control_Message_Protocol"
    - rtitle: "Ping"
      rlink: "https://en.wikipedia.org/wiki/Ping_(networking_utility)"
      
tags:
  - traceroute

---

In this assignment, you will write an ICMP Ping program, and modify it to support the functionality of traceroute.

## Part 1: The Ping Protocol

Investigate the [ICMP RFC](https://tools.ietf.org/html/rfc792) to discover the message format for a ping echo and echo reply message.  ICMP messages use a checksum, so you will first construct the ping packet, compute its checksum, and then insert the checksum into the message data structure.  Construct a sample ping message, and send a raw socket IP packet to the server of your choice.  Await a reply, extract the message parameters from the packet into the same structure, and print them to the screen.

## Part 2: Traceroute

Encapsulate your ping functionality from part 1 into a function, and call that function in a loop.  Increment your sequence number and time-to-live (TTL) value on each packet sent.  When you receive a response, compute and verify its checksum, extract and verify its sequence number (which should match your most recently sent checksum), and print its contents to the screen.  Continue this loop while the ICMP code received is the `TTL Expired` message (ICMP code 11).  Print the time elapsed between the time you sent this packet and the time you received this response, and the source IP address that sent you the reply.  When you receive an `ICMP Echo Reply` message (ICMP code 0), do the same, but stop the loop.  If you do not receive a reply for a particular TTL hop after some timeout that you may choose, print asterisks to the screen to indicate that no reply was received, and continue.

### Socket Timeout

You can set a socket timeout in case a node doesn't send you back an ICMP packet.  When you set up your socket variable, if you call:

```python
sock.settimeout(5)
```

This will set a timeout of 5 seconds.  When you call:

```python
try:
    packet, src = sock.recfrom(1024)
    # your code here to process the packet...
except socket.timeout:
    print("Timeout waiting for ICMP response")
```

You can catch an exception if the socket times out on receive, so that you don't end up stuck in an infinite loop.  You can modify your `while` loop so that you also quit the loop if the `ttl` reaches a certain value, like `16`, indicating that you are in such an infinite loop.

### Message Packing and Unpacking Using Python

In Python, you can use the [`struct` package](https://docs.python.org/3/library/struct.html#format-characters) to bit-pack your messages for transmission according to a given protocol format.  For example, an ICMP packet consists of the following fields, where the multi-byte fields are in network (big-endian) byte order:

- 1 byte for the ICMP message type
- 1 byte for the ICMP code
- 1 unsigned short (2 bytes) for the checksum
- 1 unsigned short (2 bytes) for the packet ID
- 1 signed short (2 bytes) for the sequence number

We can represent this in Python easily using the `struct` package as follows:

```python
import struct

format = '!BBHHh' # byte, byte, short (2 bytes), short, short, in ! network byte big-endian order
message = struct.pack(format, 0, 0, 0, 0, 0) # replace the 0's with each value specified in the format string
```

Similarly, `struct.unpack` takes a format string and a byte array, and returns a collection of variables, one for each field:

```python
import struct

type, code, checksum, id, seq = struct.unpack(format, message) # see message and format above
```

### Other Hints

Don't forget to re-initialize your variables each time through the loop (for example, your `checksum` should start out as `0`, and your initial `icmptype` is `8`)!  You should set the TTL each time through the loop (incrementing by `1` each time).

## What to Turn In

1. Your Python source: the ping program from Part 1 and the traceroute program from Part 2 (one clearly organized script, or two files).
2. A `README` that says how to run the program (it needs administrator rights to open a raw socket), gives your answers to the bolded questions on this page, and includes a sample traceroute run.
3. Name your files and the folder or zip `<assignment>-<lastname>` (for example `traceroute-mongan.zip`), since this page does not give its own naming rule, and use the style guide for names inside your code.
4. Submit one zip file in Canvas on the course submission page for this assignment. Do not include `__pycache__`, virtual environments, or captured packet files such as `.pcap`. Do not include build output, compiled files, IDE or operating system files, old copies, or large data files. If you submit a repository, add a `.gitignore` so these stay out.
