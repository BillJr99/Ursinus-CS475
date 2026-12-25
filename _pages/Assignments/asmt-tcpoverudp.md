---
layout: assignment
permalink: /Assignments/TCPOverUDP
title: "CS475: Computer Networks - TCP over UDP"


info:
  coursenum: CS475
  points: 100
  purpose: "TCP turns an unreliable network into a reliable byte stream. Building a small version of it on top of UDP shows you how each piece (the handshake, sequence numbers, acknowledgments, timers and congestion control) earns its place, and why the pieces work together."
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
      description: "On time"
      preemerging: "Not submitted before the deliverable locks (10 days after the due date)."
      beginning: "Submitted two or more days late, before it locks (10% off for each day late)."
      progressing: "Submitted up to one day late (10% off)."
      proficient: "Submitted on Canvas by the due date and time."
    - weight: 5
      description: "Documented"
      preemerging: "The README is missing, and the code has no comments."
      beginning: "A README exists but does not say how to build and run, or it names no team members."
      progressing: "The README says how to build and run and names the team, but it leaves out the packet format or the RTO method, or nothing says what AI tools you used."
      proficient: "The README names every team member (up to 3), says how to build and run the code in a way another team can follow, describes your packet format and your RTO method, and ends with a line on what AI tools you used and how, or that you used none. Comments explain each TCP feature in the code."
    - weight: 3
      description: "All required files included"
      preemerging: "Most of the required files are missing."
      beginning: "The library is there, but the echo programs or the black-box results are missing."
      progressing: "Every file is there, but one will not open, is empty, or is the wrong version."
      proficient: "The zip holds all source files for the library (including `Socket` and `ServerSocket`), your echo client and server, any tests, the README, and the black-box test results as a short text or pdf file. Each opens and is the final version."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The zip is buried in object files, executables and old copies."
      beginning: "Several unneeded items are included, such as `.o` files or executables."
      progressing: "One unneeded item is included, such as a stray backup or a hidden system file."
      proficient: "Only the source, tests and documents are in the zip: no `.o` files, executables, build output, IDE or system files, old copies or large data files."
    - weight: 3
      description: "Well organized"
      preemerging: "The code has no clear structure."
      beginning: "The code works but the packet code, the timers and the API are mixed together."
      progressing: "The code is split into files or classes, with one doing too much."
      proficient: "The packet format and checksum, the sender and receiver logic, the timer code and the `Socket` and `ServerSocket` API are separate pieces that the README points to."
    - weight: 3
      description: "Properly named"
      preemerging: "Names are random or misleading (temp1, a, test2)."
      beginning: "Many names hide what a file, class, method or variable does."
      progressing: "Names say what they do, with a few exceptions."
      proficient: "Files, classes, methods and variables say what they do and follow the style guide. File names follow the ones this page gives, or else one reasonable convention of your own, used for every file."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing reached the submission place, or it is the wrong item entirely (no source attached)"
      beginning: "Submitted, but two or more things are wrong: it is not in the place the directions name, it is the wrong file type, there is more than one conflicting submission, or links do not open"
      progressing: "Submitted in the right place and form with one small problem: a team member or file is missing, or the team members are not all listed"
      proficient: "Submitted once, in the right place and by the right method (the course submission page in Canvas, one per team), in the file types the assignment names, every link opens, and the submission is complete when the grader opens it; all team members (up to 3) are named in the submission"

tags:
  - tcp
  - udp

---

## What to Do

You will implement a subset of TCP on top of UDP, in your choice of language. Work in a team of up to 3. Each team also swaps programs, black box, with another team, and writes a simple client that makes a TCP-over-UDP connection with the other team's server and gets a reply. An echo program is enough, if it shows that your protocol works.

TCP is large, so build it in layers and test each layer before the next. Details are in the TCP RFC (RFC 793).

1. **Handshake.** Make the three-way handshake for connection setup work. The special cases need not be supported.
2. **Sequence numbers.** Measure them in bytes, like TCP, and start from a random initial value. Your protocol works on bytes, not messages.
3. **Checksum.** Use a checksum similar to TCP's, over the header, the options and the data. Add padding to the header so it aligns to 32 bits.
4. **Acknowledgments.** Acknowledge the last in-order byte received, cumulatively, for every packet that arrives. Delayed acknowledgments are not required.
5. **Timing.** Send a timestamp in the options field. Use it to update your RTT estimate and your RTO for every packet that is acknowledged.
6. **Timeouts.** When a packet's ACK times out, set the window size to 2 packets and retransmit the data.
7. **Congestion control.** Use slow start, fast retransmit, and additive increase and multiplicative decrease.
8. **The API.** Give applications the API below. You may add private fields and methods. It is shown in C++, so translate it to your language.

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

{:start="9"}
9. **Black-box test.** Swap programs with another team, and write the client that talks to their server. Record which team, what you ran, and what worked.

## What to Turn In

Submit once per team, as one zip on the course submission page for this assignment in Canvas. Name all team members (up to 3) in the README and in the Canvas submission comment. The zip holds:

- All source files for your TCP over UDP library, including the `Socket` and `ServerSocket` classes, your echo client and server, and any tests.
- A `README` that says how to build and run your code, describes your packet format and your RTO method, and tells another team how to run your program.
- The results of the black-box test with the other team (which team, what you ran, what worked), as a short text or pdf file.

This page does not prescribe file names. Name your files clearly and use the same convention for all of them. Leave out `.o` files, executables, build output, IDE and operating system files, old copies and large data files. If you use a repository, add a `.gitignore`.

## How It Is Graded

The rubric below has one row for each of the nine steps above, plus rows for turning the work in on time, documenting it, including every file, leaving out anything extra, organizing it, and naming it. The Proficient column is a checklist: if your work matches every entry, you have full credit.

## Self-Check

Test each layer with your echo programs before you swap with another team:

- Print the handshake. You should see the setup packets in order, with different random starting sequence numbers on each side.
- Flip one bit in a packet in a test. The receiver should reject it because of the checksum.
- Send a message longer than one packet. The sequence numbers should grow by the number of bytes in each packet, and every packet should be acknowledged with the last in-order byte.
- Drop a packet on purpose. The sender should time out, set the window to 2 packets and retransmit.
- Print the RTT and RTO as acknowledgments arrive. They should change with each one.
