# OSI MODEL

***When I open my browser, and type "google.com" in my browser, it will immediately land on the google's home page. How???? What exactly is the journey of the data to and from our laptop to google server???***

Even beforethe request "google.com" initiates, two things happen **DNS Resolution and TCP Handshake**.

- Every internet provider will have a DNS(Domain network service, mapping for ip's and domain names.) When we hit "www.google.com", the DNS will translate to 8.8.8.9 .This is known as "DNS Resolution".
- Then comes "TCP Handshake". When we try to hit the google servers, do we know that the google servers are ready to accept your request? This can be confirmed using **3-way handshake**.
- Here my router/browser will send a synk(like a hi msg), to the google server, the google server send "synk-ack"(synk acknowledged). Then our router/browser will send "Acknowledged". That is why 3-way hanshake. There are also 2, 4 way handshakes. But the 3 way is popular.
- Now that step 1 and 2 are successful, the browser will initiate a https reques, because you have asked it(https://www.google.com).This happens in **Application layer (Layer-7)**
- The next step is "Data Encrytion" like if we have provided any parameters in ou url, it will get encrypted. This happens in **Presentation layer(Layer-6)**. This will happen because we are using https request.
- Next, the browser should create a session. This is to avoid frequesnt authentications and to maintain a history of our previous activity. This happens in **Session Layer(layer-5)**. 

***All these three layer's activities happen or taken care in the browser itself.***
- After the above, Data segmentation happens-why? Because the data has to be transferred in fraction of seconds. Here the data that we are sending will be segmented. Furthermore, the protocol like TCP or UDP will also be defined. Usually happens in **Transport layer(Layer-4)**.
  - How will be decided like which protocol to use TCP or UDP??? Basically, for HTTP/HTTPS **TCP** protocol is used- guaranteed delivery of data, req. handshake.
  - **UDP** is generally a type of protocol where there will be no guaranteed delivery, and doesn't requires a handshake. It is generally mean "Fire and Forget" protocol.
- After the protocol is decided, the next step is, as the data from the above is received , the segments will be attached with the source and destination IP address. These are called as "Packets". After this the router on checking the destination address, will decide, which path(shortest) path to take to reach the destination. These activities are done in **Network layer (Layer-3)**
- Before going to the next step, we need to know what is a **Network Switch**. This a physical port or like a plug point where we connect our ethernet cable or multiple computers. This is like a communication point for data transfer in the physical world(with wires and slots). So, when we receive the data packet, the packets are encapsulated with source MAC address and destination MAC address. Because the physical Switches will know only the real world MAC address not the arbitary IP address. These are called **Frames**. This entire process happens in **Data Link Layer(layer-2)**.
- In physical world, thw routers, computers are connected using optical cables. Thease cable understand electronic signals. So, the data frames are transferred into electronic signals. The transmissing happens very fast. That is in **Physical layer(Layer-1)**.

