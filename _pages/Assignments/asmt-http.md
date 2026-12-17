---
layout: assignment
permalink: /Assignments/HTTPClient
title: "CS475: Computer Networks - HTTP Client"


info:
  coursenum: CS475
  points: 100
  goals:
    - To implement a socket-based client
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but not how you will test them."
        three: "A clear plan: the steps, the data you need, and how you will check it works."
      - description: "Request sent and response received"
        one: "No socket code yet."
        two: "A socket connects, but the request is not sent in HTTP/1.1 form or no response is read."
        three: "A well-formed GET request is sent and a response is received."
      - description: "Status line and headers parsed"
        one: "No parsing yet."
        two: "The status line or the headers are printed, but not split."
        three: "The status code is read and headers are printed as keys and values."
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
    - weight: 8
      description: "Accept the web server (and optional port) as command-line arguments"
      preemerging: "The server is hard-coded and cannot be changed"
      beginning: "An argument is read, but it fails when it is missing or has the wrong form"
      progressing: "The host is read, but the port cannot be changed, or a missing argument causes a crash"
      proficient: "The host is read from a command-line argument, an optional port argument is supported (default 80), and a missing argument prints a usage message"
    - weight: 12
      description: "Send a well-formed HTTP/1.1 request: GET line, Host header, blank line, each ending in \\r\\n"
      preemerging: "No request is sent over a socket"
      beginning: "A request is sent, but the server rejects it (for example the line endings or Host header are missing)"
      progressing: "The request works on one server, but a part is hard-coded (for example the host or the path index.html)"
      proficient: "A TCP socket sends GET <url> HTTP/1.1\\r\\n, Host: <host>\\r\\n and the blank line \\r\\n built from the arguments, and the server accepts it"
    - weight: 12
      description: "Read the entire response without hanging"
      preemerging: "The program hangs or crashes before it prints a response"
      beginning: "It prints part of the response, but hangs waiting for more bytes or stops early"
      progressing: "It reads the whole response on most servers, but sometimes hangs, or reads only 1024-byte chunks that can block"
      proficient: "It reads line by line until the end of the response so it does not block, handles the end of the headers, and prints the whole response"
    - weight: 8
      description: "Parse the status line and report the response code"
      preemerging: "The status line is not parsed"
      beginning: "The status line is printed, but not split"
      progressing: "The code is split out, but it is wrong for some responses (for example the reason phrase has spaces)"
      proficient: "The first line is split by space and the response code (such as 200) and reason are printed separately"
    - weight: 12
      description: "Print each header as a key and a value (split on ':')"
      preemerging: "Headers are not shown"
      beginning: "Headers are printed as raw text, not split"
      progressing: "Headers are split into key and value, but a value with a colon (such as a time or URL) is cut off"
      proficient: "Each header line is split on the first ':' and the key and value are printed separately, until the first blank line"
    - weight: 8
      description: "Print the body after the first blank line"
      preemerging: "The body is not printed"
      beginning: "The body is printed mixed in with the headers"
      progressing: "The body is printed, but part is cut off or garbled"
      proficient: "The entire body is printed after the headers, separated by the blank line, with decoding that does not crash"
    - weight: 6
      description: "Tested against a known web server, with the result shown"
      preemerging: "No testing is shown"
      beginning: "A test ran, but no output is shown"
      progressing: "One server was tested with output shown"
      proficient: "More than one known server was tested, and output (or a screenshot) shows the response code, headers and body"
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
      beginning: "A README or comments exist but leave out how to build and run it, or restate the code line by line (the README also gives your answers to the bolded questions and how to run the client with its arguments)"
      progressing: "A README with build and run steps and comments or docstrings on most functions, with one gap (the README also gives your answers to the bolded questions and how to run the client with its arguments)"
      proficient: "A README that says how to build and run the program and what to expect (the README also gives your answers to the bolded questions and how to run the client with its arguments), plus comments or docstrings that explain the non-obvious parts of every function and class"
    - weight: 3
      description: "All required files included"
      preemerging: "Most required items are missing (your Python source and a README with answers to the bolded questions)"
      beginning: "Two or more required items are missing or will not open (the Python source, the README, the bolded-question answers)"
      progressing: "Every required item is present, but one will not open, is empty, or is the wrong version"
      proficient: "Every required item is present, opens, and is the final version: your Python source and a README with answers to the bolded questions"
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission is buried in unrelated material: __pycache__, virtual environments and saved web pages or captures, IDE and operating system files, copies of old versions, or secrets such as passwords or keys"
      beginning: "Several unneeded items are included (for example __pycache__, virtual environments and saved web pages or captures, IDE or operating system files, or duplicate and old copies)"
      progressing: "One unneeded item is included (for example a stray backup, an IDE folder, or a hidden system file)"
      proficient: "Only the required items are included: no __pycache__, virtual environments and saved web pages or captures, no IDE or operating system files, no duplicate or old copies, no large data files, and no passwords or keys"
    - weight: 3
      description: "Organization"
      preemerging: "Files are in one unsorted pile, code is not grouped in a way a reader can follow, and formatting is inconsistent"
      beginning: "Some structure is visible, but a client script with its helper functions (connect, read_response) in one clear order is unclear or formatting changes from file to file"
      progressing: "A client script with its helper functions (connect, read_response) in one clear order is clear with minor lapses in ordering, indentation or consistent formatting"
      proficient: "A client script with its helper functions (connect, read_response) in one clear order is clear and logical, code is in a sensible order (setup, main logic, helpers), and indentation and formatting are consistent in every file"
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
tags:
  - http

