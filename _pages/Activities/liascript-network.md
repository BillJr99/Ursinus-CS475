<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-network.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# The Network Layer

The link layer gets a frame across one hop. The network layer gets a packet across the whole Internet. It does that with addresses, routers and a handful of helper protocols.

**By the end of today you can:**

- Describe the roles and responsibilities of the network layer
- Explain NAT, DNS, DHCP and ICMP and ping
- Tell IPv4 and IPv6 addressing apart, and say how tunnels join them
- Explain why private subnets need multiplexing, and what NAT and port forwarding do
- Define subnets of any size with CIDR, and the class A, B and C subnets
- Tell a switch from a router
- Explain what a VPN does over existing network infrastructure

<details><summary>Speaker notes</summary>

This is the biggest day of the unit, so we will keep each slide short. The thread running through it is one question: a packet has an address on the far side of the world, and every router in between must decide where to send it next, using only the header. Keep that question in your head as we go through the fields.

</details>

## The IP Packet Header

[![IPv4 Packet-en](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/IPv4_Packet-en.svg)](https://commons.wikimedia.org/wiki/File:IPv4_Packet-en.svg)

<small>Image: Michel Bakni, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

**Discuss:** What types of protocols can we denote in an IP packet? What is the purpose of the Version field? What is the purpose of the TTL field?

**Discuss:** What addresses are placed in the source and destination fields? How might this differ from the MAC addresses in the link layer header?

**Discuss:** What, if any, information helps IP provide throughput control, error correction or packet ordering? What, in your own words, is "Best Effort" quality of service?

**Do:** For each field in the header picture, write one phrase for what a router would use it for.

<details><summary>Speaker notes</summary>

Go field by field, and ask what a router could do with each one. The TTL is an old friend from the traceroute demo. For the last question, look for fields that say anything about order or speed, and see what is missing.

</details>

## IP Addressing

[![Ipv4 address.svg](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Ipv4_address.svg)](https://commons.wikimedia.org/wiki/File:Ipv4_address.svg#/media/File:Ipv4_address.svg)

<small>Image: By [Indeterminate](https://en.wikipedia.org/wiki/en:User:Indeterminate) - Own work, Public Domain, [Link](https://commons.wikimedia.org/w/index.php?curid=2868206)</small>

**Discuss:** How large is an IPv4 address? What is the largest and smallest value that each octet can represent?

**Discuss:** How many IPv4 addresses can be allocated on the Internet?

**Do:** Write your computer's IP address, and then write it again in binary.

<details><summary>Speaker notes</summary>

An octet is eight bits. Work out the range of one octet first, and then count the octets. You will need your binary form again in a few slides, when we split it into a network part and a host part.

</details>

## IP Fragmentation

[![PDU Fragmentation-en](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/PDU_Fragmentation-en.png)](https://commons.wikimedia.org/wiki/File:PDU_Fragmentation-en.png)

<small>Image: Michel Bakni, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

**Discuss:** IP fragments are sized in 8-byte blocks. Which fields of an IP packet are modified to show that a packet is a fragment, and what part of the overall packet it represents?

**Discuss:** Another layer of the network stack can perform fragmentation to regulate transmission rate. However, no information about network throughput and performance is kept at this layer. What do you think is the purpose of fragmentation here?

**Do:** A packet is split in three. On the header picture, mark which fields would differ between the three pieces.

<details><summary>Speaker notes</summary>

Ask what changes between the pieces, and what has to stay the same so the receiver can put them back together. For the second question, remember that each link on the path has its own limit on how large a frame can be.

</details>

## Address Lookups with DNS

[![Domain name space.svg](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Domain_name_space.svg)](https://commons.wikimedia.org/wiki/File:Domain_name_space.svg#/media/File:Domain_name_space.svg)

<small>Image: Public Domain, [Link](https://commons.wikimedia.org/w/index.php?curid=387678)</small>

[![Example of an iterative DNS resolver.svg](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Example_of_an_iterative_DNS_resolver.svg)](https://commons.wikimedia.org/wiki/File:Example_of_an_iterative_DNS_resolver.svg#/media/File:Example_of_an_iterative_DNS_resolver.svg)

<small>Image: By Lion Kimbro - Own work, Public Domain, [Link](https://commons.wikimedia.org/w/index.php?curid=386517)</small>

[![DNS in the real world.svg](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/DNS_in_the_real_world.svg)](https://commons.wikimedia.org/wiki/File:DNS_in_the_real_world.svg#/media/File:DNS_in_the_real_world.svg)

<small>Image: By Lion Kimbro - Own work, Public Domain, [Link](https://commons.wikimedia.org/w/index.php?curid=386501)</small>

**Discuss:** How many DNS servers are there? How is the DNS "database" stored on the Internet?

**Discuss:** If DNS is distributed, how does one locate the right DNS server for the network being sought?

**Discuss:** What is the difference between a recursive DNS lookup and an iterative one?

**Do:** Use the second picture to trace one lookup. Write down each server asked, in order.

<details><summary>Speaker notes</summary>

The first picture is the shape of the name space, and the second is a walk through it. Ask who does the walking: the client, or a server on its behalf. That is exactly the recursive and iterative difference, so let teams find it from the picture.

</details>

## Subnetting

[![Subnetting Concept.svg](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Subnetting_Concept.svg)](https://commons.wikimedia.org/wiki/File:Subnetting_Concept.svg#/media/File:Subnetting_Concept.svg)

<small>Image: By [Michel Bakni](https://www.wikidata.org/wiki/Q81411358) - Own work, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), [Link](https://commons.wikimedia.org/w/index.php?curid=71691822)</small>

**Discuss:** What is the relationship between the number of node addresses and the subnet number that follows the network address?

**Discuss:** Write one of the IP addresses in binary. Given the number of node addresses in each subnet, which bits are the network address, and which are the node address?

**Do:** Take the binary address you wrote earlier, and draw a line where the network part ends for a subnet of 256 addresses, and then for a subnet of 16.

<details><summary>Speaker notes</summary>

Think of the network part as the street and the node part as the house number. A bigger subnet needs more bits for house numbers, so fewer bits are left for the street. Count the node addresses, and ask how many bits that takes.

</details>

## Network Configuration with DHCP

[![DHCP session](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/DHCP_session.svg)](https://commons.wikimedia.org/wiki/File:DHCP_session.svg)

<small>Image: Gelmo96, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

**Discuss:** What information do you expect to be in a DHCP packet?

**Discuss:** Why do you think there are two different "handshakes" in this protocol? What is the difference between the two, and what might happen if only one were present?

**Do:** Look up the RFC for DHCP. Find where your IP address, the gateway, the subnet mask and the DNS servers are in the message.

<details><summary>Speaker notes</summary>

Imagine plugging a laptop in for the first time. It has no address, so how does it ask anything? Notice who talks first in the picture, and who talks second. Reading the RFC is a skill we will use all term, so take your time with it.

</details>

## Port Forwarding and Network Address Translation (NAT)

[![NAT Concept-en](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/NAT_Concept-en.svg)](https://commons.wikimedia.org/wiki/File:NAT_Concept-en.svg)

<small>Image: Michel Bakni, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

[![Network Address Translation (file2)](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Network_Address_Translation_%28file2%29.jpg)](https://commons.wikimedia.org/wiki/File:Network_Address_Translation_(file2).jpg)

<small>Image: Yangliy at English Wikibooks, Public domain, via Wikimedia Commons</small>

**Discuss:** What is the relationship between a host's IP address and the externally-facing IP address of the network?

**Discuss:** How does one address a packet to a host with a private IP address behind a NAT network?

**Discuss:** When a packet arrives at the local network's router, what additional information is needed to identify which private node should receive it?

**Discuss:** What are some of the compromises made by NAT? What are the benefits? What would make NAT unnecessary?

**Do:** On the first picture, follow a request from a private host out to a web server and the reply back. Write the addresses and ports on each leg.

<details><summary>Speaker notes</summary>

The router keeps a table, and the table is the whole trick. Ask what the router writes down when a request leaves, and what it looks up when a reply arrives. Then ask what happens to a stranger trying to start a conversation from the outside.

</details>

## The Internet Control Message Protocol (ICMP)

[![ICMP header - General-en.svg](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/ICMP_header_-_General-en.svg)](https://commons.wikimedia.org/wiki/File:ICMP_header_-_General-en.svg#/media/File:ICMP_header_-_General-en.svg)

<small>Image: By [Michel Bakni](https://www.wikidata.org/wiki/Q81411358) - (2012) [TCP/IP Illustrated Volume 1 (Second ed.)](https://web.archive.org/web/20171120064332/http://www.r-5.org/files/books/computers/internals/net/Richard_Stevens-TCP-IP_Illustrated-EN.pdf), Pearson Education, Inc., p. 355 [ISBN](https://en.wikipedia.org/wiki/International_Standard_Book_Number): 0321336313., [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0), [Link](https://commons.wikimedia.org/w/index.php?curid=89010113)</small>

**Discuss:** What type and code are used for an ICMP Ping echo request and reply?

**Discuss:** What type and code are used for an ICMP TTL Expired message?

**Discuss:** What other control messages does ICMP support? Why can we not rely on ICMP messages to regulate transmissions on the Internet?

**Do:** Look up the ICMP type and code numbers, and write them beside the traceroute trace from our first class.

<details><summary>Speaker notes</summary>

You will use these exact numbers in the traceroute assignment. For the last question, ask whether a router is obliged to send an ICMP message, and whether anything guarantees it arrives.

</details>

## IPv6

[![IPv6 address terminology-en](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/IPv6_address_terminology-en.svg)](https://commons.wikimedia.org/wiki/File:IPv6_address_terminology-en.svg)

<small>Image: Michel Bakni, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

[![Ipv6 header](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Ipv6_header.svg)](https://commons.wikimedia.org/wiki/File:Ipv6_header.svg)

<small>Image: Mro, CC BY-SA 3.0 (<https://creativecommons.org/licenses/by-sa/3.0>), via Wikimedia Commons</small>

[![IPv6 IPv4-Mapped address structure-en](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/IPv6_IPv4-Mapped_address_structure-en.svg)](https://commons.wikimedia.org/wiki/File:IPv6_IPv4-Mapped_address_structure-en.svg)

<small>Image: Michel Bakni, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

**Discuss:** How big is an IPv6 address? How many such addresses are there?

**Discuss:** What is the purpose of the Flow label?

**Discuss:** How is an IPv4 address represented by an IPv6 address?

**Do:** Compare the IPv6 header picture to the IPv4 header. List the fields that are gone, and the fields that are new.

<details><summary>Speaker notes</summary>

Compare the two headers. Ask which fields went away and why, and then look for the field that has no counterpart in the old one. The third picture is the bridge between the two worlds, and we will use it in the next slide.

</details>

## Virtual Private Networking (VPN) and Tunneling

[![IPTunnelDiagram 01-12-07](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/IPTunnelDiagram_01-12-07.jpg)](https://commons.wikimedia.org/wiki/File:IPTunnelDiagram_01-12-07.jpg)

<small>Image: Mouchoir le Souris at the English Wikipedia, CC BY-SA 3.0 (<http://creativecommons.org/licenses/by-sa/3.0/>), via Wikimedia Commons</small>

[![IPSec VPN-en](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/IPSec_VPN-en.svg)](https://commons.wikimedia.org/wiki/File:IPSec_VPN-en.svg)

<small>Image: Michel Bakni, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

**Discuss:** From the perspective of the network, what is a tunnel?

**Discuss:** How might a tunnel send IPv6 traffic over a network that involves IPv4 nodes and networks?

**Discuss:** How might a tunnel connect a computer to a local corporate network (a VPN)?

**Do:** On the tunnel picture, mark which headers are outside and which are inside at each point along the path.

<details><summary>Speaker notes</summary>

Think of mailing an envelope inside another envelope. The middle of the network only reads the outer one. Ask what the two ends must agree on for this to work.

</details>

## Wrap-Up

**Exit question (in your notebook):** A router forwards a packet using only its header. Which fields did it need, and which could it ignore?

**After class:** Read the [Kurose Notes](http://www-net.cs.umass.edu/kurose_ross/ppt-8e/Chapter_4_v8.0.pptx) on the network layer.

<details><summary>Speaker notes</summary>

Over the next weeks we return to each of these. Addressing and subnets come first, then routing, which is how routers learn where to send things. Keep this list of protocols handy.

</details>
