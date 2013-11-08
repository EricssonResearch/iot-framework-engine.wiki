# Life Cycle of a Data Point
## Terminology
* **Publishing** - Meaning that the value gets sent into RabbitMQ.  
* **Subscribing** - Meaning that we are listening for published values to RabbitMQ.  
* **Consumer** - Someone/Something that is subscribing.
* **Publisher** - Someone/Something that is publishing.

## Introduction
There are two ways that a data point can enter the system and these are via the API and via the polling system. There are differences on how a data point is handled when it first arrives but later they are handled the same way.  
Here we will explain these differences at arrival and then get to the common and lastly how we calculate predictions using R.    
1. [**Polling system**](Life-Cycle-of-a-Data-Point#polling-system)  
2. [**Post via the RESTful API**](Life-Cycle-of-a-Data-Point#post-via-the-restful-api)  
3. [**Common**](Life-Cycle-of-a-Data-Point#common)  
4. [**Predictions with R**](Life-Cycle-of-a-Data-Point#predictions-with-r)


## Polling system
When polling we are polling resources and we get a blob of data in some kind of format, this then need to be parsed so that the requested data can be extracted. The relevant data should then be distributed to the resource's streams which in turn would store the data point in Elastic Search and publish it into RabbitMQ for any clients or virtual streams to subscribe to.    
For now we don't have a polling system, but we have a test process that generate data at a specified interval (once per second). This test process generate only one value, i.e one resource having one stream.  
The test process publish a data point into an exchange for a resource which have one or several streams processes subscribing to it. Once a stream process receives the data point it stores it in Elastic Search and publish it on its own exchange for clients or virtual streams to subscribe to.  
Continue to read more in [common](Life-Cycle-of-a-Data-Point#common).


## Post via the RESTful API
When posting a data point via the RESTful API we now do it by specifying which stream we are pushing to, this allows us to store the data point directly into Elastic Search and publish it directly to RabbitMQ. The data point have to be stored successfully in Elastic Search before we publish it.  
Continue to read more in [common](Life-Cycle-of-a-Data-Point#common).


## Common
Once the data point have been published for the stream it have also been stored in the data store in Elastic Search. History of data points for a stream could now be retrieved, including the latest value, and also clients and virtual streams could get the data point via their subscriptions.  
In RabbitMQ each client and virtual stream subscribing to a stream has its own queue for that stream. These queues are temporary and will be deleted when the consumer disconnect.  
If a virtual stream subscribe to the stream it will receive the data point and apply its function to it, store the calculated value in the data store in Elastic Search and publish it on its exchange which clients or other virtual streams might be subscribed to.


## Predictions with R
In the current system predictions are calculated when requested, they are not in real-time and as such does not need to be included in RabbitMQ. When prediction is requested on a stream the latest 50 values of that stream is collected and sent to R as a list, R will then calculate the prediction and return a list of 25 predicted values.