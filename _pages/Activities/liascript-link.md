<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-link.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# The Link Layer

The link layer moves a frame from one node to the next node on the path, one hop at a time. Today we look at what a frame contains, how a receiver finds its edges and checks for damage, and how a switch learns who is where.

**By the end of today you can:**

- Explain the role and responsibility of the link layer
- Mark where a protocol data unit starts and ends using bit flags
- Define a packet, including its boundaries and standard features
- Use an ARP table to track MAC addresses on a switch, and tell a hub from a switch
- Explain how a sliding window protocol gives efficient, in-order transmission
- Explain the role of link layer protocols such as ARP and the Ethernet and WiFi frame

<details><summary>Speaker notes</summary>

Last time we shared a wire. Now suppose a long stream of ones and zeros arrives. Where does a message start, who is it for, and was it damaged on the way? That is the link layer's job, and it works one hop at a time.

</details>

## A Link Layer Ethernet Frame Encapsulating a Packet

[![Ethernet Type II Frame format.svg](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Ethernet_Type_II_Frame_format.svg)](https://commons.wikimedia.org/wiki/File:Ethernet_Type_II_Frame_format.svg#/media/File:Ethernet_Type_II_Frame_format.svg)

<small>Image: Public Domain, [Link](https://commons.wikimedia.org/w/index.php?curid=1546835)</small>

[![Ethernet frame](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Ethernet_frame.svg)](https://commons.wikimedia.org/wiki/File:Ethernet_frame.svg)

<small>Image: Self-made, Public domain, via Wikimedia Commons</small>

**Discuss:** These packets are made of individual bits, so a receiver sees a stream of ones and zeros. How can we be sure we are reading from the start of a message, and that we did not start listening in the middle?

**Discuss:** What do you think it means to "frame" a packet? What might a "preamble" have to do with framing at the link layer?

**Do:** On the frame picture, circle each field and write down how many bytes it takes.

<details><summary>Speaker notes</summary>

Imagine tuning in to a radio station halfway through a sentence. The receiver needs a pattern that it can recognize and that tells it where a frame begins. Look for that pattern at the left side of the picture.

</details>

## Addresses and Boundaries

**Discuss:** What constitutes an address at the link layer? How large is this address, and how does it differ from an IP address?

**Discuss:** The Ethernet frame is nothing more than a sequence of bits. How might we indicate [when a packet begins and ends](https://en.wikipedia.org/wiki/Ethernet_frame#Structure) so that receivers know how to parse the data?

**Do:** Find the destination and source addresses in the frame picture. Then open the linked page and find how the end of a frame is marked.

<details><summary>Speaker notes</summary>

We will keep two kinds of address apart all term. One names a card on this one link, and the other names a place on the whole Internet. Ask what would happen if a MAC address had to say where something is.

</details>

## WiFi and Broadcast Frames

**Discuss:** An 802.11 WiFi frame supports additional message types to request permission, and to acknowledge permission, to and from an access point. Why does this differ from an 802.3 Ethernet frame?

**Discuss:** An 802.11 WiFi frame has an additional address field beyond the sender and receiver. What address might this represent?

**Discuss:** The MAC address `ff:ff:ff:ff:ff:ff` is reserved and does not represent a single node. What might it represent, and what would a switch do on seeing such a message?

**Do:** Sketch a WiFi frame as a row of boxes. Label the three addresses with the nodes they might hold, using a laptop, an access point and a server.

<details><summary>Speaker notes</summary>

Think back to the hidden node problem from last class. Why would a wireless sender need to ask for permission? For the third address, trace a packet from a laptop to a web server through an access point. For the all-ones address, think about shouting in a room instead of talking to one person.

</details>

## The Cyclic Redundancy Check (CRC)

```text
let x = the bits representing the coefficients of a polynomial with coefficients 1 or 0
let i = 0
let result = input + ([0] * len(x)) # append len(x) 0 bits to the end of input
repeat until result[:len(input)] == 0: # until the non-remainder bits are 0
    let wnd = result[i:i+len(x)] # the leftmost bits of the input
    wnd = wnd XOR x
    result[i:i+len(x)] = wnd
    i = i + 1
crc_encoding = result[:-len(x)] # the rightmost bits of the output
```

**Discuss:** How often does this CRC execute while a packet transits from a source to a destination across multiple hops?

**Discuss:** In addition to the CRC, the receiver makes a final check at a higher layer of the network stack. Why might this extra check occur?

**Do:** Pick a short input and a short polynomial of your own, and run the procedure by hand on your team's page.

<details><summary>Speaker notes</summary>

Read the procedure aloud once, line by line, before anyone starts. It is long division with XOR in place of subtraction. Mistakes will come from moving the window, so move it one bit at a time. Then ask the first question and count the hops.

</details>

## What Can a CRC Catch?

**Discuss:** CRC can be used to [correct](https://web.archive.org/web/20250609190055/https://www.drdobbs.com/an-algorithm-for-error-correcting-cyclic/184401662) single bit errors. What types of bit errors can the CRC detect, even if it cannot correct them?

**Discuss:** The resulting encoding can be thought of as a remainder. In your own words, what is the relationship between the remainder, the input and the polynomial coefficient bits?

**Do:** Using your hand-worked example, flip one bit of the encoded result and run the check again. Then flip two bits.

<details><summary>Speaker notes</summary>

The experiment settles more than I can explain. See what happens to the remainder when you change a bit. Then think about what kind of change might leave the remainder looking right.

</details>

## The ARP Protocol

![Wireshark ARP Trace](https://wiki.wireshark.org/uploads/__moin_import__/attachments/AddressResolutionProtocol/arp.png)

[![2550T-PWR-Front](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/2550T-PWR-Front.jpg)](https://commons.wikimedia.org/wiki/File:2550T-PWR-Front.jpg)

<small>Image: Geek2003, CC BY-SA 3.0 (<https://creativecommons.org/licenses/by-sa/3.0>), via Wikimedia Commons</small>

**Discuss:** How might each computer keep track of the MAC addresses of the nodes around it?

**Discuss:** What would happen if a node's IP address changes? What can we do about this?

**Discuss:** What would happen if a new node connected to a switch? Does the switch have to be set up to communicate with it? Why or why not?

**Do:** Find the request and the reply in the trace. Write down who asked, who answered, and what each learned.

<details><summary>Speaker notes</summary>

The trace shows a question sent to everyone and an answer sent to one person. Ask why the first one has to go to everyone. Then talk about how long a remembered answer should be trusted.

</details>

## Hubs, Switches and Unknown Addresses

**Discuss:** Initially, a switch might not know which interface a particular node is connected to. Switches cannot send ARP packets on their own. What should the switch do if it receives a packet for a node whose MAC address it does not yet know?

**Discuss:** How might an "improved hub" (a "switch") use this information to reduce collisions within its collision domain? Beyond the information in an ARP packet, what information does the switch need to store?

**Discuss:** Suppose a packet goes from a source to a destination through several intermediate nodes. How might the link layer frame be updated at each step?

**Discuss:** What happens if the MAC address of the next hop is unknown to a node, and it does not learn it after sending an ARP request?

**Do:** Draw a switch with four ports and four computers. Start with an empty table, and fill it in as computers 1 and 3 send frames to each other.

<details><summary>Speaker notes</summary>

Walk through the empty table slowly. The switch learns by listening to who sends, and not only by who it was told about. Teams should say aloud, for each frame, which ports it goes out of. For the last two questions, ask what each hop must rewrite.

</details>

## Wrap-Up

**Exit question (in your notebook):** A frame has a preamble, addresses and a CRC. Choose one and say what would break if it were missing.

**After class:** Read the [Kurose Notes](http://www-net.cs.umass.edu/kurose_ross/ppt-8e/Chapter_6_v8.0.pptx) on the link layer.

<details><summary>Speaker notes</summary>

The sliding window idea comes up again when we reach TCP. The link layer's version works for one hop. Keep the picture of a window of frames in flight, with acknowledgments coming back, and we will build on it.

</details>
