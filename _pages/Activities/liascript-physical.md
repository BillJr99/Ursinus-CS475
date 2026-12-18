<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-physical.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# The Physical Layer

At the bottom of the stack, many computers share wires and radio waves. Today we ask how a bit becomes a signal, and how many senders take turns on one medium without ruining each other's messages.

**By the end of today you can:**

- Define a 1 and a 0 on an electronic medium
- Explain the Ethernet protocol, including how it avoids and recovers from collisions
- Explain CSMA and its use on the Internet
- Explain multiple access protocols that do not use CSMA, such as CDMA
- Explain what is different about wireless, including 802.11, with respect to collisions and hidden peers

<details><summary>Speaker notes</summary>

This is a long day, so we will move quickly through six ideas. Each one answers the same question: what do we do when more than one sender wants the same medium? Start thinking about a classroom full of people who all want to talk at once. We will use that picture all day.

</details>

## Communication over a Shared Medium

![Walkie-Talkie Public Domain Image](https://www.publicdomainpictures.net/pictures/180000/velka/walkie-talkie-1467272392l2b.jpg)

**Discuss:** How might you ensure that only one person speaks at a time?

**Discuss:** How do we know if a message is destined for us as opposed to someone else? What information would we need, and at what layer would we find it?

**Discuss:** At what point would you determine that your message was corrupted due to a collision? What would you do about it?

**Do:** Play it out. One person is the radio channel. Two others try to talk to a third, and your team writes down every rule it needed.

<details><summary>Speaker notes</summary>

Walkie-talkies are a good picture: one channel, many people, and nobody can listen while talking. Let teams invent rules before I name any of them. You will find that you have reinvented addressing and collision handling.

</details>

## Hubs and Collisions

**Discuss:** Hubs are repeater devices that echo the data from one sender to all ports. Why is this inefficient, and what could we do about it?

**Discuss:** Hubs even echo a packet back to the sender. Why is this useful for collision detection?

**Do:** Draw a diagram showing that a collision can occur even if two senders begin transmission on a clear line.

<details><summary>Speaker notes</summary>

Think about signal travel time. A wire is not instant, so two senders can both see a clear line and both begin. Your diagram needs a time axis. Ask which sender finds out first, and how.

</details>

## What Is a Bit?

**Discuss:** We transmit data using bits, which are either 1 (on) or 0 (off). You can imagine this as a tone that is either on or off. Why can we not simply set the voltage or tone high to transmit a 1, and turn it low or off to transmit a 0?

**Do:** Imagine a long run of 1s, then a long run of 0s. Write down what the receiver would see in each, and what it would lose.

<details><summary>Speaker notes</summary>

Think about the receiver. How does it know how long each bit lasts if nothing changes for a while? Hold that thought for two slides, when we get to Manchester encoding.

</details>

## Time Division: The ALOHA Protocol

[![Pure ALOHA](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Pure_ALOHA.svg)](https://commons.wikimedia.org/wiki/File:Pure_ALOHA.svg)

<small>Image: helix84, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

[![Slotted ALOHA](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Slotted_ALOHA.svg)](https://commons.wikimedia.org/wiki/File:Slotted_ALOHA.svg)

<small>Image: helix84, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

[![Aloha PureVsSlotted](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Aloha_PureVsSlotted.svg)](https://commons.wikimedia.org/wiki/File:Aloha_PureVsSlotted.svg)

<small>Image: !Original: KyurimVector: fl. This vector image includes elements that have been taken or adapted from this file: Aloha SvG.PNG (by Kyurim)., CC0, via Wikimedia Commons</small>

In Pure ALOHA, those who wish to transmit do so without checking if the medium is clear, so collisions can happen at any time. If a collision occurs, the nodes back off for a random period of time. If any part of a transmission is corrupted, the whole frame is discarded.

**Discuss:** For how long is the transmission of two packets of size T vulnerable to collision with one another in Pure ALOHA?

**Discuss:** What is the difference between Pure ALOHA and Slotted ALOHA? What is the vulnerable time period for two packets of size T in Slotted ALOHA? Which is more efficient?

**Do:** On a timeline, draw one frame of length T and mark every start time at which a second frame of length T would overlap it.

<details><summary>Speaker notes</summary>

The timeline is the whole argument. Slide the second frame along and mark where it touches the first. Do it once for pure, then once for the case where frames may only start on slot boundaries. Count the length of each marked region.

</details>

## ALOHA Transmission Efficiency

The probability of `x` nodes transmitting a frame at the beginning of a Slotted ALOHA frame, when nodes transmit with probability `G` on average, follows a Poisson distribution (an asymptotic extension of the Binomial Distribution):

$$P(x) = \frac{G^{x} e^{-nG}}{x!}$$

where `n` is 1 for slotted ALOHA and 2 for pure ALOHA.

**Discuss:** Why do you think `n = 2` for pure ALOHA in the formula above?

**Discuss:** What is `P(1)`, the probability that exactly one node transmits in a frame using Slotted ALOHA?

**Do:** In unslotted ALOHA, only one node may transmit during a specific frame, and no node may transmit during the prior frame. These are independent events, so the unslotted probability is `P = P(1) P(0)`. Work out what this is, and how it relates to the Slotted ALOHA probability of success.

<details><summary>Speaker notes</summary>

Connect this to the last slide: the vulnerable period doubled, and so did the exponent. For P(1), put x equal to 1 into the formula. Then do the same for P(0), and look at what the factor G to the x does when x is 0.

</details>

## Maximizing Efficiency

**Do:** Take the derivative of the probability function for slotted ALOHA and for unslotted ALOHA with respect to `G`, and set each equal to 0 to maximize the function. Let `x` be a constant 1 for a single transmitting node. At what value of `G` is each maximized? Plug that value in, with `x` equal to 1, to find the maximum transmission efficiency. Hint: use the product rule!

**Discuss:** How many transmitters do you think there are on the Internet? Why do they not all collide with each other? Might a router (or switch) do something that a repeater hub does not, that helps avoid collisions?

**Discuss:** What do you think a "collision domain" is?

<details><summary>Speaker notes</summary>

Give teams real time on the calculus. The two answers are small numbers you can compare, and the comparison is the point. Then step back: if the best we can do is a fraction of the medium, how does the whole Internet work? The answer is that we keep the collision domains small, which is what a switch does for us.

</details>

## Communicating a Bit with Ethernet (IEEE 802.3)

[![Manchester encoding both conventions](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Manchester_encoding_both_conventions.svg)](https://commons.wikimedia.org/wiki/File:Manchester_encoding_both_conventions.svg)

<small>Image: Stefan Schmidt, Public domain, via Wikimedia Commons</small>

**Discuss:** In your own words, how is a 0 or a 1 represented by 802.3 Manchester encoding?

**Do:** Look at a few values of the data, the clock and the Manchester encoding. Write down their values at a few snapshots in time. What binary expression relates the data and the clock to the Manchester encoding?

<details><summary>Speaker notes</summary>

Go back to the long run of ones from earlier. Watch what the signal does in the middle of each bit period. For the binary expression, make a table of data, clock and encoding at each snapshot, and look for a familiar logic gate.

</details>

## Carrier Sense Multiple Access (CSMA)

| Access Protocol | Description |
|---|---|
| 1-Persistent CSMA/CD (Ethernet - Unslotted) | Listen before sending (CSMA) and send when clear; if a collision is detected via the receiving line (CD), stop transmitting and randomly wait before retrying when the medium is clear. Alternatively, CSMA without CD cannot stop transmitting as soon as the collision is detected, but rather it completes the frame despite the data corruption. |
| Non-Persistent CSMA | Same as above, but also waits a random period of time even if the medium is clear. |
| P-Persistent CSMA (WiFi) | Similar to above, but waits for a random period of time only if the medium was first detected to be busy. Transmit at the beginning of a known time slot interval. |

<small>Adapted from [Wikipedia](https://en.wikipedia.org/wiki/Carrier-sense_multiple_access#Access_modes)</small>

[![CSMACD-Algorithm](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/CSMACD-Algorithm.svg)](https://commons.wikimedia.org/wiki/File:CSMACD-Algorithm.svg)

<small>Image: Runtux rob-nowman, renepick, Public domain, via Wikimedia Commons</small>

**Discuss:** Why not use Non-persistent CSMA for Ethernet instead of 1-Persistent CSMA? What is the benefit, and what is the sacrifice?

**Discuss:** What might be an appropriate upper bound for the random wait time after a collision? How might this bound change if collisions continue? What are the benefits and drawbacks of a very short or a very long bound?

**Discuss:** In what ways is Ethernet more efficient than ALOHA?

**Do:** Follow the flow chart for two senders who start at the same moment. Write down each step each sender takes.

<details><summary>Speaker notes</summary>

Compare the three rows by asking one question of each: what do I do when I want to send and the line is busy, and what do I do when it is clear? Teams that trace the flow chart for two senders will see why the random wait matters. If both wait the same amount, what happens next?

</details>

## Wired Ethernet

[![EthernetCableYellow3](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/EthernetCableYellow3.jpg)](https://commons.wikimedia.org/wiki/File:EthernetCableYellow3.jpg)

<small>Image: Raysonho @ Open Grid Scheduler / Grid Engine, CC0, via Wikimedia Commons</small>

[![Twisted pair based ethernet](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Twisted_pair_based_ethernet.svg)](https://commons.wikimedia.org/wiki/File:Twisted_pair_based_ethernet.svg)

<small>Image: Per Mejdal Rasmussen, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

[![CAT5e Cable](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/CAT5e_Cable.jpg)](https://commons.wikimedia.org/wiki/File:CAT5e_Cable.jpg)

<small>Image: Zephyris at the English language Wikipedia, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

**Discuss:** What are some ways an Ethernet cable can be multiplexed to support faster throughput (or more "lanes")?

**Discuss:** What do you think are the speed limiting factors for throughput on an Ethernet cable?

**Discuss:** In a twisted-pair cable such as CAT5e or CAT6, there are two cables for each Ethernet connector pin (each pin has a pin connector and a ring connector). How might differential voltages on these lines identify a 1 or a 0 bit?

**Discuss:** Do you think thicker copper wire can support higher frequency RF oscillations? What effect would this have on throughput?

<details><summary>Speaker notes</summary>

Look at the cable in the photo. There are eight wires, twisted in pairs. Ask why a cable maker would twist them, and what two wires carrying opposite voltages give a receiver that one wire does not. For throughput, think about the two things you can change: how fast you flip the signal, and how many signals you send at once.

</details>

## Wireless: The Hidden Node Problem

[![Wifi hidden station problem](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Wifi_hidden_station_problem.svg)](https://commons.wikimedia.org/wiki/File:Wifi_hidden_station_problem.svg)

<small>Image: Andrei Stroe, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

**Discuss:** Why can we not use CSMA/CD with WiFi like we could with Ethernet? Hint: the problem described by the three wireless nodes A, B and C above is called the "Hidden Node Problem".

**Discuss:** What are some ways we can mitigate the Hidden Node Problem?

**Do:** Place three people in a line. A and C cannot hear each other, but both can hear B. Act out what goes wrong when A and C both send to B.

<details><summary>Speaker notes</summary>

Stand three students up. The ones at the ends cannot hear each other, and the one in the middle hears both. Ask who can detect the collision, and where. Once teams see that only B knows, they are ready for the next slide.

</details>

## Wireless: CSMA/CA and Channels

[![Csma ca](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Csma_ca.svg)](https://commons.wikimedia.org/wiki/File:Csma_ca.svg)

<small>Image: jjgarcia.tsc, Attribution, via Wikimedia Commons</small>

[![2.4 GHz Wi-Fi channels (802.11b,g WLAN)](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/2.4_GHz_Wi-Fi_channels_(802.11b,g_WLAN).svg)](https://commons.wikimedia.org/wiki/File:2.4_GHz_Wi-Fi_channels_(802.11b,g_WLAN).svg)

<small>Image: Michael Gauthier, Wireless Networking in the Developing World KelleyCook, image improvements Whidou, French translation, CC BY-SA 3.0 (<https://creativecommons.org/licenses/by-sa/3.0>), via Wikimedia Commons</small>

**Discuss:** In the Carrier Sense Multiple Access with Collision Avoidance (CSMA/CA) algorithm in the flow chart above, what do RTS and CTS mean? To whom is an RTS or CTS message sent, if this feature is used?

**Discuss:** If a node hears an RTS message sent, but does not hear the corresponding CTS, what might be happening?

**Discuss:** How might we multiplex multiple WiFi access points across the 2.4GHz spectrum using Frequency Division Multiple Access (FDMA)? Which channel selections best avoid interference between access points?

**Do:** Using the channel picture, choose channels for three access points in one building so that none of them overlap.

<details><summary>Speaker notes</summary>

Go back to the hidden node slide and put RTS and CTS in the story. Ask who hears each message. Then look at the channel picture and notice how wide each channel is compared with the spacing between channel numbers.

</details>

## Code Division: CDMA

Assume orthogonal vectors a and b (called chip sequences or codes), generated from a [Hadamard-Walsh Code](https://en.wikipedia.org/wiki/Walsh_matrix):

![Orthogonal Vector Dot Product Definition from Wikipedia](https://wikimedia.org/api/rest_v1/media/math/render/svg/c416b33910828e0941fec78eec1170c79e7ca146)

![Orthogonality Properties from Wikipedia](https://wikimedia.org/api/rest_v1/media/math/render/svg/b5ac33e7c151f5eb8508fccd2e5305ec34da894b)

![Orthogonality Properties from Wikipedia](https://wikimedia.org/api/rest_v1/media/math/render/svg/912606ea626c1650f13c67d9a1a6d863dbea09a1)

![Orthogonality Properties from Wikipedia](https://wikimedia.org/api/rest_v1/media/math/render/svg/813662c13436da6b0d1ac81794f2b6153b43b91e)

![Orthogonality Properties from Wikipedia](https://wikimedia.org/api/rest_v1/media/math/render/svg/26c2776779006d52a1a7f74012c9639d3dd5a997)

[![Cdma orthogonal signals.png](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Cdma_orthogonal_signals.png)](https://commons.wikimedia.org/wiki/File:Cdma_orthogonal_signals.png#/media/File:Cdma_orthogonal_signals.png)

<small>Image: [CC BY-SA 3.0](http://creativecommons.org/licenses/by-sa/3.0/), [Link](https://commons.wikimedia.org/w/index.php?curid=443155)</small>

**Discuss:** What is a Walsh Matrix?

**Discuss:** A spreading sequence `v` is computed from each node's chip code so that each 1 in the vector stays a 1 and each 0 becomes a -1. Why do you think this is done?

**Do:** Take two chip codes from a small Walsh matrix, such as `(1, 1)` and `(1, -1)`, and compute their dot product.

<details><summary>Speaker notes</summary>

Every sender uses the whole medium at once, and what separates them is the code. The dot product of two different codes is the property to look for. Check your answer by computing it by hand, and see what the number tells you.

</details>

## CDMA: Sending and Decoding

**Discuss:** Each node transmits `v` for a 1 and `-v` for a 0 bit. What do you think is transmitted if no data is intended to be sent?

**Discuss:** What happens if you take the dot product of a received vector with a sender's spreading code? How might this change if there is interference from simultaneous transmissions? Specifically, what is the most important attribute of each value in the resulting dot product to determine which bit was transmitted? (Hint: it is not the magnitude of the value itself.)

**Discuss:** How is constructive interference used to encode, and so to extract, data from a shared medium when collisions occur between senders?

**Discuss:** What sacrifice was made to enable this spread-spectrum technique?

**Do:** Let two senders each send a 1 at the same moment, using the two chip codes from the last slide. Add the two signals, then take the dot product of the sum with each sender's code.

<details><summary>Speaker notes</summary>

This is the most abstract idea of the day, so work the small example slowly. Add the two signals, take each dot product, and look only at the sign. The last question is about cost, so think about how much spectrum each bit now needs compared with a plain on-off signal.

</details>

## Wrap-Up

**Exit question (in your notebook):** Pick one medium we met today, such as walkie-talkies, a hub, an Ethernet cable or WiFi. Which sharing method suits it best, and what does that method give up?

**After class:**

- [Kurose Notes](http://www-net.cs.umass.edu/kurose_ross/ppt-8e/Chapter_7_v8.0.pptx)
- [CDMA Example](http://www.ece.ualberta.ca/~elliott/ee552/studentAppNotes/2000f/misc/CDMA/)
- [CDMA Example on Wikipedia](https://en.wikipedia.org/wiki/Code-division_multiple_access#Example)

<details><summary>Speaker notes</summary>

Every one of today's protocols is a way to share one medium. The lesson to take with you is that each trades something, such as simplicity, efficiency, or spectrum, for something else. We will see the same trade again at every layer.

</details>
