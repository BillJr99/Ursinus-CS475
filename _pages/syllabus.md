---
layout: syllabus
permalink: /
title: "CS475: Computer Networks"
tags:
  - networks
  - syllabus

    
info:
  course_number: CS475
  course_sections: 
  - section: "A"
  course_title: "Computer Networks"
  credit_hours: "4 Semester Hours"
  course_homepage: "https://www.billmongan.com/Ursinus-CS475/"
  class_notebook: https://ursinuscollege365-my.sharepoint.com/personal/wmongan_ursinus_edu/Documents/Class%20Notebooks/CS475%20Spring%202023
  ical: files/CS475.ics
  course_prerequisites: "CS274"
  course_start_date: "2023/01/16"
  course_end_date: "2023/05/03"
  course_description: "Architecture and protocols of computer networks. Protocol layers; network topology; data-communication principles, including circuit switching, packet switching and error control techniques; sliding window protocols, protocol analysis and verification; routing and flow control; local and wide area networks; network interconnection; client-server interaction; emerging networking trends and technologies; topics in security and privacy. This course will satisfy the College requirement for a capstone experience in the major. Prerequisite or co-requisite: CS-274. Offered in the spring of odd years. Three hours per week. Four semester hours."
  welcome_message: "Welcome to CS475!"
  questions: |
    Specifically, we will collectively consider questions like:
    <ul>
    <li>What happens when one requests a webpage from a popular website like Google?</li>
    <li>How can we organize the complexity of a global network into smaller components that we can understand, standardize, and optimize independently?</li>
    <li>How can we use standards to establish protocols to communicate over the Internet in ways that satisfy heterogeneous use cases and requirements?</li>
    <li>How are security and privacy built into the network?</li>
    </ul>  
  class_meets_days:
    isM: true
    isT: false
    isW: true
    isR: false
    isF: true 
    isS: false
    isU: false
  class_meets_locations:
  - section:
    - day: "M"
      starttime: "9:00 AM"
      endtime: "9:50 AM"
      place: "PFA 007"
    - day: "W"
      starttime: "9:00 AM"
      endtime: "9:50 AM"
      place: "PFA 007"
    - day: "F"
      starttime: "9:00 AM"
      endtime: "9:50 AM"
      place: "PFA 007"
  midtermexam: 
    - mdate: "2023/03/01"
      mstarttime: "9:00 AM"
      mendtime: "9:50 AM"
      mroom: "Regular Class Period"      
  finalexam: 
    - fdate: "2023/05/06"
      fstarttime: "1:00 PM"
      fendtime: "4:00 PM"
      froom: "Regular Class Period"
  late_penalty_per_period: 10
  late_penalty_period: "day"
  deliverable_lock_days: 10
  banner: |
    <div style="width: 100%; display: table; border-collapse:separate; border-spacing:5px;">
    <div style="width: 100%; display: table-row;">
        <div style="display: table-cell; padding:5px; width:33%;">
            <a title="Offnfopt, Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:OSI_Model_v1.svg"><img width="100%" style="display:block;" alt="OSI Model v1" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/OSI_Model_v1.svg"></a>
        </div>
        <div style="display: table-cell; padding:5px; width:33%;">
            <a title="Rarelibra, Public domain, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:World_map_of_submarine_cables.png"><img width="100%" style="display:block;" alt="World map of submarine cables" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/World_map_of_submarine_cables.png"></a>
        </div>
        <div style="display: table-cell; padding:5px; width:33%;">
            <a title="Shiyu Ji, CC BY-SA 4.0 &lt;https://creativecommons.org/licenses/by-sa/4.0&gt;, via Wikimedia Commons" href="https://commons.wikimedia.org/wiki/File:RR_BGP.svg"><img width="100%" style="display:block;" alt="RR BGP" src="https://commons.wikimedia.org/w/index.php?title=Special:Redirect/file/RR_BGP.svg"></a>
        </div>
    </div>
    </div>
    
instructors:
- name: William Mongan
  title: Professor
  email: wmongan@ursinus.edu
  phone: "610-409-3410"
  office: "Pfahler Hall 101L"
  webpage_url: "http://www.billmongan.com"
  picture: https://www.billmongan.com/images/profile.png
  officehours:
  - day: "M"
    starttime: "12:00 PM"
    endtime: "1:00 PM"
    location: "Pfahler 101L"        
  - day: "W"
    starttime: "12:00 PM"
    endtime: "1:00 PM"
    location: "Pfahler 101L" 
  - day: "R"
    starttime: "9:00 AM"
    endtime: "10:00 PM"
    location: "Pfahler 101L"     
  - day: "R"
    starttime: "11:00 AM"
    endtime: "12:00 PM"
    location: "Pfahler 101L" 
  - day: "F"
    starttime: "12:00 PM"
    endtime: "1:00 PM"
    location: "Pfahler 101L" 
    
