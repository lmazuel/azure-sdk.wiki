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

WIP
