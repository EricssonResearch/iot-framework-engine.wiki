1. [Concepts](Pub-Sub-System#concepts)
2. [Overview](Pub-Sub-System#overview)
3. [Program Structure](Pub-Sub-System#program-structure)
4. [Clients](Pub-Sub-System#clients)
5. [RabbitMQ](Pub-Sub-Systemsrabbitmq)


##Concepts
[Top](Pub-Sub-System)  
* **Streams.** A stream is a flow of data. A user can subscribe to a stream.
* **Virtual Streams.** A virtual stream subscribes to a one or several streams/virtual streams and process incoming data according to a defined function, which could be a prediction or some other aggregation of data. A user can subscribe to a virtual stream.
* **Prediction.** Currently, the predictions are calculated using R.
* **Data points.** A data point is a data value for a stream. When the system receives a data point from a external resources in Json format, the system parse it and transform it to a data point. A data point contains three attributes: Stream id, Time stamp and Value.


## Overview
[Top](Pub-Sub-Systems)  
When a new datapoint arrives for a stream, it is published in the pub/sub system and distributed to all clients who have subscribed to the stream. This system also supports the dynamic visualization and prediction. RabbitMQ has been utilized to implement the back-end messaging. NodeJS and socket.io are used to interact withe web pages. On the other hand, NodeJS and socket.io could be replaced by STOMP and socketJS. but according to related testing, the combination of NodeJS and socket.io is more efficient.


##Program Structure
[Top](Pub-Sub-Systems)  
* virtualStreamProcess.erl  The implementation of the virtual stream, it may contain the prediction functionality and its local data store in the future. Also the virtual stream may do some data processing in the final product.
* resourceProcessMock.erl  Rightnow, this file is only base for the comming pollers and parsers, this is a process which generate some random data and push them into the pub/sub system so we could test our code. It is a data generating process.
* streamProcess.erl  The implementation of the stream process, each stream process is associated with one stream.
* datapoints_resource.erl


##Clients
[Top](Pub-Sub-Systems)  
* web pages  Pub/Sub system could push data to webpages which enable dynamic visualization and prediction.
* sessions  When user close the web pages, he or she may be still connected to our system, so in this sense, our system will still need to push the data to the user`s session.
* users  One stream may have some certain trigger, when 'special' data comes, the user need to be notified. We suppose to implement this functionality via sending email.


##RabbitMQ
[Top](Pub-Sub-Systems)  
RabbitMQ is a message broker and provides robust messaging for many successful commercial websites, including Twitter. It could run on majority of operating systems and is quite easy to use. RabbitMQ has offerd client`s libraries for many mainstream programming languages, including Erlang which we are using in this project. RabbitMQ is AMQP based protocol and the following are essential concepts:
* Queues Queues are used to cahce incoming messages and the clients could fetch messages from the queue.
* Exchange Exchange is used to distribute messages according to their topics or the queue message subscribe to. One exchange for one publisher.
* Publisher/Subscriber  the publishers could be stream processes and the subscribers could be webpages or sessions or users.

If you would like to know more about RabbitMQ, please visit its [official website](http://www.rabbitmq.com/).