textbooks:
- title: "An Introduction to Computer Networks"
  authors: "Peter L Dordal"
  edition: "2nd Edition"
  isbn: "978-0133594140"
  link: http://intronetworks.cs.luc.edu/
  isrequired: true 
  freelyavailable: http://intronetworks.cs.luc.edu/current2/ComputerNetworks.pdf
- title: "TCP/IP Tutorial and Technical Overview"
  authors: "Lydia Parziale et al"
  edition: "IBM Redbook"
  isbn: "N/A"
  link: https://www.redbooks.ibm.com/redbooks/pdfs/gg243376.pdf
  image: false
  isrequired: true
  freelyavailable: https://www.redbooks.ibm.com/redbooks/pdfs/gg243376.pdf
- title: "Computer Networking: A Top Down Approach"
  authors: "Jim Kurose and Keith Ross"
  edition: "8th Edition"
  isbn: "N/A"
  link: "http://gaia.cs.umass.edu/kurose_ross"
  image: false
  isrequired: false
  freelyavailable: false  

objectives:
- objective: "To comprehend the design of a network protocol suitable for implementation"
- objective: "To select appropriate network protocols at each layer of abstraction"
- objective: "To write multithreaded code capable of multiplexing simultaneous socket I/O requests"

goals:
- goal: "To articulate network privacy concerns with a global context, and to identify practices and techniques to improve online privacy"
- goal: "To differentiate between various models of network security, including authentication, authorization, and non-repudiation"
- goal: "To identify and differentiate between approaches to fairness and quality-of-service on the Internet"

grade_breakdown:
- category: "Programming Assignments"
  weight: "20%"
- category: "Labs"
  weight: "35%"
- category: "Midterm Exam"
  weight: "15%"
- category: "Final Project"
  weight: "10%"
- category: "Class Participation and Quizzes"
  weight: "10%"
- category: "On-Time Submissions"
  weight: "10%"

letter_grades:
- letter: "A+"
  range: "96.9-100"
- letter: "A"
  range: "93-96.89"
- letter: "A-"
  range: "89.5-92.99"
- letter: "B+"
  range: "87-89.49"
- letter: "B"
  range: "83-86.99"
- letter: "B-"
  range: "79.5-82.99"
- letter: "C+"
  range: "77-79.49"
- letter: "C"
  range: "73-76.99"
- letter: "C-"
  range: "69.5-72.99"
- letter: "D+"
  range: "67-69.49"
- letter: "D"
  range: "63-66.99"
- letter: "D-"
  range: "59.5-62.99"
- letter: "F"
  range: "0-59.49"  

schedule:
- week: "0"
  date: "1"
  title: "Course Overview"
  link: "https://www.billmongan.com/Ursinus-CS475-Overview"
  deliverables:  
  - dtitle: "Programming Assignment: Warmup Handed Out"
    dlink: "./Assignments/Warmup"
    points: 10 
- week: "0"
  date: "2"
  title: "Sending Packets"  
  deliverables:
  - dtitle: "Participation: Pre-Assessment Handed Out"
    dlink: "./Assignments/Participation/PreAssessment"
    points: 10   
    submission_types: "written"        
  readings:
  - rtitle: "Dordal Ch. 1"
    rlink: false
  - rtitle: "Kurose and Ross: What is the Internet?"
    rlink: "https://youtu.be/74sEFYBBRAY"
  - rtitle: "Kurose and Ross: The Network Edge"
    rlink: "https://youtu.be/k8NmM-hImBU"  
  - rtitle: "Kurose and Ross: The Network Core"
    rlink: "https://youtu.be/f1nUcCdQJ8Y" 
  - rtitle: "Kurose and Ross: Network Performance"
    rlink: "https://youtu.be/hm1y4LsphQQ"     
- week: "1"
  date: "0"
  title: "Motivating Examples: nslookup, HTTP, Traceroute"
  link: "Activities/liascript-motivatingexample.md"
  liapage: true
  deliverables:
  - dtitle: "Lab: Wireshark Overview Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_Intro_v8.0.pdf"
    points: 10   
    submission_types: "written"        
  readings:
  - rtitle: "Jim Kurose: Wireshark Demo"
    rlink: "https://www.youtube.com/watch?v=PYoXowOCppc"
  - rtitle: "Jim Kurose: Traceroute Demo"
    rlink: "https://www.youtube.com/watch?v=wEWiYLb7pxg" 
  - rtitle: "Traceroute on a Map of the Earth"
    rlink: "https://www.youtube.com/watch?v=75yKT3OuE44"  
