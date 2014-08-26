<a href="http://imgur.com/cfDITNH"><img src="http://i.imgur.com/cfDITNH.png" title="Hosted by imgur.com" /></a>

##Modules Explained

####ipython_kernel  (Blue)
This is main starting point for the entire language kernel. It is an escript file, which add a useful functionality that the “main” function of the escript is automatically called upon escript execution. 

* This is the file that IPython executes when it requests that the kernel boots up.
* Parses the json file passed to it from IPython.
* Starts the zmq_manager and passes the parsed JSON variables that contain all the IPython configuration information.

####zmq_manager (Red)
* Creates all the ZMQ sockets - heartbeat, shell, IOPub, Control and Stdin.
* Binds the sockets to the port numbers passed by the kernel.
* Starts the heartbeat server
* Starts the shell server
* Starts the control server

####heartbeat_server (Yellow)
* Keeps the kernel alive
* Listens to ping messages from IPython
* Replies to IPython with a ping message

####shell_server AND control_server (Yellow)
* Listens to IPython for requests
 * code execution requests, kernel info requests, code completion requests, etc.
* Acts upon those requests
* Responds to the requests

####message_parser, message_builder AND message_sender (Purple)
Responsible for dealing with the:
* Creation of IPython messages
* Parsing of IPython messages
* Sending of IPython messages over ZMQ (erlzmq2)

####erlzmq2 (Deep Red)
This is the ZMQ bindings for erlang. It allows IErlang to create, connect to and bind to ZMQ sockets on the users machine.

####code_manager (Cyan)
Responsible for:
* Parsing erlang code and determining whether it is a module or an erlang expression.
* Saving and compiling modules
* Execution erlang expressions.

####mochijson2 AND mochinum (Green)
Erlang libraries for encoding and decoding JSON.

####uuid (Orange)
Erlang library for generating UUIDs.






