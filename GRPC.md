# Google Remote Procedure Call (gRPC)
## Intro
According to the official defination : gRPC is a modern open-source high performance Remote Procedure Call (RPC) framework that can run in any environment.

## Why

- Code generation.
- Performance.
- Strongly-typed servers and client.

## How
- For dotnet use [Grpc.AspNetCore](https://www.nuget.org/packages/Grpc.AspNetCore) and [Grpc.Net.Client](https://www.nuget.org/packages/Grpc.Net.Client).
- For React and other Javascript libs use [gRPC Web](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md).
- And for android use [protobuf](https://mvnrepository.com/artifact/io.grpc/grpc-protobuf) and [stub](https://mvnrepository.com/artifact/io.grpc/grpc-stub).

## When
- When the microservices is only internal
- When one server needs to talk to the other.
- when streaming with high load of data.
- When you don’t feel to write client libraries.

## Pros
+ High performance along with Safety
+ Duplex streaming 
+ First Class Load Balancing
+ Selective message compression
+ Heavily optimized
+ Connection Pool


## Cons
- No support for browsers hence cannot be used for external services.

## Conclusion

- Uses gists where possible.