- week: "1"
  date: "1"
  title: "Networking: A Layered Approach"
  link: "Activities/liascript-layers.md"
  liapage: true
  deliverables:
  - dtitle: "Programming Assignment: Warmup Due"
    dlink: "./Assignments/Warmup"
    points: 10  
    rubricpath: "_pages/Assignments/asmt-warmup.md"
  readings:
  - rtitle: "Kurose and Ross: Protocol Layers"
    rlink: "https://youtu.be/IZ_PnVXtMeY"  
  - rtitle: "Kurose and Ross: Networks Under Attack"
    rlink: "https://youtu.be/yukwBqSwAkg"    
  - rtitle: "Kurose and Ross: History of Computer Networking"
    rlink: "https://youtu.be/l4q8iuqbuiQ"  
- week: "1"
  date: "2" 
  title: "Socket Programming"
  link: "Activities/liascript-socket.md"
  liapage: true
  readings:
  - rtitle: "Redbook Ch. 11"
    rlink: false  
  - rtitle: "Kurose and Ross: Socket Programming"
    rlink: "https://youtu.be/_iHMMo7SDfQ"   
  deliverables:
  - dtitle: "Participation: Pre-Assessment Due"
    dlink: "./Assignments/Participation/PreAssessment"
    points: 10 
    submission_types: "written"   
    rubricpath: "_pages/Assignments/Participation/participation-preassessment.md"
- week: "2"
  date: "0" 
  title: "Socket Programming"  
- week: "2"
  date: "1" 
  title: "Multithreaded Socket Programming" 
  deliverables: 
  - dtitle: "Programming Assignment: Mini Crypto Handed Out"
    dlink: "./Assignments/MiniCrypto"
    points: 100    
    rubricpath: "_pages/Assignments/asmt-minicrypto.md"  
- week: "2"
  date: "2" 
  title: "Multithreaded Socket Programming"   
- week: "3"
  date: "0"
  title: "The Physical Layer: Considerations"
  link: "Activities/liascript-physical.md"
  liapage: true
  readings:
  - rtitle: "Dordal Ch. 2"
    rlink: false 
  - rtitle: "Eater: Sending Digital Information over a Wire"
    rlink: "https://www.youtube.com/watch?v=XaGXPObx2Gs&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=1"  
- week: "3"
  date: "1"
  title: "TDMA with CSMA and ALOHA"  
  deliverables:
  - dtitle: "Lab: HTTP with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v8.0.pdf"     
    points: 10 
    submission_types: "written"        
  - dtitle: "Programming Assignment: Mini Crypto First Draft Due"
    dlink: "./Assignments/MiniCrypto"
    points: 12
    rubricpath: "_pages/Assignments/asmt-minicrypto.md"
    rubricsection: first_draft
  readings:
  - rtitle: "Transoceanic Cable Video"
    rlink: "https://www.youtube.com/watch?v=T96P2d2UVsQ"  
- week: "3"
  date: "2"
  title: "CSMA and ALOHA" 
  deliverables:
  - dtitle: "Lab: Wireshark Overview Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_Intro_v8.0.pdf"  
    points: 10    
    submission_types: "written"  
  readings:
  - rtitle: "Eater: Intro to Fiber Optics and Encoding"
    rlink: "https://www.youtube.com/watch?v=lUo45NqPyq8&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=2"   
- week: "4"
  date: "0"
  title: "Ethernet"  
  readings:
  - rtitle: "The RFC Video"
    rlink: "https://www.youtube.com/watch?v=8IXLpoN8Xj0"
  deliverables:
  - dtitle: "Programming Assignment: RFC Handed Out"  
    dlink: "Assignments/RFC"
    points: 100 
    submission_types: "written"        
    rubricpath: "_pages/Assignments/asmt-rfc.md"
- week: "4"
  date: "1"
  title: "Wi-Fi with FDMA and CDMA Wireless Protocols"
  readings:
  - rtitle: "Dordal Ch. 4"
    rlink: false  
  - rtitle: "Eater: Clock Synchronization and Manchester Encoding"
    rlink: "https://www.youtube.com/watch?v=8BhjXqw9MqI&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=3"      
  deliverables: 
  - dtitle: "Lab: HTTP with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_HTTP_v8.0.pdf"   
    points: 10
  - dtitle: "Programming Assignment: Mini Crypto Due"
    dlink: "./Assignments/MiniCrypto"
    points: 100   
    rubricpath: "_pages/Assignments/asmt-minicrypto.md"