---

In this assignment, you will write an HTTP client.

## HTTP Client
Using network sockets, write a program that accepts a command-line argument representing the web server to connect to. You can send an HTTP request to a given server over port 80 (you may use another command line argument for the port, if custom ports are desired).  You should send the following over your socket:

```
GET /index.html HTTP/1.1\r\n
Host: www.google.com\r\n
\r\n
```

The following python program will get you started:

```python
import socket

def connect(host, port, url):
    conn = socket.socket(socket.AF_INET, socket.SOCK_STREAM) # SOCK_STREAM is a TCP connection over AF_INET, which is IP: TCP/IP
    conn.connect((host, port))
    connstr = "GET " + url + " HTTP/1.1\r\n"
    conn.send(connstr.encode())
    hoststr = "Host: " + host + "\r\n"
    conn.send(hoststr.encode())
    conn.send("\r\n".encode()) # blank line
    
    return conn # so we can read the response later
```

Then, read the entire result and display it on the screen.  To do this, you can read the result from the `conn` object as follows:

```python
def read_response(conn):
    data = ""
    while True:
        chunk = conn.recv(1024)
        if not chunk: 
            break
        data += chunk.decode('utf-8', 'ignore')
        if data.endswith("\r\n\r\n"): # stop receiving when the message ends with 2 blank linkes per the HTTP protocol standard
            break
        
    return data
```

Test your client by connecting to a known webserver and verify that you receive a response.  Notice that you may encounter an infinite loop inside the `read_response` loop above!  That's because your socket is waiting to receive 1024 bytes of data.  If the response (or the remaining chunk to be read) is smaller than 1024 bytes, the socket will wait, just like a `stdin` reader would wait for you to type input at the keyboard.  Let's fix this!

Read a smaller number of bytes in your loop, until a newline character is received.  You know that the first line of the HTTP response is the status line, which you can `split` by space to determine the response code.  An HTTP response takes the form: 

```
HTTP/1.1 200 OK\r\n
```

Following this line, the HTTP headers take the form:

```
Key: Value\r\n
Key: Value\r\n
Key: Value\r\n
...
\r\n\r\n
```

Print out each header and value via `data.split()`, which returns an array of lines of text in the response.  If `len(line.strip()) == 0`, you know you've reached a blank line.  Until then, you can split the line on the `:` character to separate the key from the value of each line of the header.  Print those separately, and then print the entire body when you have run out of header lines (in other words, after reaching the first blank line!).

## Extra Credit (50%): HTTP Server
Similarly, write an HTTP server that listens on a port (non-administrators can't listen on ports below 1024, so you might try port 8080 or something similar).  

To do this, you will first listen on a web port, as follows:

```python
def server(port):
    host = "0.0.0.0" # ourselves
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    sock.bind((host, port))
    sock.listen()
    
    while True: # accept one connection after another; do new requests have to wait while we process each one?
        conn, addr = sock.accept()
        data = ""
        while True:
            chunk = conn.recv(1024)
            if not chunk:
                break
            data += chunk.decode('utf-8', 'ignore')
            
        # Process the request here
```

When you get a request, again read the headers.  You can split the first line of the request by space, and you know that the second token will be the URL (see our HTTP request format above!).  That's going to be a file path on your computer.  You can open that file, read it, and send back the response as a properly formatted HTTP response message.

To read a file in python, you can do the following:

```python
f = open(filename, "r")
for line in f:
  print(line)
```  

To send an HTTP response header `HTTP/1.1 200 OK` followed by a `Content-Length` header indicating the number of bytes in the file we read, followed by the file data itself, over a TCP connection, you can do this:

```python
headers = "HTTP/1.1 200 OK\r\nContent-Length: " + str(len(response_data)) + "\r\n\r\n"
conn.sendall(headers)
conn.sendall(response_data)
conn.sendall("\r\n")
```

Test your server by running a web browser and accessing `http://localhost:<your port number>`.  In addition, test your client against your server (run the server first, then run the client!).

Note: please terminate the server as soon as you are finished with it.  We did not take action to secure this server and so it should not run on a computer that is connected to the Internet without a firewall blocking incoming connections!  For example, it will happily read any file path on your computer given as the HTTP request URL.  What might we do to prevent this?

## What to Turn In

1. Your Python HTTP client source file (and any helper file it imports).
2. A `README` that says how to run the client with its arguments and gives your answers to the bolded questions on this page.
3. If you do the extra credit server, include its source file and say so in the README.
4. Name your files and the folder or zip `<assignment>-<lastname>` (for example `httpclient-mongan.zip`), since this page does not give its own naming rule, and use the style guide for names inside your code.
5. Submit one zip file in Canvas on the course submission page for this assignment. Do not include `__pycache__`, virtual environments, or saved web pages. Do not include build output, compiled files, IDE or operating system files, old copies, or large data files. If you submit a repository, add a `.gitignore` so these stay out.
