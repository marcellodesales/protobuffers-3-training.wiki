Welcome to the protobuffers-3-training wiki!

https://intuit.udemy.com/protocol-buffers/learn/lecture/9936038#overview

1. Install Protoc compiler

* `brew install protobuf`

2. Review the Data Types

* https://developers.google.com/protocol-buffers/docs/proto3

3. Install IDE stuff

* https://atom.io/packages/search?utf8=%E2%9C%93&q=keyword:protobuf

4. Review Commands

```console
$ protoc -I=proto --java_out=generated/java proto/simple.proto
$ vim generated/python/simple_pb2.py

$ protoc -I=proto --java_out=generated/java proto/*.proto
$ vim generated/java/example/complex/
complex/       enumerations/  simple/
```

5. Review Java Sample

* https://github.com/marcellodesales/protobuf-example-java

6. Create Deserializer Util
7. Create small factory methods to use the Builder classes