- week: "4"
  date: "2"
  title: "The Link Layer" 
  link: "Activities/liascript-link.md"
  liapage: true
  deliverables:
  - dtitle: "Lab: Ethernet with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_Ethernet_ARP_v8.0.pdf"     
    points: 10   
  readings:
  - rtitle: "Dordal Ch. 5"
    rlink: false  
  - rtitle: "Eater: Analyzing Actual Ethernet Encoding"
    rlink: "https://www.youtube.com/watch?v=i8CmibhvZ0c&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=4" 
  - rtitle: "Eater: The Importance of Framing"
    rlink: "https://www.youtube.com/watch?v=xrVN9jKjIKQ&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=5"      
- week: "5"
  date: "0"
  title: "Switching" 
  readings:
  - rtitle: "Dordal Ch. 6"
    rlink: false  
  - rtitle: "Kurose and Ross: The Link Layer"
    rlink: "https://youtu.be/lMGWJZLTulY"
  - rtitle: "Kurose and Ross: Error Detection"
    rlink: "https://youtu.be/x-rQ3RiI7I0"      
- week: "5"
  date: "1"
  title: "From Bits to Packets" 
  readings:
  - rtitle: "Dordal Ch. 7"
    rlink: false    
  - rtitle: "Kurose and Ross: Multiple Access"
    rlink: "https://youtu.be/X2cLpzFRMT4"
  - rtitle: "Eater: Frame Formats"
    rlink: "https://www.youtube.com/watch?v=1XrRT0CmzYw&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=6"     
  - rtitle: "Eater: Lower Layers of the OSI Model"
    rlink: "https://www.youtube.com/watch?v=MGAaTqFct_I&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=7"       
  deliverables:
  - dtitle: "Lab: Ethernet with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_Ethernet_ARP_v8.0.pdf"   
    points: 10
    submission_types: "written"        
  - dtitle: "Lab: Wi-Fi with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_802.11_v8.0.pdf"   
    points: 10    
    submission_types: "written"     
  - dtitle: "Midterm Exam: Midterm Handed Out"
    dlink: false
    points: 100  
    submission_types: "written"        
- week: "5"
  date: "2"
  title: "The Network Layer and IPv4"  
  link: "Activities/liascript-network.md"
  liapage: true
  readings:
  - rtitle: "Dordal Ch. 9"
    rlink: false  
  - rtitle: "Kurose and Ross: The Network Layer Data Plane"
    rlink: "https://youtu.be/olbr3WZwrdU"  
  - rtitle: "Kurose and Ross: The Internet Protocol"
    rlink: "https://youtu.be/sdIpLuIR1ZY"   
  - rtitle: "Kurose and Ross: The Internet Protocol Part 2"
    rlink: "https://youtu.be/H9DivCEFuUg"
  - rtitle: "Eater: The Internet Protocol"
    rlink: "https://www.youtube.com/watch?v=rPoalUa4m8E&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=8"       
- week: "6"
  date: "0"
  title: "IPv4 Addressing and Subnets"  
  readings:
  - rtitle: "Kurose and Ross: Generalized Forwarding"
    rlink: "https://youtu.be/HIPVDxTrHqI"       
  - rtitle: "Kurose and Ross: Middleboxes"
    rlink: "https://youtu.be/kKZlPeyef0k" 
  deliverables:
  - dtitle: "Programming Assignment: RFC Due"  
    dlink: "Assignments/RFC"
    points: 100   
    submission_types: "written"  
    rubricpath: "_pages/Assignments/asmt-rfc.md"
  - dtitle: "Programming Assignment: FSM Handed Out"  
    dlink: "Assignments/FSM"
    points: 100    
    rubricpath: "_pages/Assignments/asmt-fsm.md"
- week: "6"
  date: "1"
  title: "IPv4 Addressing and Subnets" 
  deliverables:
  - dtitle: "Lab: Wi-Fi with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_802.11_v8.0.pdf"  
    points: 10
    submission_types: "written"        
  - dtitle: "Lab: IP with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_IP_v8.0.pdf"      
    points: 10
    submission_types: "written"    
  - dtitle: "Midterm Exam: Midterm Due"
    dlink: false
    points: 100    
    submission_types: "written"      
- week: "6"
  date: "2"
  title: "IP Multiplexing with NAT"            
