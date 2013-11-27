## Concepts  
The polling system is supposed to interact with external resources and fetch the data from outside world. Therefore, the actor model has been utilized in the current implementation. The whole polling system contains one polling supervisor, one polling monitor and several poller. The system is started when the engine starts, and when a new stream is created the associated poller will generated. The poller will periodically fetch the data, store the data into elasticsearch or push it to the pub/sub system.  

## Frameworks  
The system has been implemented using Erlang with gen_server and supervisor frameworks.  
* **gen_server**: gen_server framework could encapsulate some frequently used operations, i.e. asynchronized call and the handling of coming messages. More information about the gen_server could be found [here](http://www.erlang.org/doc/man/gen_server.html)  
* **supervisor**: supervisor framework is used to build a hierarchical process structure called a supervision tree. When one child process is terminated by accident, the supervisor could restart it automatically. On the other hand, supervisor could provide some shorthand ways to overview or operate on the supervision tree. More information could be found [here](http://www.erlang.org/doc/man/supervisor.html).  

## Code Structure  
The whole polling system contains the following program files:  
* **polling_system.erl**  
* **polling_monitor.erl**
* **poller.erl**  
* **parser.erl**
* **poll_help.erl**  

## Interfaces  