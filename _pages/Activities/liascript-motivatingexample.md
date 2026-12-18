<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-motivatingexample.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Motivating Examples: nslookup, HTTP, Traceroute

When you open a web page, a lot happens between your keyboard and the server. Today we look at three small pieces of it, using packet traces, and ask why the network is built from loosely connected protocols.

**By the end of today you can:**

- Say what the Time-to-Live field does and how traceroute uses it
- Find a DNS question and its answers in a packet trace
- Read the text of an HTTP request and response
- Explain why different protocols handle different jobs

<details><summary>Speaker notes</summary>

We have not named any layers yet. Today is about noticing. You will see three real traces, one for each tool, and the questions on each slide are meant to start an argument, not to be answered in one word. We will come back to every one of these protocols later in the term, so do not worry if some details are new.

</details>

## How Today Runs

| Part | What your team does |
|---|---|
| Ping and traceroute | Read a trace, then explain Time-to-Live |
| DNS | Find the question and the answers in a trace |
| HTTP | Read a request and a response |
| Wrap-up | Say why one big protocol would not work |

**Do:** Sit with your team. One of you reads each trace aloud and the rest point to the lines being described.

<details><summary>Speaker notes</summary>

Work in pairs or threes. The trace screenshots are small, so one person should read them out. If you have your own computer open, run the commands as we go. We will not use them for grading, so mistakes are fine.

</details>

## Control Messages with ICMP and Ping

![A Wireshark trace of the traceroute program](https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/images/activity-motivatingexamples/traceroute.png)

This Wireshark trace shows the traceroute program. Each line is a reply from one network node on the path to the destination.

**Discuss:** What do you think Time-to-Live means?

**Discuss:** The trace returns results from each node on the path, but each response looks like an error. What does the Time-to-Live have to do with finding each hop on the path?

**Discuss:** The round-trip time usually grows as the path gets longer, but not strictly so. Why?

**Do:** Run `traceroute` (or `tracert` on Windows) to a web site you use, and count the hops.

<details><summary>Speaker notes</summary>

Start with the name. Time-to-Live sounds like seconds, but think about what a router could do with a counter that goes down by one at every hop. Then ask what happens at the moment the counter hits zero, and who gets told. The "error" in the trace is the clue: the routers are not failing, they are answering. For the third question, remember that each reply is a separate packet that takes its own trip, so the numbers do not have to rise in order.

</details>

## IP Address Resolution with the DNS Protocol

![A Wireshark trace of a DNS lookup](https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/images/activity-motivatingexamples/dns.png)

This trace shows a program asking for the IP address that goes with a name.

**Discuss:** What port number is used to make the DNS request?

**Discuss:** What domain was searched for, and what answers were returned? Where in the trace are the returned addresses?

**Discuss:** Why do you think more than one answer was returned?

**Do:** Run `nslookup www.google.com` and compare your answers to the trace.

<details><summary>Speaker notes</summary>

Point to the destination port in the first packet of the trace and to the answer section of the second. Let teams find them before I say where they are. For the last question, think about what you would want if you ran a very busy web site.

</details>

## The HTTP Application-Layer Protocol

![A Wireshark trace of an HTTP request](https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/images/activity-motivatingexamples/httprequest.png)

![A Wireshark trace of an HTTP response](https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/images/activity-motivatingexamples/httpresponse.png)

The command used to connect to the web server was `telnet www.google.com 80`.

**Discuss:** What text is in the HTTP request? What kind of data formatting do you see in it? Do you see the same format in the response, and what does the response return besides the web page?

**Discuss:** What would happen if an image or other media appeared in the HTTP response?

**Discuss:** You usually type `http://www.google.com` into a browser, and here we used `telnet www.google.com 80`. Why did we not need a DNS lookup and the IP address instead?

**Do:** Copy one header from the request or the response onto your team's page, and say in your own words what you think it is for.

<details><summary>Speaker notes</summary>

Notice that this is plain text. You could type this request yourself, and in the HTTP Client assignment you will. The headers have a name, a colon and a value, and the blank line matters. For the last question, think about who does the name lookup when you type a name into telnet, and when.

</details>

## Wrap-Up

**Exit question (in your notebook):** Ping, DNS and HTTP are three different protocols that cooperate. Why not one big protocol that does everything?

**Next time:** We name the layers and see how they fit together.

<details><summary>Speaker notes</summary>

Collect a few answers. The point to land is that each of these three protocols does one job and trusts the others to do theirs, and that this is what lets us improve one without breaking the rest. That idea is the whole course.

</details>
