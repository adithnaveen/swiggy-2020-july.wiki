go
dynamodb 
grpc 
prometheus 
grphana 
jwt 
github 
api gateway - (varun/shubham)

Docker 

`> docker pull hello-world `

`> docker run hello-world `

`> docker images `

`> docker ps `

`> docker ps -a `

`> docker stop <containerid> `

`> docker rm <containerid> - active `


`> docker images `
`// before the remove the containers `

`> docker rmi -f  <imageid>`


// create docker imaged from Dockerfile 

`> docker build -t go-gin-img:1.1.1 . `

// to create containers 
`> docker run --name=container-go-gin1 --detach -p 7878:7878 go-gin-img:1.1.1`

`> docker run --name=container-go-gin2 --detach -p 7979:7979 go-gin-img:1.1.1`

`> docker stats `

syntax:  docker tag imageName:tag adithnaveen/name-to-be-pushed 

`> docker tag go-gin-img:1.1.1 adithnaveen/go-gin-cloud-swiggy`

steps 
`1. set your GOOS="linux"`

`2. set GOARCH="amd64"`

`3. go install (executable file )`

`4. copy executable to docker `

`5. ./filename`






Kubenetes 
AWS 
Jenkins 