- week: "8"
  date: "0"
  title: "Outside Address Lookups with DNS" 
  deliverables:    
  - dtitle: "Lab: IP with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_IP_v8.0.pdf"     
    points: 10
    submission_types: "written"        
  - dtitle: "Lab: NAT with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_NAT_v8.0.pdf"      
    points: 10
    submission_types: "written"        
  - dtitle: "Programming Assignment: FSM First Draft Due"
    dlink: "Assignments/FSM"
    points: 12
    rubricpath: "_pages/Assignments/asmt-fsm.md"
    rubricsection: first_draft
  readings:
  - rtitle: "Dordal Ch. 10"
    rlink: false   
  - rtitle: "Redbook Ch. 12"
    rlink: false      
  - rtitle: "Kurose and Ross: DNS"
    rlink: "https://youtu.be/6lRcMh5Yphg"    
- week: "8"
  date: "1"
  title: "Inside Address Lookups with ARP" 
  deliverables:
  - dtitle: "Participation: First Self-Assessment Handed Out"
    dlink: "./Assignments/Participation/SelfAssessment"
    points: 10 
    submission_types: "written" 
  readings:
  - rtitle: "Eater: ARP"
    rlink: "https://www.youtube.com/watch?v=xNbdeyEI-nE&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=10"   
- week: "8"
  date: "2"
  title: "Dynamic Configuration with DHCP"
  deliverables:
  - dtitle: "Lab: NAT with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_NAT_v8.0.pdf"  
    points: 10    
    submission_types: "written"        
  - dtitle: "Lab: DHCP with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_DHCP_v8.0.pdf"    
    points: 10
    submission_types: "written"        
- week: "9"
  date: "0"
  title: "ICMP and Ping" 
  readings:
  - rtitle: "Kurose and Ross: ICMP"
    rlink: "https://youtu.be/EHV0Q0R--Ns"
  - rtitle: "Eater: Looking at ARP and Ping Packets"
    rlink: "https://www.youtube.com/watch?v=aamG4-tH_m8&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=9"     
  deliverables:
  - dtitle: "Programming Assignment: FSM Due"  
    dlink: "Assignments/FSM"
    points: 100   
    rubricpath: "_pages/Assignments/asmt-fsm.md"
  - dtitle: "Programming Assignment: Traceroute Handed Out"
    dlink: "./Assignments/Traceroute"  
    rubricpath: "_pages/Assignments/asmt-traceroute.md"
- week: "9"
  date: "1"
  title: "IPv6"  
  deliverables:
    - dtitle: "Participation: First Self-Assessment Due"
      dlink: "./Assignments/Participation/SelfAssessment"
      points: 10   
      submission_types: "written"        
      rubricpath: "_pages/Assignments/Participation/participation-selfassessment.md"
  readings:
  - rtitle: "Dordal Ch. 11"
    rlink: false   
- week: "9"
  date: "2"
  title: "VPN and Tunneling" 
  deliverables:
  - dtitle: "Lab: DHCP with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_DHCP_v8.0.pdf" 
    points: 10
    submission_types: "written"        
  - dtitle: "Lab: ICMP with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_ICMP_v8.0.pdf"     
    points: 10
    submission_types: "written"        
- week: "10"
  date: "0"
  title: "Routing" 
  link: "Activities/liascript-routing.md"
  liapage: true
  deliverables:
  - dtitle: "Programming Assignment: Traceroute First Draft Due"
    dlink: "./Assignments/Traceroute"
    points: 12
    rubricpath: "_pages/Assignments/asmt-traceroute.md"
    rubricsection: first_draft
  readings:
  - rtitle: "Dordal Ch. 13"
    rlink: false 
  - rtitle: "Kurose and Ross: The Network Layer Control Plane"
    rlink: "https://youtu.be/Aeb80Q_mJp4"     
  - rtitle: "Kurose and Ross: Routing Algorithms"
    rlink: "https://youtu.be/bdh2kfgxVuw"        
  - rtitle: "Kurose and Ross: What's Inside a Router? Part 1"
    rlink: "https://youtu.be/NfHR94JAO-s"   
  - rtitle: "Kurose and Ross: What's Inside a Router? Part 2"
    rlink: "https://youtu.be/zfzzz9KQOog"     
- week: "10"
  date: "1"
  title: "Distance Vector Algorithms"
  readings:
  - rtitle: "Kurose and Ross: Intra-AS Routing"
    rlink: "https://youtu.be/iUQmn3nNjaI" 
  - rtitle: "Eater: Hop by Hop Routing"
    rlink: "https://www.youtube.com/watch?v=VWJ8GmYnjTs&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=11"      
- week: "10"
  date: "2"
  title: "Hierarchical Routing"  
  deliverables:
  - dtitle: "Lab: ICMP with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_ICMP_v8.0.pdf" 
    points: 10
    submission_types: "written"            
  readings:
  - rtitle: "Dordal Ch. 14"
    rlink: false   
