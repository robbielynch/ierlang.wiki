This section will delve into the architecture IPython and the IErlang kernel and attempt to discuss how they communicate to one another.

##IPython Communication Architecture
A big part of implementing a language kernel for [IPython](http://ipython.org) is dealing with IPython’s communication protocols. [IPython](http://ipython.org) is split into three components. 

* The frontend (Notebook/Console)
* The backend (Language Kernel)
* The messaging library ( [ZeroMQ](http://zeromq.org) )

####Diagram

<img src="http://i.imgur.com/iRrJoVw.png" title="Hosted by imgur.com" align="center"/>


##Frontend
IPython is designed for a very flexible configuration. Not only do the frontend and language kernel communicate entirely asynchronously, but the design allows for multiple frontends talking to the same kernel.

The frontend is responsible for sending requests to the kernel. An example of some of the requests would be:

* **kernel_info_request** - The frontend requests information about the language kernel e.g. language
* **execute_request** - The frontend sends code to be executed to the backend.
* **complete_request** - The frontend requests for some code completion options.

Of course, if the frontend requests something, it expects a reply. The kernel must reply with the correct message in order for everything to function correctly. An example of some messages that the kernel sends to IPython:

* **execute_reply** - The kernel has executed the code and returns whether the execution was successful or not.
* **status** - Lets the frontend know the status of the kernel e.g. busy, starting or idle
* **kernel_info_reply** - Contains information about the language kernel.


##ZeroMQ
IPython communicates with its kernel backends using the [ZeroMQ](http://zeromq.org) networking and concurrency library. There are bindings for most programming languages. The name of the library for IErlang is [erlzmq2](https://github.com/zeromq/erlzmq2).

ZeroMQ allows you to establish generalized sockets for communication. Although the word *socket* usually connotes networking, ZeroMQ sockets are slightly more general and are used as a communication and concurrency primitive. When creating the socket, it can be declared as a TCP, UDP, or even in-process socket which does not do any networking.

In addition to the method of transportation (TCP, UDP, IPC, and so on), each socket has a type which indicates how the socket communicates and what type of sockets it can communicate with. Although ZeroMQ defines a number of socket types in order to support very distributed and fault tolerant applications, the ones IErlang is interested in are as follows:

* **REP:** The only thing this socket does is receive requests and then reply to them.
* **REQ:** This socket is the opposite of REP - it sends requests and reads replies to them.
* **PUB:** This socket broadcasts (publishes) information to anyone who is listening.
* **SUB:** This socket subscribes to a PUB socket and listens to all its broadcasts.
* **ROUTER:** This socket can be used as a multi-user REP socket. It can receive requests from many other sockets and reply to all of them. ROUTER sockets store the identity of the source of the message before sending the message to the application, and the application receives messages from all origins. When replying to a message, the ROUTER socket will send the reply to the origin of the request.
* **DEALER:** This socket allows round-robin communication between sets of sockets. If a message is sent to a DEALER, the DEALER will send to all connected peers. This allows sets of sockets to communicate without explicit knowledge of all the sockets in the set.


###Kernel Sockets
Although ZeroMQ is capable of much more, we are interested only in the sockets that we'll need for communicating with the IPython frontend. The backend should have the following ZeroMQ sockets:

* **[Heartbeat](https://github.com/robbielynch/ierlang/blob/master/src/heartbeat_server.erl):** This is a REP socket which simply echoes anything its given. IPython uses this to check up on the kernel - if the heartbeat port does not respond within a few seconds, IPython assumes the kernel is dead and restarts it (or exits with an error).
* **[Shell](https://github.com/robbielynch/ierlang/blob/master/src/shell_server.erl) AND [Control](https://github.com/robbielynch/ierlang/blob/master/src/control_server.erl):** These two ROUTER sockets are what IPython uses to query the language backend. Requests for code evaluation, object inspection, and so on are sent through these sockets, and each request must have a corresponding reply.
* **Stdin:** This ROUTER socket is a socket which the language backend can use to query the frontend for input. For instance, in Python, when raw_input() is used, the Python language backend requests input from the frontend.
* **IOPub:** This PUB socket is used to publish all code output. When a block of code finishes (or partially finishes) running, messages are sent to all subscribed frontends via this socket, so they can display the output. All output is sent via this mechanism - the reply messages on the Shell messages are very simple and only indicate success and failure.


