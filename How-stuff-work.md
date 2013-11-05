# Webmachine/Mochiweb
# Data store
## Elasticsearch
A "flexible and powerful open source, distributed real-time
search and analytics engine for the cloud" - http://www.elasticsearch.org/
## Entities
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

### Groups

# Polling system
# Publisher/Subscriber system
## RabbitMQ