- week: "11"
  date: "0"
  title: "Routing at Scale: BGP"
  readings:
  - rtitle: "Dordal Ch. 15"
    rlink: false   
  - rtitle: "Kurose and Ross: BGP"
    rlink: "https://youtu.be/2rV4tJkP-CQ"   
  deliverables:
  - dtitle: "Programming Assignment: Traceroute Due"
    dlink: "./Assignments/Traceroute"   
    points: 100
    rubricpath: "_pages/Assignments/asmt-traceroute.md"
  - dtitle: "Programming Assignment: HTTP Client Handed Out"
    dlink: "Assignments/HTTPClient"
    points: 100
    rubricpath: "_pages/Assignments/asmt-http.md"
- week: "11"
  date: "1"
  title: "The Transport Layer: Considerations"
  link: "Activities/liascript-transport.md"
  liapage: true
  readings:
  - rtitle: "Dordal Ch. 16"
    rlink: false   
  - rtitle: "Kurose and Ross: Transport-Layer Services"
    rlink: "https://youtu.be/lAvhH0XJLNE"      
  - rtitle: "Kurose and Ross: Multiplexing"
    rlink: "https://youtu.be/CekW6ipRrGA"        
- week: "11"
  date: "2"
  title: "Basic Transport Services with UDP"
  readings:
  - rtitle: "Kurose and Ross: UDP"
    rlink: "https://youtu.be/VjBDgcNno-Q"    
  deliverables:
  - dtitle: "Lab: UDP with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_UDP_v8.0.pdf" 
    points: 10  
    submission_types: "written"       
- week: "12"
  date: "0"
  title: "Coordinating Transport Services with TCP" 
  deliverables:
  - dtitle: "Programming Assignment: HTTP Client First Draft Due"
    dlink: "Assignments/HTTPClient"
    points: 12
    rubricpath: "_pages/Assignments/asmt-http.md"
    rubricsection: first_draft
  readings:
  - rtitle: "Dordal Ch. 17"
    rlink: false  
  - rtitle: "Kurose and Ross: Reliable Data Transfer 1"
    rlink: "https://youtu.be/nyUHUtmxWg0"      
  - rtitle: "Kurose and Ross: Reliable Data Transfer 2"
    rlink: "https://youtu.be/vxgH6r-II2Q"          
- week: "12"
  date: "1"
  title: "TCP" 
  readings:
  - rtitle: "Kurose and Ross: TCP 1"
    rlink: "https://youtu.be/UYJP-6mhF6E"      
  - rtitle: "Kurose and Ross: TCP 2"
    rlink: "https://youtu.be/E4I6t0mI_is"   
- week: "12"
  date: "2"
  title: "TCP Sliding Window Protocols"   
  readings:
  - rtitle: "Dordal Ch. 8"
    rlink: false 
  - rtitle: "Eater: TCP"
    rlink: "https://www.youtube.com/watch?v=4IMc3CaMhyY&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=12"
  - rtitle: "Eater: TCP Connection Walkthrough"
    rlink: "https://www.youtube.com/watch?v=F27PLin3TV0&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=13"      
  deliverables:
  - dtitle: "Lab: UDP with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_UDP_v8.0.pdf" 
    points: 10
    submission_types: "written"        
  - dtitle: "Lab: TCP with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_TCP_v8.0.pdf"     
    points: 10
    submission_types: "written"    
  - dtitle: "Programming Assignment: TFTP Handed Out"  
    dlink: "Assignments/TFTP"
    points: 100    
    rubricpath: "_pages/Assignments/asmt-tftp.md"    
- week: "13"
  date: "0"
  title: "Congestion Management with TCP"  
  deliverables: 
  - dtitle: "Programming Assignment: HTTP Client Due"
    dlink: "Assignments/HTTPClient"
    points: 100 
    rubricpath: "_pages/Assignments/asmt-http.md"
  - dtitle: "Participation: Second Self-Assessment Handed Out"
    dlink: "./Assignments/Participation/SelfAssessment"
    points: 10 
    submission_types: "written"     
  readings:
  - rtitle: "Dordal Ch. 18"
    rlink: false  
  - rtitle: "Kurose and Ross: Congestion Control Principles"
    rlink: "https://youtu.be/Fm92xvIp6JY"       
  - rtitle: "Kurose and Ross: TCP Congestion Control"
    rlink: "https://youtu.be/cIHiSR4j3g4"    
  - rtitle: "Kurose and Ross: Evolution of Transport Layer Functionality"
    rlink: "https://youtu.be/oRUIEmpzk0Y" 
  - rtitle: "Kurose and Ross: Transport Layer Summary"
    rlink: "https://youtu.be/XPPsub35eNY"      
