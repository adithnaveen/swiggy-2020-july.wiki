early 90's  - RPC's (Java - Java, .Net - .Net, C++ - C++) 
---------------------------------------------------------
doGet  - HTTP Req 
doPost 
all our work was based on this (Browser) 

--------------------------------------------------------
WebService (SOAP / Rest) - this is the way how you pass the data (header / data)  
- XML / JSON  (GraphQL, Avro, yaml, TOML) 
GET - URL 
POST - Packet 
PUT - Packet 
DELETE - Packet 
OPTIONS - Packet 
TRACE  - Packet 
--------------------------------------------------------


-- Heavy (SAX, DOM, STAX) 
<?xml version="1.0"?>
<message>
    <morning>Good Morning</morning> 
</message>

--JSON (gJson, jackson)  - lite 
{ 
   morning:"Good Morning"
}

RPC (invokes function - Technology Specific) 
gRPC (invokes function - Technology Agnostics) 

{ 
   morning:"Good Morning"
}

-> binary/ low level format 
-> Fast 
-> shorend 
-> Low level communication 
> TLS / SSL 



main() {
   hi(){}
}

hi(){
...
}

-------------------------------------------------------
GET /api/orders 
GET /api/order/101 
GET /api/order/reviews
GET /api/order/reviews/userId/reviewId



Working with GRPC 

1. grpc.io -> get started -> GO 
2. https://github.com/protocolbuffers/protobuf/releases/tag/v3.12.3 and set the path or brew install protobuf 
3. create a folder grpc-works 
4. set GOPATH
5. get GO GRPC ->   > go get -u google.golang.org/grpc 
6. > go get -u github.com/golang/protobuf/protoc-gen-go
7. once the folder structure is created 
8. is to create .proto 
9. go to this folder /Volumes/Kanchan/MyTrainings/swiggy-2020/workspace/go-works-goland/grpc-works/src/services
10. run > protoc greet/greetpb/greet.proto --go_out=plugins=grpc:. (this will create .pb.go files) 
    PROTOC_HOME=/Volumes/Kanchan/Softwares/protoc/protoc-3.12.3-osx-x86_64 , GO=/usr/local/go/bin -> set to path + 
11. pub (server)  - sub (client) 
12. Create a server.go file in greet_server folder 
13. Create a client.go file in greet_client folder 










`type Message struct {`
    `firstName string `
`}`




`func (x *Message) GetFistName() string {`
	`if x != nil {`
		`return x.FistName`
	`}`
	`return ""`
`}`


`func main(){`
  `x:= Message{firstName:"Naveen"}`
`}`


`Server`
`// GreetServiceServer is the server API for GreetService service.`
`type GreetServiceServer interface {`
	`Greet(context.Context, *GreetRequest) (*GreetResponse, error)`
`}`
 
`func RegisterGreetServiceServer(s *grpc.Server, srv GreetServiceServer) {`
	`s.RegisterService(&_GreetService_serviceDesc, srv)`
`}`

`client `
`type GreetServiceClient interface {`
	`Greet(ctx context.Context, in *GreetRequest) (*GreetResponse, error)`
`}`


`func NewGreetServiceClient(cc grpc.ClientConnInterface) GreetServiceClient {`
	`return &greetServiceClient{cc}`
`}`




Testing Commands 

`   > go test `

   `>  go test -v`

   `> go test -v -bench .`

   `>  go test -v -bench . -run TTT `

   `>  go help test`

   `>  go test -v -bench . -run TTT -cpuprofile=prof.out`

   `>  go tool pprof prof.out`

   `>  go tool pprof prof.outclear`

   `>  go test -tags=unit -v`

- using tags (Note: first line of the test file to have `// +build unit`

   `>  go test -tags=unit -v`

   `>  go test -tags=integration -v`





GET /api/customers

POST /api/customer/. -> request body 

GET /api/customer/101 
















