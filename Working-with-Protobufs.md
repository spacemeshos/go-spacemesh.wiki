Install:
- [Protoc with Go support](https://github.com/golang/protobuf) - for compiling `protobufs`
- [Grpc-gateway plugin](https://github.com/grpc-ecosystem/grpc-gateway) - `protoc` support for grpc json-httpproxy 

```
go get -u github.com/grpc-ecosystem/grpc-gateway/protoc-gen-grpc-gateway
go get -u github.com/grpc-ecosystem/grpc-gateway/protoc-gen-swagger
go get -u github.com/golang/protobuf/protoc-gen-go
```

To compile .proto files you need to install the [protobufs go support](https://github.com/golang/protobuf)
After installing. You can compile a .proto file using:

```
cd pb
protoc --go_out=. ./*.proto
```