- week: "13"
  date: "1"
  title: "Application Layer Protocols"  
  link: "Activities/liascript-application.md"
  liapage: true
  deliverables:
  - dtitle: "Final Project: Project and Presentation Handed Out"
    dlink: "Projects/Final"  
    points: 100  
    rubricpath: "_pages/Projects/proj-final.md"
  readings:
  - rtitle: "Redbook Ch. 16"
    rlink: false
  - rtitle: "Kurose and Ross: Network Applications"
    rlink: "https://youtu.be/abeupgK5z48"  
  - rtitle: "Kurose and Ross: The Web and HTTP"
    rlink: "https://youtu.be/S9GEPaQ1lFs"   
  - rtitle: "Kurose and Ross: The Web and HTTP Part 2"
    rlink: "https://youtu.be/4M39gEPWPYs"     
- week: "13"
  date: "2"
  title: "HTTP and SMTP"  
  link: "https://www.billmongan.com/Ursinus-WebMobile-HTTP"
  deliverables:
  - dtitle: "Lab: TCP with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_TCP_v8.0.pdf"
    points: 10
    submission_types: "written"        
  - dtitle: "Lab: DNS with Wireshark Handed Out"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_DNS_v8.0.pdf"     
    points: 10      
    submission_types: "written"       
  - dtitle: "Programming Assignment: TFTP First Draft Due"
    dlink: "Assignments/TFTP"
    points: 12
    rubricpath: "_pages/Assignments/asmt-tftp.md"
    rubricsection: first_draft
  readings:
  - rtitle: "Kurose and Ross: Video Streaming and Content Distribution"
    rlink: "https://youtu.be/ak5bbb-xHLI"
  - rtitle: "Eater: Service Outages"
    rlink: "https://www.youtube.com/watch?v=-wMU8vmfaYo&list=PLowKtXNTBypH19whXTVoG3oKSuOcw_XeW&index=14"
  - rtitle: "Redbook Ch. 15"
    rlink: false  
  - rtitle: "Kurose and Ross: Email"
    rlink: "https://youtu.be/D3GMrOMR2dk"
  - rtitle: "Why Files Become Bigger in Emails (Encoding) from Computerphile"
    rlink: "https://www.youtube.com/watch?v=zV-fR7xA4Hc"       
- week: "14"
  date: "0"
  title: "Security and Privacy"
  link: "Activities/liascript-securityprivacy.md"
  liapage: true
  readings:
  - rtitle: "Redbook Ch. 22"
    rlink: false  
- week: "14"
  date: "1"
  title: "Security and Privacy"
  deliverables:
    - dtitle: "Lab: DNS with Wireshark Due"
      dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_DNS_v8.0.pdf"  
      points: 10     
      submission_types: "written"            
    - dtitle: "Final Project: Project and Presentation First Draft Due"
      dlink: "Projects/Final"
      points: 12
      rubricpath: "_pages/Projects/proj-final.md"
      rubricsection: first_draft
- week: "14"
  date: "2"
  title: "Security and Privacy with Public Key Cryptosystems"
  deliverables:   
    - dtitle: "Programming Assignment: TFTP Due"  
      dlink: "Assignments/TFTP"
      points: 100   
      rubricpath: "_pages/Assignments/asmt-tftp.md"
    - dtitle: "Lab: SSL with Wireshark Handed Out"
      dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_SSL_v8.0.pdf"     
      points: 10
      submission_types: "written"
- week: "15"
  date: "0"
  title: "Review"      
  deliverables:
    - dtitle: "Participation: Second Self-Assessment Due"
      dlink: "./Assignments/Participation/SelfAssessment"
      points: 10   
      submission_types: "written"        
      rubricpath: "_pages/Assignments/Participation/participation-selfassessment.md"
- week: "15"
  date: "1"
  title: "Review"
  deliverables:
  - dtitle: "Final Project: Project and Presentation Due"
    dlink: "Projects/Final"
    points: 100
    rubricpath: "_pages/Projects/proj-final.md"
  - dtitle: "Lab: SSL with Wireshark Due"
    dlink: "http://www-net.cs.umass.edu/wireshark-labs/Wireshark_SSL_v8.0.pdf" 
    points: 10   
    submission_types: "written"  
    
