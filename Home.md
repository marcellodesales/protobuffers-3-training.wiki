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

6. Learnings
* Create Deserializer Util
* Create a JSon Serializer for debugging
  * https://stackoverflow.com/questions/28545401/java-json-protobuf-back-conversion/57216530#57216530
* Create small factory methods to use the Builder classes
* Enums MUST start with `UNKNOWN` at tag 0
  * Or else it does NOT show the first ENUM value
* Go to https://developers.google.com/protocol-buffers/docs/javatutorial for in-depth tutorial
* Use integer values according to the values
  * If negative values are used, consider using 
* Control and Data Structures
  * Use `oneof` to indicate or fields
  * Use `map<string, Result> results = 2` for mapping, which can't be `repeated` nor ordered.
  * Well-known types includes `Timestamp`

```protobuf
import "google/protobuf/timestamp.proto";

message MyMessage {
  google.protobuf.Timestamp time = 1;
}
```