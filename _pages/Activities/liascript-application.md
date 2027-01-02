<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-application.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# The Application Layer

At the top of the stack are the protocols that people actually use. Both of today's examples, HTTP and SMTP, are plain text that you can type by hand.

**By the end of today you can:**

- Describe how HTTP and SMTP work, and what each message looks like
- Say how a client knows where a message, a header and a body begin and end
- Tell the story of a packet from one end to the other

<details><summary>Speaker notes</summary>

Everything we learned underneath exists so that these two protocols can be this simple. Notice that nothing here talks about addresses, routes or lost packets. HTTP and SMTP just assume that bytes will arrive, in order, from the layers below.

</details>

## HTTP

![Http request telnet ubuntu](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Http_request_telnet_ubuntu.png)

<small>Image: TheJosh, Public domain, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Http_request_telnet_ubuntu.png)</small>

**Discuss:** If a web page contained an image, what would need to happen? How might this be optimized? Hint: this optimization is implemented in HTTP/1.1.

**Discuss:** What information could be stored to maintain state between requests, that is, to associate a request with a particular user or session? Why is a stateful session mechanism not built into HTTP?

**Discuss:** Look up a few HTTP response code numbers. What pattern do you see?

**Do:** In the screenshot, circle the request line, the headers and the blank line.

<details><summary>Speaker notes</summary>

This is like the traces we looked at in the first week, and now every part of it should make sense. The image question is about how many round trips a page costs. For state, think about what your browser sends back each time that it did not send the first time.

</details>

## HTTP Details You Will Need

**Discuss:** What are some HTTP client headers, and what do they do?

**Discuss:** How do you upload a file via HTTP?

**Discuss:** Since socket I/O is typically a blocking call, how can you know how much data to read from the socket so that you do not block forever waiting for data that never arrives?

**Discuss:** How do you know when you are finished sending or receiving headers? How do you parse each header? How do you know when HTTP (or web page) data begins and ends?

**Do:** Pick one header you know, such as the one your browser uses to say what kind of content it accepts. Write one line on who reads it and what they do with it.

<details><summary>Speaker notes</summary>

The last two questions are exactly the problem you will meet when you write the HTTP client. Think about the blank line and the length of the body. Each of them is a rule you can use to answer the question about blocking forever.

</details>

## One Real Request, Line by Line

Run this in a shell:

```bash
mkdir -p /tmp/httpdemo && cd /tmp/httpdemo
printf '<!doctype html>\n<title>Hi</title>\n<h1>Hello</h1>\n' > index.html
python3 -m http.server 8123 &
sleep 2
curl -sv http://127.0.0.1:8123/index.html
```

`>` lines are what curl sends; `<` lines are what the server answers; `*` lines are curl's notes, and their wording depends on your version of curl. The last three lines are the page itself:

```text
*   Trying 127.0.0.1:8123...
* Connected to 127.0.0.1 (127.0.0.1) port 8123
> GET /index.html HTTP/1.1
> Host: 127.0.0.1:8123
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.0 200 OK
< Server: SimpleHTTP/0.6 Python/3.12.3
< Date: Sat, 02 Jan 2027 11:14:26 GMT
< Content-type: text/html
< Content-Length: 49
< Last-Modified: Sat, 02 Jan 2027 11:14:24 GMT
<
<!doctype html>
<title>Hi</title>
<h1>Hello</h1>
```

- **Request line:** method, path, version.
- **`Host`:** required in HTTP/1.1; names one site on a shared IP.
- **`User-Agent`, `Accept`:** who is asking, and what body types it can read.
- **Blank `>` line:** the headers end. A `GET` has no body, so the server can answer.
- **Status line:** version, code, reason. `200` means the file was found. This small server answers in HTTP/1.0, although curl asked in HTTP/1.1.
- **`Server`, `Date`:** who answered, and when.
- **`Content-type`:** how to read the body; the browser chooses a renderer from it.
- **`Content-Length`:** exact byte count, so a socket reader stops there instead of waiting for close.
- **`Last-Modified`:** lets a cache revalidate later.
- **Blank `<` line:** headers end; everything after it is the body.

**Do:** Repeat with `/missing.html` and compare status lines. Then send `-H 'Accept: text/plain'` and watch your header appear among the `>` lines. Stop the server with `kill %1` when you are done.

## SMTP

```text
S: 220 smtp.example.com ESMTP Postfix
C: HELO relay.example.com
S: 250 smtp.example.com, I am glad to meet you
C: MAIL FROM:<bob@example.com>
S: 250 Ok
C: RCPT TO:<alice@example.com>
S: 250 Ok
C: RCPT TO:<theboss@example.com>
S: 250 Ok
C: DATA
S: 354 End data with <CR><LF>.<CR><LF>
C: From: "Bob Example" <bob@example.com>
C: To: Alice Example <alice@example.com>
C: Cc: theboss@example.com
C: Date: Tue, 15 Jan 2008 16:02:43 -0500
C: Subject: Test message
C: 
C: Hello Alice.
C: This is a test message with 5 header fields and 4 lines in the message body.
C: Your friend,
C: Bob
C: .
S: 250 Ok: queued as 12345
C: QUIT
S: 221 Bye
{The server closes the connection}
```

<small>(From Wikipedia)</small>

**Discuss:** How does a mail client tell the server that it has finished sending a message? What if the sender wants to transmit that character?

**Discuss:** How might a sender authenticate against the server?

**Discuss:** Where does the sender indicate their email address? What unfortunate consequence could result from this?

**Discuss:** How might a sender attach a file? What might you do if you were sending non-text, like an MP3 file, over a text-based protocol like this one?

**Do:** Mark each line in the transcript as a command or a reply, and say which side sent it.

<details><summary>Speaker notes</summary>

Read it as a conversation between two polite programs. The lines that start with a number are the server's answers, and the numbers are meant for programs while the words are meant for people. The same idea shows up in HTTP status codes. For the sender question, find every place in the transcript where the sender says who they are.

</details>

## End-to-End Review

[Watch the end-to-end review video](https://www.youtube-nocookie.com/embed/TJiW31F5xrE)

**Discuss:** Describe, in your own words, the life of a packet from end to end.

**Do:** Draw the packet's path from a browser to a web server. At each stop, write which layer is working and what header it adds or reads.

<details><summary>Speaker notes</summary>

This is the review for the whole unit, so go slowly. Start at the browser, where the application layer builds a request, and then push it down the layers one at a time, wrapping it in a header at each. Do the same on the far side, in reverse. Teams that lose their place can use the layer table.

</details>

## Wrap-Up

**Exit question (in your notebook):** Which layer did you find hardest to picture, and what would help?

**After class:** Read the [Kurose Notes](http://www-net.cs.umass.edu/kurose_ross/ppt-8e/Chapter_2_v8.1.pptx) on the application layer.

<details><summary>Speaker notes</summary>

Next time, security. Everything we have built so far was designed for a friendlier Internet, and now we ask what happens when someone is listening or lying.

</details>