university:
  semester: "Spring"
  academicyear: "2022-23"
  fall:
  - kname: "Add Deadline"
    kdate: "2022/09/10"
    kdisplay: true
  - kname: "Drop with a W Deadline"
    kdate: "2022/10/27"
    kdisplay: true  
  - kname: "Mid Semester Grades Posted"
    kdate: "2022/10/15"
    kdisplay: false
  - kname: "Reading Day"
    kdate: "2022/12/11"
    kdisplay: true
  - kname: "Finals Week Begins"
    kdate: "2022/12/13"
    kdisplay: false
  - kname: "Finals Week Ends"
    kdate: "2022/12/18"
    kdisplay: false
  spring:
  - kname: "Add Deadline"
    kdate: "2023/01/31"
    kdisplay: true
  - kname: "Drop with a W Deadline"
    kdate: "2023/03/22"
    kdisplay: true
  - kname: "Mid Semester Grades Posted"
    kdate: "2023/03/03"
    kdisplay: false
  - kname: "CoSA"
    kdate: "2023/04/19"
    kdisplay: true  
  - kname: "Reading Day"
    kdate: "2023/05/04"
    kdisplay: false    
  - kname: "Baccalaureate"
    kdate: "2023/05/12"
    kdisplay: false
  - kname: "Commencement"
    kdate: "2023/05/13"
    kdisplay: false
  - kname: "Finals Week Begins"
    kdate: "2023/05/05"
    kdisplay: false
  - kname: "Finals Week Ends"
    kdate: "2023/05/11"
    kdisplay: false    
  fallholidays:
  - date: "2022/10/17"
  - date: "2022/10/18"
  - date: "2022/11/24"
  - date: "2022/11/25"
  - date: "2022/11/26" 
  springholidays:
  - date: "2023/01/16"  
  - date: "2023/01/17"
  - date: "2023/03/06"  
  - date: "2023/03/07"
  - date: "2023/03/08" 
  - date: "2023/03/09"
  - date: "2023/03/10"   
  
---

## Overview

Moving one bit from your computer to another across the Internet takes [more steps than you might expect](https://www.youtube.com/watch?v=9BGWrLiT9qs). The bit needs an address and a path. It can be corrupted by noise on the way, or lost when a router is too busy to forward it. The sender needs a way to find out whether it arrived intact, and to find faster paths when they appear. Then both sides must agree on what the bits mean (an e-mail, a webpage, a shopping cart) and must be able to confirm who they are talking to, privately and securely.

We tame this complexity with a layered model. Each layer solves one of these problems and talks only to the layers next to it. We study the layers one at a time, from the wire up to security, and you will build protocols at several of them.

## Homework

### Labs

Each week has a lab where you practice the new ideas with classmates, in a safe and [collaborative](#collaboration) setting. The tasks warm you up for the larger assignments. Labs are graded from 0 to 2, and you can refine a lab until the Friday of that week. The Lab T.A.s listed above can help.

### Assignments

Most of your grade comes from individual programming assignments, so start early. The [collaboration and sharing rules](#collaboration) differ a little for labs and assignments.

## Classroom Participation

### Group Work \[[^1]\]

Most days have at least one follow-up problem on the material we just saw. Work in groups of two and write some code to answer it. When your group thinks it has the answer, raise your hand. Other groups keep working while I check yours. If you are right, your group presents the answer to the class. If not, you keep trying.

You can also earn participation by:

- Helping another student learn a topic during office hours.
- Answering a call for participation in class.
- Posting a particularly helpful or insightful message on Microsoft Teams.
- Finding a mistake in the book or in an assigned homework or lab.

### Class Participation and Classroom Etiquette \[[^1]\]

- Be attentive during class. Some exercises involve coding, but class time is for learning computer science, so please use technology for that. Think of this as a safe space away from social media.
- Be courteous. You can bring food and drink if it is not distracting, but clean up after yourself. Our janitorial staff deserves our respect and help.
- In-class exercises and low-stakes activities happen individually and in groups. Some are synchronous (in-class activities, pair programming) and some are asynchronous (pre-lab exercises, peer code reviews, book surveys). They are graded on participation, all with equal weight, and together form your participation score.
- If a class session is remote, I will record it for students who cannot attend or want to review. Turn your video on if you can, and leave it off if you need to; if that becomes necessary for long, please see me. Keep your microphone muted to avoid background noise, and unmute whenever you want to speak. You can use the chat instead of, or along with, audio and video. In person or remote, all I ask is that you engage as best you can. The material is challenging but fun, and we are learning it together.

[^1]: This introduction is adapted from Dr. Tralie's CS173 [Course Syllabus](http://www.ctralie.com/Teaching/CS173_S2020/index.html).
