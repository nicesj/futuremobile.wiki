# Introduction
Generally, when we developing the API service based on the HTTP(S) protocol, we designed REST API.
If we know, however, what the OpenAPI is, we can generate the design document for the REST API and related stub codes easily.<sup>[1]</sup>
If you know that, you may have wanted to find tools for describing the API specification and generating its stub codes and generating related documents automatically.<sup>[2]</sup>
Of course, the tools may highly depend on what you have chosen a language to develop a project.
In this project, we are going to use the Golang.<sup>[3]</sup>
Because we have chosen the golang, we have searched for tools that are able to generate documents and stub codes based on the golang.<sup>[4]</sup>

# Why golang?
Frankly speaking, it is used by my new team who develop services based on various cloud platforms. That is why I started to migrate my toy project from the nodejs to the golang. Until I met a new team, I didn't have any interests in the golang.

# Why Swagger?
I met the Swagger when I join a new team. it is like the story of "Why golang?". I wrote all my codes by hands in the nodejs before I met the Swagger. at that time, it had taken too much time to write the same code for each APIs. After I started using the Swagger, however, it made me possible to spend time only for the implementation of the code for each API what they have to do.
You only need to write a specification of an API set and fill the body of each API. Then, the Swagger will generate documents and stub codes automatically for you. Moreover, during writing the API specification, you can get a clear view of each APIs what they need and what they generate. 

# How to install
You may possible to find a huge amount of documents for installing compilers(or interpreters) and tools. In this wiki, I'm going to focused on what I used. As I mentioned above, I'm going to use the golang<sup>[3]</sup> and the go-swagger<sup>[4]</sup>. Both of them will be run on the Ubuntu 18.04.
First of all, you should get the compiler. In order to get the golang compiler, I added golang repository to my sources.list file.
```bash
$ echo "deb http://ppa.launchpad.net/longsleep/golang-backports/ubuntu disco main" >> /etc/apt/sources.list
```
and then install the go-lang packages.
```bash
$ apt update
$ apt install golang-go
```
Now, you are able to compile a golang code.
If you are ready to go to the next step, let's get the go-swagger package.

```bash
$ echo "deb [trusted=yes] https://dl.bintray.com/go-swagger/goswagger-debian ubuntu main" >> /etc/apt/sources.list
```
At this time, I added "[trusted=yes]" option to the repository configuration, because the go-swagger team does not sign their packages using the GPG. Without the option, you are going to be rejected by apt tools to update the repository cache.
```bash
$ apt update
$ apt install swagger
```
Finally, you had got all the tools for developing your project with the golang and the go-swagger.

# How to start
Even you have all the tools, you could be confused because you don't know how to use them and where to start.

# References
[[1] Open API Specification](https://github.com/OAI/OpenAPI-Specification)

[[2] Swagger](https://swagger.io/)

[[3] golang](https://golang.org/)

[[4] go-swagger](https://github.com/go-swagger/go-swagger)