<!--
author:   William Mongan
language: en
narrator: US English Male

comment: Render with https://www.billmongan.com/LiaScript/?https://raw.githubusercontent.com/BillJr99/Ursinus-CS475/gh-pages/_pages/Activities/liascript-routing.md

link:   https://cdn.jsdelivr.net/gh/BillJr99/Ursinus-Boilerplate-Assets@main/css/liascript-custom.css?v=2025-08-23-4
        https://fonts.googleapis.com/css2?family=Lexend+Deca&display=swap

-->
# Routing Protocols

A router needs to know which neighbor leads toward a destination. Today we see how routers learn that, inside one network and between many.

**By the end of today you can:**

- Describe how routing works in local area and wide area networks
- Explain and compare Distance Vector, hierarchical and BGP routing
- Run Dijkstra's and Bellman-Ford algorithms by hand on a small graph

<details><summary>Speaker notes</summary>

Last unit, a packet carried a destination address and each router picked the next hop. Today we answer the question we left open: where does the router's table come from? We will build it two ways, then ask what changes when the network is the whole Internet.

</details>

## Classful Network Addressing

| Class | Leading Bits | Number of Networks | Size of Each Network |
|---|---|---|---|
| A | 0 | 128 | 16M |
| B | 10 | 16K | 64K |
| C | 110 | 2M | 256 |
| D | 1110 | Multicast | |
| E | 1111 | Reserved | |

**Discuss:** How many bits make up the network and node address of a class A, B and C network?

**Discuss:** Using Classless Inter-Domain Routing, how many subnet bits would correspond to a class A, B and C network?

**Discuss:** Does a router need to store forwarding information for every single host on the Internet? How might it group its routing table for efficiency? This is called Hierarchical Routing.

**Do:** From the table, work out how many bits each class uses for its network part, and how many are left for the node.

<details><summary>Speaker notes</summary>

Start from the size of each network, which tells you the node bits. The rest are the network bits. Then notice that CIDR lets us pick the boundary anywhere, so the class letters are only a special case. The third question is the one to remember: grouping addresses is what makes routing tables small enough to work.

</details>

## Link-State Routing: OSPF and Dijkstra's Algorithm

