# Set Up the did holo resolver!

There are two parts to the set up
- Set up the **holochain conductor** with DeepKey
- Set up the **did Driver** with the Docker image


### Build a Docker image

```bash
$ docker build -t  did-holo-resolver .
```

### Run our Docker container

OK, now that we have our Docker image built, we can use it to launch a container.

To do that, we use the docker run command with the name of the image we want to use.

We’ll also provide the dash ‘p’ parameter with the run command to map the ports that our Docker container and Node app will be using.

Remember, in our Dockerfile we exposed port 8800 but in our code, Node is using port 3000.

So, the run command will look like this.

```bash
$ docker run -p 8800:3000 hello-world
```

That's it! Your Node.js app is running in Docker.

### Clean up

When you're done walking through this demo you can use the following steps to remove the hello-world container and image.

#### 1. Get the container id

Use the docker ps command to list the running containers and copy the container id.

```bash
$ docker ps
```
#### 2. Stop the container

```bash
$ docker stop your-container-id
```
#### 3. Remove the container

```bash
$ docker rm your-container-id
```
#### 4. Remove the image

```bash
$ docker rmi hello-world
```