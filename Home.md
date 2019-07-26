Welcome to the protobuffers-3-training wiki!

* Training: https://intuit.udemy.com/protocol-buffers/learn/lecture/9936038#overview
* Docs: https://developers.google.com/protocol-buffers/docs/proto3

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

# Learnings

* Create Deserializer Util
* Create a JSon Serializer for debugging
  * https://stackoverflow.com/questions/28545401/java-json-protobuf-back-conversion/57216530#57216530
* Create small factory methods to use the Builder classes
* Enums MUST start with `UNKNOWN` at tag 0
  * Or else it does NOT show the first ENUM value
* Go to https://developers.google.com/protocol-buffers/docs/javatutorial for in-depth tutorial
* Use integer values according to the values
  * If negative values are used, consider using
* https://www.baeldung.com/google-protocol-buffer

## Implemented

* Java Generics Deserializer: https://stackoverflow.com/questions/44134712/generic-protobuf-deserializer-in-java/44136125#44136125
* Java Json Util: https://stackoverflow.com/questions/28545401/java-json-protobuf-back-conversion/57216530#57216530

# Control and Data Structures

* Use `oneof` to indicate or fields
* Use `map<string, Result> results = 2` for mapping, which can't be `repeated` nor ordered.
* Well-known types includes `Timestamp` and `Duration`.

```protobuf
import "google/protobuf/timestamp.proto";
import "google/protobuf/duration.proto";

message MyMessage {
  google.protobuf.Timestamp time = 1; // `seconds` or `nanoseconds` (UTC)
  google.protobuf.Duration validity = 2;
}
```

# Options

* Use Protocol Buffers Options for the protoc compiler for options during the code generation of language-specific  things

```protobuf
option java_multiple_files = true;
option go_package = "github.com/golang/protobuf/ptypes/duration";
```

# Style

* Use language style guides https://developers.google.com/protocol-buffers/docs/style
  * Uber's documentation in a single file https://github.com/uber/prototool/blob/dev/etc/style/uber1/uber1.proto

# Services

* gRPC uses services to implement 
* Protocol buffer request and response are the payload

```protobuf
syntax = "proto3"

message SearchRequest {
  uint64 user_id = 1;
}

message UserProfile {
  uint64 user_id = 1;
  string name = 2;
  string address = 3;
}

message SearchResult {
  UserProfile user = 1
}

service SearchService {
  rpc Search (SearchRequest) returns (SearchResponse);
}
```

# Enconding

* How Proto Buffers are encoded for the wire 
* Look at https://developers.google.com/protocol-buffers/docs/encoding

# Examples

* https://github.com/protocolbuffers/protobuf/tree/master/examples
* https://github.com/googleapis/googleapis/tree/master/google/type
* Source code of Protobuf https://github.com/protocolbuffers/protobuf/tree/master/src/google/protobuf