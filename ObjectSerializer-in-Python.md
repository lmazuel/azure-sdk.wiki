Python side of https://github.com/Azure/azure-sdk/issues/1578


## The Basics

We'd like to add an ObjectSerializer to `azure-core` that could support Avro and JSON at least

* Service team responsible for the client library: ADP Python team
* ApiView: To finish
* Contact: @lmazuel 

## About this client library

* Name of the client library: azure-core
* Languages for this review: Python

### Python

* Link to PR: https://github.com/Azure/azure-sdk-for-python/pull/12560

## Champion scenarios

Python is not a strong typed language. For instance with JSON, there is no concept of `JObject` in Python, JSON deserialization is part of the standard library and returns instances of dict/list/str, etc. There is no obvious system to map a dict/list/str to an instance of a given type in Python. Python customers are usually happy with dict/list, and upset with types and instances ([example of feedback from customers](https://stackoverflow.com/q/51138004/4074838)).

Side note: In order to do mapping from dict/list to instances, autorest for Python invented its own system of annotations and parsing, that is not public and is not recommended for customers to try to use.

For Avro, without big surprises Python doesn't support generation of code from types of an Avro Schema, and the serializer/deserializer only works with dict/list ([ref](https://avro.apache.org/docs/1.10.0/gettingstartedpython.html)). On serialization, the schema is required (since it has to be part of the payload), but for not for deserialization (since there is no class to use to instantiate anything).

If we were to support Protobuf, there would be code generation and the possibility to deserialize raw bytes to class instances directly. Again, Python customers wants a dict/list, and Protobuf supports that out of the box ([ref](https://stackoverflow.com/q/19734617/4074838)).

This means that making the type required part of the ObjectSerializer API would be unexpected for a Python dev (unlike C#), and we couldn't map anyway in most scenarios to an actual instance. It's why in the case of Python, the current proposal is to make `type` an optional parameter.

## Sample

### Using clients with a default serializer

```python
client: SearchClient = SearchClient(endpoint=endpoint, index_name=index_name, credential=credential)
results: Iterator[Dict] = client.search(search_text="Microsoft")
```

### Get an JSON dict from a SB message

```python
with ServiceBusClient.from_connection_string(connstr) as client:
    with client.get_queue_receiver(queue_name) as receiver:
        for msg in receiver:
            msg_as_json: Dict = json.loads(str(msg))
```

### Get an Avro dict from a SB message - external serializer solution

```python
from azure.core.serializer import AvroSerializer

avro_serializer = AvroSerializer()

with ServiceBusClient.from_connection_string(connstr) as client:
    with client.get_queue_receiver(queue_name) as receiver:
        for msg in receiver:
            msg_as_json: Dict = avro_serializer.deserialize(msg.body)
```

### Get an Avro dict from a SB message - intern serializer solution

```python
from azure.core.serializer import AvroSerializer

avro_serializer = AvroSerializer()

with ServiceBusClient.from_connection_string(connstr, serializer=avro_serializer) as client:
    with client.get_queue_receiver(queue_name) as receiver:
        for msg in receiver:
            # We would need in each SDK a new property dedicated to serializer result
            msg_as_json: Dict = msg.model
```

### Send an Avro dict from a SB message - external serializer solution

```python
import avro.schema
from azure.core.serializer import AvroSerializer

avro_serializer = AvroSerializer()

avro_schema = avro.schema.parse(avro_schema_bytes)

with ServiceBusClient.from_connection_string(connstr) as client:
    with client.get_queue_sender(queue_name) as sender:
        # Sending a single message
        avro_bytes = avro_serializer.serialize(
            {"name": "Ben", "favorite_number": 7, "favorite_color": "red"}
            avro_schema
        )
        sender.send_messages(Message(avro_bytes))
```

