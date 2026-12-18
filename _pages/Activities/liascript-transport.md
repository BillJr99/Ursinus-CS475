<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-transport.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# The Transport Layer

The network layer delivers packets to a machine, and does so with no promises. The transport layer turns that into a conversation between two programs. UDP promises almost nothing, and TCP promises a lot.

**By the end of today you can:**

- Describe the role of the transport layer
- Describe UDP and TCP, and the quality of service each one offers
- Explain how TCP manages congestion without help from the network
- Define a sliding window protocol for efficient, in-order, buffered communication

<details><summary>Speaker notes</summary>

We have an address that gets a packet to a machine. Today we get it to the right program on that machine, and then we decide how much we trust the network. UDP trusts it completely, and TCP trusts nothing, so TCP has to do a great deal of work. That work fills most of the day.

</details>

## User Datagram Protocol (UDP)

| | |
|---|---|
| Source Port (16 bits) | Destination Port (16 bits) |
| Length (16 bits) | Checksum (16 bits) |

**Discuss:** What do you think a port number represents? In other words, how does the transport layer multiplex, or share, the network?

**Discuss:** Review the [UDP RFC](https://tools.ietf.org/html/rfc768) and describe the format of the checksum.

**Do:** Open the RFC and find the checksum paragraph. Write its rule in your own words.

<details><summary>Speaker notes</summary>

The header is only four fields, so it is the shortest we will see. Ask what a machine with many programs running does when a packet arrives, and which field answers that question. The RFC is only a few pages. Read the checksum section together.

</details>

## What UDP Does Not Do

**Discuss:** Error detection is also employed at the link layer. Why might error detection occur at this layer?

**Discuss:** UDP does not inherently acknowledge packet receipt. Why is it valuable to detect packet errors anyway?

**Discuss:** What must one do if ordered, reliable packet delivery is essential? What kind of applications might benefit from a transport protocol that does not provide reliable automatic retransmission?

**Do:** Review the [example UDP socket program](https://www.baeldung.com/udp-in-java). What revisions would you make to add ordered packet delivery and reliable retransmission? List them.

<details><summary>Speaker notes</summary>

Your list from the last exercise is a design for reliability on top of UDP, so keep it. Think about which applications would rather lose a packet than wait for it. A live video call is one example to start from.

</details>

## Transmission Control Protocol (TCP)

| | | |
|---|---|---|
| Source Port (16 bits) | Destination Port (16 bits) | |
| Sequence Number (32 bits) | | |
| Acknowledgement Number (32 bits) | | |
| Offset (4 bits) | Reserved (3 bits) | Bit Flags (9): Nonce, Congestion Window Reduced, ECN Echo, Urgent, ACK, Push, Connection Reset, SYN, FIN |
| Window Size (16 bits) | | |
| Checksum (16 bits) | Urgent Pointer (16 bits) | |
| Options | | |

**Discuss:** Which field helps ensure that packets are delivered in the order in which they are sent?

**Discuss:** What is the disadvantage of starting the sequence numbering at 0? How might the sender and receiver agree on starting sequence numbers?

**Discuss:** Which fields are used to establish and terminate a connection?

**Do:** Mark every field in this header that you could not find in the UDP header, and say what job it does.

<details><summary>Speaker notes</summary>

The table is a simplification of the real picture, where the fields are packed in rows of 32 bits. Compare the two headers and notice how much more TCP carries. Each extra field exists because TCP has to remember something that UDP does not.

</details>

## The Three-Way Handshake

[![Tcp-handshake](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Tcp-handshake.svg)](https://commons.wikimedia.org/wiki/File:Tcp-handshake.svg)

<small>Image: 300px-Tcp-handshake.png: derivative work: Snubcube, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

[![Tcp state diagram fixed new](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Tcp_state_diagram_fixed_new.svg)](https://commons.wikimedia.org/wiki/File:Tcp_state_diagram_fixed_new.svg)

<small>Image: Scil100, CC BY-SA 3.0 (<https://creativecommons.org/licenses/by-sa/3.0>), via Wikimedia Commons</small>

[![TCP CLOSE](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/TCP_CLOSE.svg)](https://commons.wikimedia.org/wiki/File:TCP_CLOSE.svg)

<small>Image: Clemente, CC BY-SA 3.0 (<https://creativecommons.org/licenses/by-sa/3.0>), via Wikimedia Commons</small>

**Discuss:** The SYN packet is used to synchronize, or start, a connection. Three messages establish a bidirectional connection. What do you think they contain?

**Discuss:** Review the flow chart to terminate a connection. How many connections are present in a typical TCP communication, and why?

**Discuss:** Do you think a UDP connection is also bidirectional? Why or why not?

**Do:** Act out the handshake with two people, and write what each message says. Then act out the close.

<details><summary>Speaker notes</summary>

Think of a phone call. Both sides need to know that the other side can hear them before either begins. Ask who has proved what after each of the three messages. Then look at the state diagram, which is the whole protocol on one page. Do not memorize it. Use it as a map.

</details>

## Reliable Retransmission Protocol with TCP

| Sender | Receiver |
|---|---|
| Send 100 Bytes SEQ=0 | ACK 100 |
| Send 100 Bytes SEQ=100 | ACK 200 |
| Send 100 Bytes SEQ=200 | (Lost) |
| Send 100 Bytes SEQ=300 | (Received, ACK 200) |
| Send 100 Bytes, SEQ=400 | (Received, ACK 200) |
| Retransmit Starting at SEQ=200 | ACK 500 |

**Discuss:** What does ACK 100 imply?

**Discuss:** Why does the receiver continue to send ACK 200 even as additional packets arrive?

**Discuss:** Why did the sender retransmit duplicate packets, and what happens to those packets? What might be an improved sequencing protocol?

**Do:** Redraw the table with a sender window of 3 packets, and mark what the sender is allowed to send at each step.

<details><summary>Speaker notes</summary>

Read each row as a story. Ask what the receiver knows, what it can say, and what it cannot say. The window is the sliding window protocol from the goals. It is how a sender keeps the pipe full while it waits for acknowledgments. Draw the window as a box that moves to the right.

</details>

## Congestion and Flow Control with TCP

[![Tcp](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Tcp.svg)](https://commons.wikimedia.org/wiki/File:Tcp.svg)

<small>Image: Mike de, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

[![TCP Slow-Start and Congestion Avoidance](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/TCP_Slow-Start_and_Congestion_Avoidance.svg)](https://commons.wikimedia.org/wiki/File:TCP_Slow-Start_and_Congestion_Avoidance.svg)

<small>Image: Fleshgrinder, GPLv3 (<http://www.gnu.org/licenses/gpl-3.0.html>), via Wikimedia Commons</small>

[![CongWin in TCP Tahoe e Reno](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/CongWin_in_TCP_Tahoe_e_Reno.png)](https://commons.wikimedia.org/wiki/File:CongWin_in_TCP_Tahoe_e_Reno.png)

<small>Image: NetMasterNa, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

**Discuss:** Which phase of TCP transmission features the fastest growth?

**Discuss:** When a loss occurs, implying congestion, slow start begins again by sending 1 maximum segment size (MSS) and doubling with each successful ACK. At what point does slow start change to congestion avoidance following a loss?

**Discuss:** What are some ways a sender might determine that a loss has occurred?

**Do:** On the second picture, label each phase, and mark where a loss happens.

<details><summary>Speaker notes</summary>

Start with the shape of the curves. The plot shows how fast the sender is sending over time. Name each part of the curve before reading the questions. The sender has no instrument for congestion, so ask how it finds out.

</details>

## Losses, Tahoe and Reno

**Discuss:** Might it be a good idea to "fast retransmit" a packet that has been lost, perhaps for reasons other than congestion, without restarting slow start?

**Discuss:** How might you compute a round trip time estimate to decide that a packet has been lost? Should you assume a loss as soon as this estimate has been reached?

**Discuss:** How does TCP Tahoe improve over TCP Reno by avoiding a return to slow start from the beginning on packet loss?

**Discuss:** What would be the advantages and disadvantages of leaving slow start after observing rising round trip times, rather than waiting for a loss, as TCP Vegas does?

**Do:** Using the Tahoe and Reno plot, mark where each version returns to a window of 1 and where it does not.

<details><summary>Speaker notes</summary>

Compare the two curves after the first loss. One of them falls much further than the other, and teams should say which. Ask what each one assumes about the cause of the loss.

</details>

## Fairness: TCP and UDP Together

**Discuss:** Suppose you have a UDP socket open and transmitting, causing congestion on the network. The TCP senders throttle back automatically due to congestion control. What happens to the UDP sender? Over time, what happens to the throughputs of the TCP senders? What can we do to make throughput fairer for everyone?

**Do:** Draw the throughput of one UDP sender and two TCP senders over time on a shared link.

<details><summary>Speaker notes</summary>

This is the cost of leaving the rules to the senders. Ask who is following them, and who is not. This is a point we will return to when we discuss quality of service.

</details>

## Avoiding a Return to Slow Start by Monitoring the Round Trip Time

$$RTT_{i} = \alpha \times RTT_{i-1} + (1 - \alpha) \times t$$

**Discuss:** Describe, in your own words, how the round trip time is updated at each iteration.

**Discuss:** What do you think is the purpose of the $\alpha$ term, which is a value between `0` and `1`?

**Discuss:** What does it mean if $\alpha$ is `0.5`? How about `0` and `1`?

**Do:** Take a starting estimate of 100 ms and a new measurement of 200 ms. Compute the new estimate for $\alpha$ equal to `0`, `0.5` and `1`.

<details><summary>Speaker notes</summary>

Let the three numbers do the work. Teams will see what each value of alpha does to the estimate, and that is the answer to the last two questions. A good estimate is a blend of the old and the new.

</details>

## Improved Estimation: Jacobson/Karels

$$RTT_{i} = RTT_{i-1} \times (\alpha \times (t - RTT_{i-1}))$$

$$Deviation_{i} = Deviation_{i-1} + \frac{1}{4} \times (|t - RTT_{i-1}| - Deviation_{i-1})$$

$$TimeOut = RTT_{i} + 4 \times Deviation_{i}$$

**Discuss:** What new feature of the round trip time is being used to estimate a good timeout interval?

**Discuss:** Why do you think powers of `2` were selected for the constants in these formulas?

**Discuss:** How does the role of $\alpha$ differ between the original definition and this one?

**Do:** Assume the previous deviation was 0 and the previous estimate was 100 ms. Compute the new deviation for a measurement of 200 ms.

<details><summary>Speaker notes</summary>

Why add a safety margin to an average? Ask what a timeout based on the average alone would do when the network is jittery. The powers of two are about arithmetic that a computer does cheaply.

</details>

## The Small Packet Problem and Nagle's Algorithm

![Nagle's Algorithm Transmission Timeline; Mogul, J. and G. Minshall. "Rethinking the TCP Nagle algorithm." Comput. Commun. Rev. 31 (2001): 6-20.](https://d3i71xaburhd42.cloudfront.net/9b7eb88be27bdbc790969c8997e76ce2fbb56b12/4-Figure1-1.png)

<small>Figure: Mogul, J. and G. Minshall. "Rethinking the TCP Nagle algorithm." Comput. Commun. Rev. 31 (2001): 6-20.</small>

**Discuss:** How large would each packet be if a sentence was transmitted one character at a time over TCP?

**Discuss:** How might we reduce this overhead? Specifically, from the diagram, how long does Nagle propose to buffer data before sending a single unified packet? In other words, what event triggers a TCP transmission when using Nagle's Algorithm?

**Discuss:** What do you think the `TCP_NODELAY` TCP configuration parameter means? How about `TCP_QUICKACK`? What problem do you think each one solves?

**Do:** Count the bytes of headers versus data if you send the word "hello" one character at a time. Use the sizes in the TCP header table above.

<details><summary>Speaker notes</summary>

Remember that the packet carries its header every time. Ask what a single byte of data costs, and what a typing user would feel if we waited to fill a packet. The two settings are about switching the optimization off, so ask when you would want that.

</details>

## Wrap-Up

**Exit question (in your notebook):** For each of UDP and TCP, name one application that you would build on it, and say why.

**After class:**

- [Kurose Notes](http://www-net.cs.umass.edu/kurose_ross/ppt-8e/Chapter_3_v8.0.pptx)
- [The UDP Protocol RFC768](https://tools.ietf.org/html/rfc768)
- [Example UDP Socket Program](https://www.baeldung.com/udp-in-java)

<details><summary>Speaker notes</summary>

The reliability you designed in the early discussion is what TCP builds into the protocol. Keep these pictures with you, because every later transport topic uses them.

</details>
