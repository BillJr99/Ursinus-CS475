---
layout: assignment
permalink: /Assignments/HTTPClient
title: "CS475: Computer Networks - HTTP Client"


info:
  coursenum: CS475
  points: 100
  purpose: "A web browser is a socket program that sends a few lines of text and reads text back. Writing that client yourself shows you exactly what HTTP is, and that a protocol is just an agreement about what to send and in what order."
  goals:
    - To implement a socket-based client
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan"
        one: "No plan yet."
        two: "A plan with gaps: some steps, but not how you will test them."
        three: "A clear plan: the steps, the data you need, and how you will check it works."
      - description: "Request, response and parsing"
        one: "No working request yet."
        two: "A request is sent and a response is read, but the status line or headers are not parsed."
        three: "A request is sent, the whole response is read, and the status line and headers are parsed."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question or a blocker is described, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted two or more days late, or not at all."
        two: "Submitted up to one day late."
        three: "Submitted on or before the due date and time."
  rubric:
    - weight: 8
      description: "Accept the web server (and optional port) as command-line arguments"
      preemerging: "The server is hard-coded and cannot be changed"
      beginning: "An argument is read, but it fails when it is missing or has the wrong form"
      progressing: "The host is read, but the port cannot be changed, or a missing argument causes a crash"
      proficient: "The host is read from a command-line argument, an optional port argument is supported (default 80), and a missing argument prints a usage message"
    - weight: 11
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
    - weight: 5
      description: "Submitted on time"
      preemerging: "Not submitted before it closes, 10 days after the due date."
      beginning: "Submitted two or more days late, before it closes. The 10% per day late penalty also applies."
      progressing: "Submitted up to one day late. The 10% late penalty also applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 5
      description: "Documented"
      preemerging: "The README is missing, and the code has no comments."
      beginning: "A README exists but does not say how to run the client or what arguments it takes."
      progressing: "The README says how to run the client, but the code has no comments, or nothing says what AI tools you used."
      proficient: "The README says how to run the client with its arguments and shows a sample run. Comments explain the request, the response loop and the header parsing, and a last line says what AI tools you used and how, or that you used none."
    - weight: 3
      description: "All required files included"
      preemerging: "The client source file is missing."
      beginning: "The client is there, but a helper file it imports or the README is missing."
      progressing: "Every file is there, but one will not open, is empty, or is the wrong version."
      proficient: "One zip holds the client source file, any helper file it imports, and the README. If you did the extra credit server, its source file is there too and the README says so."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The zip is buried in saved web pages, virtual environments, build output and old copies."
      beginning: "Several unneeded items are included, such as saved web pages, a virtual environment or compiled files."
      progressing: "One unneeded item is included, such as a stray backup or a hidden system file."
      proficient: "Only the required files are in the zip: no saved web pages, virtual environments, build output, compiled files, IDE or system files, old copies or large data files."
    - weight: 3
      description: "Well organized"
      preemerging: "The code has no clear structure."
      beginning: "The client works but is one long block with no separate steps."
      progressing: "The code is split into steps (connect, send, read, parse), with one step doing too much."
      proficient: "The code separates connecting, sending the request, reading the response, and parsing the status line and headers, in the order the client does them."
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

tags:
  - http

---

## What to Do

You will write a client that asks a web server for a page and prints what comes back. The code below gets you started. Build the client in the order below, and run it after each step.

1. Read the web server (and, if you like, the port) from the command line. The port defaults to 80.
2. Send this request over a socket, with every line ending in `\r\n`:

   ```text
   GET /index.html HTTP/1.1\r\n
   Host: www.google.com\r\n
   \r\n
   ```

   The blank last line tells the server the request is over. This starter code sends it:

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

3. Read the response and print it. This loop works, and it stops when the headers end with a blank line:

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

   Run it against a web server you know. It prints the headers but not the body, and it can hang. Here is why: `recv(1024)` waits until it has up to 1024 bytes or the server closes the connection, much like `input()` waits for you to type. The fix is the next step.
4. Read less at a time. Read until a newline arrives, so you handle one line at a time. The first line is the status line, which has this form. Split it on spaces to get the response code, and print the code.

   ```text
   HTTP/1.1 200 OK\r\n
   ```
5. The lines after it are headers, in this form. Split each on the first `:` and print the key and the value separately. Stop at the first blank line (`len(line.strip()) == 0`).

   ```text
   Key: Value\r\n
   Key: Value\r\n
   Key: Value\r\n
   ...
   \r\n\r\n
   ```
6. Print everything after that blank line. That is the body.
7. Test it against a known web server and keep the output for your README.

### Extra Credit (50%): HTTP Server

This part is optional. It earns extra credit if the client is finished first.

Write a server that listens on a port above 1024, such as 8080 (only administrators can listen on lower ports). Start from this:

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
            if data.endswith("\r\n\r\n"): # a browser keeps the connection open, so stop at the blank line
                break

        # Process the request here
```

Split the first line of the request on spaces. The second piece is the URL, which here is a file path on your computer (see the request format above). Open that file, and send it back as a properly formatted HTTP response.

To read a file in Python, you can do this:

```python
f = open(filename, "r")
for line in f:
  print(line)
```

A socket sends bytes, so read the file in binary mode and encode the headers before you send them. To send an HTTP response header `HTTP/1.1 200 OK` followed by a `Content-Length` header with the number of bytes in the file, then the file data itself, over a TCP connection, you can do this:

```python
response_data = open(filename, "rb").read()
headers = "HTTP/1.1 200 OK\r\nContent-Length: " + str(len(response_data)) + "\r\n\r\n"
conn.sendall(headers.encode())
conn.sendall(response_data)
conn.sendall("\r\n".encode())
```

Test the server with a web browser at `http://localhost:` and your port number. Then test your client against it: start the server first.

Stop the server as soon as you finish. It is not secured, so it should not run on a computer that is open to the Internet. It will happily read any file path on your computer. What might we do to prevent this? Answer in your README.

## What to Turn In

Submit one zip on the course submission page for this assignment in Canvas. It holds:

- Your Python HTTP client source file, and any helper file it imports.
- A `README` that says how to run the client with its arguments, shows a sample run, and, if you did the server, answers the question about securing it.
- The server source file, only if you did the extra credit. Say so in the README.

This page does not prescribe file names. Name your files clearly and use the same convention for all of them. Leave out saved web pages, virtual environments, build output, compiled files, IDE and operating system files, old copies and large data files. If you use a repository, add a `.gitignore`.

## How It Is Graded

The rubric below has one row for each requirement in the steps above, plus rows for turning the work in on time, documenting it, including every file, leaving out anything extra, organizing it, naming it, and using the feedback on your first draft. The Proficient column is a checklist: if your work matches every entry, you have full credit. The extra credit server is graded separately and is not in the rubric.

## Self-Check

You can test the client on your own computer without the Internet. Make a folder with a file named `index.html`, run `python3 -m http.server 8080` in it, and run your client against `localhost` and port `8080`. Then check that:

- It prints a status line with the code `200`.
- It prints each header as a key and a value.
- It prints the body, which should match the file's text.
- It does not hang. If it does, the loop is waiting for bytes that will not come.
- Asking for a file that does not exist prints the code `404` and still ends cleanly.
