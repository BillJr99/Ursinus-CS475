---
layout: assignment
permalink: /Assignments/TCPOverUDP
title: "CS475: Computer Networks - TCP over UDP"


info:
  coursenum: CS475
  points: 100
  goals:
    - To enumerate and implement the major components of the TCP protocol
  rubric:
    - weight: 10
      description: "Three-way handshake for connection setup"
      preemerging: "No handshake exists"
      beginning: "A SYN is sent, but the exchange is not completed"
      progressing: "The handshake completes in the normal case, but fails or hangs if a packet is lost"
      proficient: "SYN, SYN-ACK and ACK complete connection setup, with sequence numbers carried in them"
    - weight: 8
      description: "Byte-based sequence numbers with a random initial value"
      preemerging: "Sequence numbers are not used"
      beginning: "Sequence numbers count packets, not bytes"
      progressing: "Byte numbers are used, but the initial value is fixed"
      proficient: "Sequence numbers count bytes like TCP and start at a random initial value on each connection"
    - weight: 8
      description: "Checksum over header, options and data"
      preemerging: "No checksum"
      beginning: "A checksum is sent, but it is never checked"
      progressing: "It is checked, but it does not cover the options or padding"
      proficient: "A TCP-like checksum covers the header, the options, the padding and the data, and a packet that fails is dropped"
    - weight: 10
      description: "Cumulative ACK of the last in-order byte for every packet received"
      preemerging: "No acknowledgments are sent"
      beginning: "ACKs are sent, but they are per packet and not cumulative"
      progressing: "ACKs are cumulative, but out-of-order packets are handled wrongly"
      proficient: "The receiver acknowledges every packet with the last in-order byte received, and delivers data in order"
    - weight: 10
      description: "Timestamp option, RTT and RTO updated for every ACK, 32-bit padding"
      preemerging: "No timeout is calculated"
      beginning: "A fixed timeout is used"
      progressing: "RTT is measured, but RTO is not updated for every ACK or padding is missing"
      proficient: "A timestamp in the options field gives RTT for every ACK, RTO is updated each time, and the header is padded to 32 bits"
    - weight: 8
      description: "On ACK timeout: window set to 2 packets and the data retransmitted"
      preemerging: "Lost packets are never resent"
      beginning: "Packets are resent, but the window is not changed"
      progressing: "The window is reduced, but to the wrong size, or retransmission is incomplete"
      proficient: "When an ACK times out the window is set to 2 packets and the missing data is retransmitted until acknowledged"
    - weight: 10
      description: "Congestion control: slow start, fast retransmit and additive increase / multiplicative decrease"
      preemerging: "None of the procedures are present"
      beginning: "One is present"
      progressing: "Two are present, or all three with a defect"
      proficient: "Slow start, fast retransmit and additive increase / multiplicative decrease all work and are shown (for example in a log or plot)"
    - weight: 8
      description: "Socket and ServerSocket API: constructor, read, write (split at MSS), close, accept"
      preemerging: "The API is not provided"
      beginning: "Some methods exist but do not match the given signatures"
      progressing: "All methods exist, but write does not split at the MSS or accept does not wait"
      proficient: "Socket and ServerSocket have the given methods, write splits data at the MSS, and accept waits for and returns a connected socket"
    - weight: 4
      description: "Black-box test with another team's program (echo client or similar)"
      preemerging: "No cross-team test"
      beginning: "A test was tried but did not work"
      progressing: "It works in one direction"
      proficient: "Your client works with the other team's server and the reverse, shown in output"
    - weight: 4
      description: "Submitted on time"
      preemerging: "Submitted more than 5 days after the due date, in final exams week (nothing is accepted then), or not before the deliverable closed 10 days after the due date"
      beginning: "Submitted 2 to 5 days after the due date, so 20% to 50% was taken off under the late policy (10% per day)"
      progressing: "Submitted within 1 day after the due date, so 10% was taken off under the late policy"
      proficient: "Submitted on or before the due date and time, with no late penalty"
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no source attached)"
      beginning: "Submitted, but two or more things are wrong: it is not in the place the directions name, it is the wrong file type, there is more than one conflicting submission, or links do not open"
      progressing: "Submitted in the right place and form with one small problem: a team member or file is missing, or the team members are not all listed"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas, one per team), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it; all team members (up to 3) are named in the submission"
    - weight: 5
      description: "Documentation"
      preemerging: "No README or comments, so a grader cannot tell how to build or run the program"
      beginning: "A README or comments exist but leave out how to build and run it, or restate the code line by line (the README also describes the packet format, your RTO method and how another team can run it)"
      progressing: "A README with build and run steps and comments or docstrings on most functions, with one gap (the README also describes the packet format, your RTO method and how another team can run it)"
      proficient: "A README that says how to build and run the program and what to expect (the README also describes the packet format, your RTO method and how another team can run it), plus comments or docstrings that explain the non-obvious parts of every function and class"
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing (all source files, the README and the cross-team test results)"
      beginning: "Two or more required items are missing or will not open (source, README, test results)"
      progressing: "Every required item is present, but one will not open, is empty, or is the wrong version"
      proficient: "Every required item is present, opens, and is the final version: all source files, the README and the cross-team test results"
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in unrelated material: build output and compiled files (such as .o files or executables), IDE and operating system files, copies of old versions, or secrets such as passwords or keys"
      beginning: "Several unneeded items are included (for example build output and compiled files (such as .o files or executables), IDE or operating system files, or duplicate and old copies)"
      progressing: "One unneeded item is included (for example a stray backup, an IDE folder, or a hidden system file)"
      proficient: "Only the required items are included: no build output and compiled files (such as .o files or executables), no IDE or operating system files, no duplicate or old copies, no large data files, and no passwords or keys"
    - weight: 3
      description: "Organization"
      preemerging: "Files are in one unsorted pile, code is not grouped in a way a reader can follow, and formatting is inconsistent"
      beginning: "Some structure is visible, but the layout (the library code, the echo client and the tests) is unclear or formatting changes from file to file"
      progressing: "The layout is clear (the library code, the echo client and the tests), with minor lapses in ordering, indentation or consistent formatting"
      proficient: "The layout is clear and logical (the library code, the echo client and the tests), code is in a sensible order (setup, main logic, helpers), and indentation and formatting are consistent in every file"
    - weight: 3
      description: "Naming"
      preemerging: "Names are random or misleading (for example temp1, a, test2) and the submission has no recognizable name"
      beginning: "Many names do not follow the style guide or hide what a file, class or function does (Socket, ServerSocket, read, write, close, accept as the page gives them)"
      progressing: "Names follow the style guide with a few exceptions (Socket, ServerSocket, read, write, close, accept as the page gives them)"
      proficient: "Files, classes, functions and variables follow the style guide and say what they do, and the files use the names the assignment specifies, or else a reasonable, consistent convention of your choosing (Socket, ServerSocket, read, write, close, accept as the page gives them)"
      
