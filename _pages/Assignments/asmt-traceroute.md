---
layout: assignment
permalink: /Assignments/Traceroute
title: "CS475: Computer Networks - Traceroute"


info:
  coursenum: CS475
  points: 100
  purpose: "Traceroute shows the path your packets take, using nothing but a ping message and a clever use of the time-to-live field. You build both from raw bytes, so you see how a protocol specification becomes a message and how routers answer."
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
      - description: "Ping packet, checksum and reply"
        one: "No ping packet yet."
        two: "A packet is built, but the checksum is missing or wrong, or no reply is read."
        three: "A packet is built, its checksum is computed, and a reply is received and its fields printed."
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
    - weight: 11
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
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 5
      description: "Documented"
      preemerging: "The README is missing, and the code has no comments."
      beginning: "A README exists but does not say how to run the program."
      progressing: "The README says how to run the program, but it has no sample run, or nothing says what AI tools you used."
      proficient: "The README says how to run the program (including that it needs administrator rights) and includes a sample traceroute run. Comments explain the packet fields, the checksum and the loop, and a last line says what AI tools you used and how, or that you used none."
    - weight: 3
      description: "All required files included"
      preemerging: "Most of the required files are missing."
      beginning: "The ping program or the traceroute program is missing."
      progressing: "Both programs are there, but the README is missing, or one file will not open or is the wrong version."
      proficient: "The zip holds the ping program from Part 1, the traceroute program from Part 2 (one script or two files), and the README. Each opens and is the final version."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The zip is buried in captured packets, virtual environments and old copies."
      beginning: "Several unneeded items are included, such as .pcap files or a virtual environment."
      progressing: "One unneeded item is included, such as a stray backup or a hidden system file."
      proficient: "Only the source and the README are in the zip: no .pcap files, virtual environments, build output, IDE or system files, old copies or large data files."
    - weight: 3
      description: "Well organized"
      preemerging: "The code has no clear structure."
      beginning: "The code works but is one long block."
      progressing: "The code is split into functions, with one doing too much, such as building the packet and the loop together."
      proficient: "Building the packet, computing the checksum, sending and receiving, and the hop loop are separate functions that read in that order."
    - weight: 3
      description: "Properly named"
      preemerging: "Names are random or misleading (temp1, a, test2)."
      beginning: "Many names hide what a file, function or variable does."
      progressing: "Names say what they do, with a few exceptions."
      proficient: "Files, functions and variables say what they do and follow the style guide. File names follow the ones this page gives, or else one reasonable convention of your own, used for every file."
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

## What to Do

You will write a ping program, then turn it into traceroute. Run it as you go.

### Part 1: The Ping Protocol

1. Read the [ICMP RFC](https://tools.ietf.org/html/rfc792) to find the format of an echo (ping) request and an echo reply. The RFC calls the request type `8` and the reply type `0`.
2. Build a ping message with Python's [`struct` package](https://docs.python.org/3/library/struct.html#format-characters), which packs values into bytes. An ICMP message starts with these fields, and the multi-byte fields use network (big-endian) byte order:

   - 1 byte for the ICMP message type
   - 1 byte for the ICMP code
   - 1 unsigned short (2 bytes) for the checksum
   - 1 unsigned short (2 bytes) for the packet ID
   - 1 signed short (2 bytes) for the sequence number

   ```python
   import struct

   format = '!BBHHh' # byte, byte, short (2 bytes), short, short, in ! network byte big-endian order
   message = struct.pack(format, 0, 0, 0, 0, 0) # replace the 0's with each value specified in the format string
   ```

   `struct.unpack` goes the other way. It takes the format and the bytes, and returns one variable for each field:

   ```python
   import struct

   type, code, checksum, id, seq = struct.unpack(format, message) # see message and format above
   ```

3. Compute the checksum. First build the message with the checksum set to `0`. Add up the message as 16-bit numbers, fold any carry above 16 bits back into the low bits, and flip every bit. Pack the message again with that value in the checksum field.
4. Send the message in a raw socket IP packet to a server of your choice, and wait for the reply. Raw sockets need administrator rights.
5. Unpack the reply into the same fields and print them.

### Part 2: Traceroute

Traceroute sends a ping with a time-to-live (TTL) of 1. The first router drops it and tells you so. Then it sends a ping with a TTL of 2, and so on, so each reply comes from one hop further along the path.

1. Move your ping code into a function, and call it in a loop. On each pass, add `1` to the sequence number and to the TTL. Start each pass with `checksum` at `0` and the type at `8`, and set the TTL on the socket each time.
2. When a reply arrives, compute and verify its checksum, check that its sequence number matches the one you just sent, and print what it holds.
3. Print how long it took between sending and receiving, and the source IP address of the reply.
4. If the ICMP type is `11` (`TTL Expired`), keep looping. If the type is `0` (`Echo Reply`), print the same line and stop.
5. Handle silence. You can set a socket timeout, so a router that never answers does not leave you stuck:

   ```python
   sock.settimeout(5)
   ```

   ```python
   try:
       packet, src = sock.recvfrom(1024)
       # your code here to process the packet...
   except socket.timeout:
       print("Timeout waiting for ICMP response")
   ```

   When a hop times out, print asterisks for that hop and go on. Also stop the loop when the `ttl` reaches a limit, such as `16`, so a path that never ends does not run forever.

## What to Turn In

Submit one zip on the course submission page for this assignment in Canvas. It holds:

- Your Python source: the ping program from Part 1 and the traceroute program from Part 2, as one clearly organized script or two files.
- A `README` that says how to run the program (it needs administrator rights to open a raw socket) and includes a sample traceroute run.

This page does not prescribe file names. Name your files clearly and use the same convention for all of them. Leave out captured packet files such as `.pcap`, virtual environments, build output, compiled files, IDE and operating system files, old copies and large data files. If you use a repository, add a `.gitignore`.

## How It Is Graded

The rubric below has one row for each requirement above, plus rows for turning the work in on time, documenting it, including every file, leaving out anything extra, organizing it, naming it, and using the feedback on your first draft. The Proficient column is a checklist: if your work matches every entry, you have full credit.

## Self-Check

You can check the checksum before you send anything. A request with type `8`, code `0`, packet ID `1`, sequence number `1` and no data packs to the eight bytes `0800 0000 0001 0001` (in hex). Its checksum should be `0xF7FD`. If you put that value in the checksum field and add up the message again, the 16-bit sum should be `0xFFFF`.

Then check that:

- Your ping prints the type, code, checksum, ID and sequence number of the reply.
- Each traceroute line shows the elapsed time and the source address, and a silent hop shows asterisks.
- The loop continues on code `11` and stops on code `0`, and it also stops at your TTL limit.