[![Dijkstra Animation](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Dijkstra_Animation.gif)](https://commons.wikimedia.org/wiki/File:Dijkstra_Animation.gif)

<small>Image: Ibmua, Public domain, via Wikimedia Commons</small>

```text
let Q = []

for vertex in G:
    distance[vertex] = inf
    prev[vertex] = nil
    Q.append(vertex)

distance[source] = 0

while not Q.empty():
    let u = Q[distance.argmin] # the cheapest destination so far
    Q.remove(u)

    for v in u.neighbors:
        # proposed distance is the current cost to get to u by the
        # cheapest means, plus the cost to get from u to v
        let dist = distance[u] + u.cost(v)

        if dist < distance[v]: # is this cheaper than the current cost to v?
            distance[v] = dist
            prev[v] = u
```

[Open the OSPF code example](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FOSPF.zip&title=OSPF)

**Discuss:** Once a shortest path has been found to a destination, how might it be communicated from router to router? What information does each router need to forward to the next destination, and how is this different from what a switch uses?

**Discuss:** Initially, who is the cheapest destination, when nearly all of the nodes are infinite cost?

**Discuss:** Dijkstra's Algorithm is called a "greedy algorithm". Why do you think that is?

**Do:** Execute Dijkstra's Algorithm on the graph above, using node **a** as the source. Then count how many cost comparisons you made.

<details><summary>Speaker notes</summary>

Do not run the animation yet. First run the algorithm on a small graph on the board, one row of the table per step. Teams should say aloud which node is the cheapest destination so far, and why that one is final. Then count comparisons per edge.

</details>

## Distance Vector Routing: RIP and Bellman-Ford

```text
distance = [inf] * N
prev = [null] * N
distance[source] = 0

for i in range(V.length):
    for (u, v, w) in edges:
        dist = distance[u] + w
        if dist < distance[v]:
            distance[v] = dist
            prev[v] = u
```

[Open the RIP code example](https://www.billmongan.com/Ursinus-CS475/assets/code-viewer.html?zip=https%3A%2F%2Fraw.githubusercontent.com%2FBillJr99%2FUrsinus-CS475%2Fgh-pages%2Ffiles%2Freplit%2FRIP.zip&title=RIP)

**Discuss:** What is the length of the longest path you can traverse after each iteration of the loop?

**Discuss:** What would happen if the graph had a negative weight edge cycle?

**Do:** Execute the Bellman-Ford Algorithm on the same graph as the Dijkstra animation, using node **a** as the source. Count the cost comparisons.

<details><summary>Speaker notes</summary>

Compare this to Dijkstra on the same graph. Bellman-Ford has no priority queue and no global view. Each pass relaxes every edge once, so ask what each pass has bought you. That is the question the first discussion item is getting at.

</details>

## Comparing the Two

**Discuss:** Why might one use the Bellman-Ford Algorithm instead of Dijkstra's Algorithm for routing, when Dijkstra's Algorithm is more time efficient on a single host?

**Discuss:** How does a node learn what the network topology looks like to facilitate these computations?

**Do:** Make a two-column list of what a router must know in each approach, and who tells it.

<details><summary>Speaker notes</summary>

This is the design question. One approach needs the whole map, and the other needs only what the neighbors say. Ask which one you would rather run on a router with little memory, and which one needs more messages.

</details>

## The Count-to-Infinity Problem

[![Small Network](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/Small_Network.png)](https://commons.wikimedia.org/wiki/File:Small_Network.png)

<small>Image: David Condrey, CC BY-SA 3.0 (<https://creativecommons.org/licenses/by-sa/3.0>), via Wikimedia Commons</small>

**Discuss:** Suppose the top right node learns that it can reach the bottom-most node by going through the node at top center. The node at top center knows it can reach the top right node by a direct connection. If the connection from the top center node to the bottom-most node is severed, why might it believe that it can still reach it by routing traffic through the top right node? How would their network costs be affected? What would happen to the perceived cost from the perspective of the top-right node as the top-center node updates its own cost? This is called the Count-to-Infinity Problem.

**Discuss:** How can we fix this? Some node should indicate that its cost has become infinite. Which one? This is called Route Poisoning.

**Discuss:** Alternatively, which link should stop advertising its route, and to whom? This is called Split Horizon.

**Do:** Write the table of costs that each of the three nodes holds, round by round, after the link is cut. Stop when you see the pattern.

<details><summary>Speaker notes</summary>

Make three people stand in for the three nodes, and let them whisper costs to each other, one round at a time. Each one trusts what the others last said. Let the costs climb for a few rounds before anyone suggests a fix. The article linked at the end of class goes deeper.

</details>

## Routing at Scale: Hierarchical Routing

[![RR BGP](https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/RR_BGP.svg)](https://commons.wikimedia.org/wiki/File:RR_BGP.svg)

<small>Image: Shiyu Ji, CC BY-SA 4.0 (<https://creativecommons.org/licenses/by-sa/4.0>), via Wikimedia Commons</small>

**Discuss:** What information needs to be shared among the edge routers, versus the information shared within each network cluster?

**Discuss:** Suppose a network has a route of `192.168.1.0/24` and `0.0.0.0/0` (known as a "default route"). The address `192.168.1.2` would match both. Which route should you choose, and why? How can you determine which routing table match is the "best" one?

**Do:** Write `192.168.1.2` in binary, and compare it to the first 24 bits of each route. Count how many bits match each one.

<details><summary>Speaker notes</summary>

BGP is how the clusters of networks, which we call autonomous systems, talk to each other. Inside each cluster they can use any algorithm they like. Between clusters they share only what they need to. For the default route, count how many bits of each route actually matched.

</details>

## Wrap-Up

**Exit question (in your notebook):** Why does the Internet use a different routing approach between networks than inside them?

**After class:**

- [Kurose Notes](http://www-net.cs.umass.edu/kurose_ross/ppt-8e/Chapter_5_v8.0.pptx)
- [Count to Infinity Problem](https://www.interviewbit.com/blog/count-to-infinity-problem/)
- [BGP](https://en.wikipedia.org/wiki/Border_Gateway_Protocol)

<details><summary>Speaker notes</summary>

The two algorithms are the engine, and hierarchy is the chassis. We need both to make routing work for the whole Internet, and we will finish the unit with BGP.

</details>
