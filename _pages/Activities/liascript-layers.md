<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-layers.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Networking: A Layered Approach

A global network is too big to understand all at once. We split it into layers, where each layer does one job and uses the layer below it.

**By the end of today you can:**

- Name the layers of the OSI Reference Model and say what each one does
- Map the TCP/IP layers to the OSI layers

<details><summary>Speaker notes</summary>

Last time we saw three protocols doing three different jobs. Today we give those jobs names. A model like this does not run on any computer. It is a way of organizing our thinking, and it lets us study one concern at a time.

</details>

## The OSI Reference Model

| Layer | Layer Name | Protocol Data Unit | Description |
|---|---|---|---|
| 7 | Application | | Application-level messages |
| 6 | Presentation | | Encoding, compression, encryption, etc. |
| 5 | Session | | User state to maintain a sense of "connection" at the application, for example, cookies to represent a shopping cart |
| 4 | Transport | Datagram | Segmentation, robust/reliable communications, including sequencing and acknowledgements |
| 3 | Network | Packet | Addressing and routing information |
| 2 | Link | Frame | Error correction and resubmission between two nodes (or a "hop") on the network path |
| 1 | Physical | Bit | Representing a binary 1 and a 0 over a wired or wireless communication |

<small>Adapted from [Wikipedia](https://en.wikipedia.org/wiki/OSI_model#Layer_architecture)</small>

**Discuss:** Take a shopping service over HTTP with user accounts and a shopping cart. What does each layer do for it?

**Do:** On your team's page, write one sentence for each layer, using the shopping service.

<details><summary>Speaker notes</summary>

Go from the top down. The cart is the session layer's job: the site has to remember who you are between requests. Ask where the password is encrypted, and where the bits turn into a signal. Teams will disagree about the presentation layer, and that is fine, because real protocols do not always fit it neatly.

</details>

## A Change of Medium

**Discuss:** What do you think would happen to this shopping service if the user switched to a wireless connection to reach the web site?

**Do:** Mark on your page which of the seven layers would have to change, and which could stay as they are.

<details><summary>Speaker notes</summary>

This is the payoff of layering. If the design is good, the shopper should not notice, and only the bottom layers change. Ask teams to defend any layer they said must change.

</details>

## The TCP/IP Architecture

[![IP stack connections](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/IP_stack_connections.svg)](https://commons.wikimedia.org/wiki/File:IP_stack_connections.svg)

<small>Image: en:User:Kbrose, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

[![UDP encapsulation](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/UDP_encapsulation.svg)](https://commons.wikimedia.org/wiki/File:UDP_encapsulation.svg)

<small>Image: en:User:Cburnett original work, colorization by en:User:Kbrose, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

**Discuss:** How do the OSI layers map to the TCP/IP architecture? What does TCP stand for?

**Discuss:** Is TCP present in this architecture? What is there in its place, and how does it differ from TCP?

**Do:** Redraw the OSI table with a second column that shows which TCP/IP layer covers each OSI layer.

<details><summary>Speaker notes</summary>

Look at the second picture, which shows data wrapped in a header at each layer. Ask what a UDP datagram carries, and who is responsible if a datagram is lost.

</details>

## Layers in Everyday Speech

**Discuss:** What services would help at each layer to communicate a sentence from one side of the classroom to someone on the other side?

**Do:** Pass a sentence across the room using only the services your team listed, and note where it goes wrong.

<details><summary>Speaker notes</summary>

Make it physical. Someone has to speak (physical), someone has to pass it along (link), someone has to know the destination (network), and someone has to confirm it arrived (transport). Let teams find the gaps themselves.

</details>

## Wrap-Up

**Exit question (in your notebook):** Which layer would you want to understand best if your job were to make a web site faster? Why?

**After class:** Read the [Kurose notes on Chapter 1](http://www-net.cs.umass.edu/kurose_ross/ppt-8e/Chapter_1_v8.1.pptx).

<details><summary>Speaker notes</summary>

From here on, each week of the course lives at one layer. Keep this table, because we will keep coming back to it.

</details>
