# Webmachine/Mochiweb
# Data store
## Elasticsearch
A "flexible and powerful open source, distributed real-time
search and analytics engine for the cloud" - http://www.elasticsearch.org/


## Entities
The entities that exist within our system. Each of these entities is a special type of Elasticsearch document.
###  Users
### Resources

**Fields currently in a resource:**   
* user_id
* name
* tags
* description
* type
* manufacturer
* streams
* uri
* polling_freq
* creation_date

### Streams
A stream is a representation of a stream of data. A stream has meta-data associated with it. The actual data is saved as individual datapoints.

**Fields currently in a stream:**      
* resource_id                 
* name
* tags
* description
* private
* type
* accuracy
* min_val
* max_val
* quality
* active
* user_ranking
* subscribers
* last_updated
* creation_date
* history_size
* location

### Virtual Streams

**Fields currently in a virtual stream:**
* name
* description
* tags
* group
* private
* history_size
* last_updated
* creation_date
* function

### Datapoints

**Fields currently in a datapoint:**
* timestamp
* value
* stream_id

### Groups

# Polling system
# Publisher/Subscriber system
## RabbitMQ