tags:
  - tcp
  - udp
  
---

In this assignment, you will implement (a subset of) TCP on top of UDP, in your choice of language.

This project is to be done in groups of up to 3. However, each team must swap programs black-box with another team, and write a simple client that makes a TCP connection over UDP and replies. To save time, this can be as simple as an echo program, but something sufficient to demonstrate that your protocol is working.

As you know, TCP includes many features to support reliable transmission, flow control and congestion control. In congestion control, you can use TCP well known procedures like slow start, fast retransmission and additive increase/multiplicative decrease. The 3–way handshake for TCP connection setup is required but special cases need not be supported. To protect packets against bit level errors, use a checksum mechanism similar to TCP. You need to take a look at TCP RFC (RFC 793) for details.

The TCP like mechanism chosen for reliable transmission in this project is cumulative acknowledgment of the last in-order delivered byte for every packet received. Pay attention that the delayed acknowledgement method is not required so you will acknowledge every packet arrived at the receiver. The sequence numbers are measured in bytes like TCP with an initial random sequence number (Note that your protocol will totally work on bytes rather than messages).

When a packet ACK times out, window size is set to 2 packets. For RTO calculation you will use the options field of TCP to send a timestamp. Note that you should also add padding to the header to align it to 32 bits and also cover the options in checksum. You should update your RTT calculation and RTO for every packet acked.

You will implement an API for applications to be able to use it for sending and receiving data. The API your protocol supports should be as follows but another private fields and private methods can be added to it:

```cpp
class Socket {
    private:
        // some needed fields and methods

    public:
        // this method creates a connection to server and creates 
        // a thread to buffer and acknowledge arrived packets
        // read size bytes from SOCKET BUFFER and save it to
        Socket (char* serverHost, int serverPort); 

        // readBuffer and returns the number of bytes in the 
        // readBuffer
        int read (char* readBuffer, int size);

        // if write buffer was greater than MSS then divide 
        // writeBuffer to packet with MSS size and then send 
        // there
        bool write (char* writeBuffer, int size);

        // closes the socket and makes the resources free.
        bool close ();
}

class ServerSocket {
    private:
        // the list of connected sockets to this server
        vector<Socket> connectedSockets;

        // some needed fields and methods

    public:
        // this method creates a thread to accept connection from 
        // client socket
        ServerSocket (int port);

        // this method remove a socket object from first of 
        // connected sockets or wait to a connection established.
        Socket accept ();

        // closes the socket and makes the resources free.
        void close ();
}
```

## What to Turn In

1. All source files for your TCP over UDP library, including the `Socket` and `ServerSocket` classes, your echo client and server, and any tests.
2. A `README` that says how to build and run your code, describes your packet format and your RTO method, and tells another team how to run your program.
3. The results of the black-box test with the other team (which team, what you ran, what worked), as a short text or pdf file.
4. Submit once per team. Name all team members (up to 3) in the README and in the Canvas submission comment.
5. Name your files clearly, and use the same naming convention throughout. This page does not prescribe names.
6. Submit one zip file on the course submission page for this assignment in Canvas. Do not include `.o` files or executables. Leave out build output, compiled files, IDE and operating system files, old copies, and large data files. If you use a repository, add a `.gitignore` so these stay out.
