#Docker Compose

We recommend using [Docker Compose](http://docs.docker.com/compose/install/), which allows you to build and run the Let's Chat Dockerfile with one easy command.

```
docker-compose up
```

#Docker

The current Docker file creates a Let's Chat container, with no on-board MongoDB instance. It requires a link to a separate Mongo container.

Make sure you have [Docker](https://www.docker.com/) installed. The following is a basic example of how to use the Dockerfile. We recommend reading documentation and/or tutorials, if you have never used Docker before.

```
docker pull mongo

git clone https://github.com/sdelements/lets-chat.git
cd lets-chat
docker build -t lets-chat .

docker run -d --name db mongo
docker run -p 5000:5000 --link db:db lets-chat
```

If you're using Mac OS X or Windows, you'll need to use this command to get the IP address of the Docker VM:

```
boot2docker ip
```
You can now access the app at ```http://<boot2docker ip>:5000``` or ```http://localhost:5000```

#### Important Security Notes

See the [[authentication documentation|Authentication#local-authentication]] for details on changing the default authentication settings. The default settings may be too insecure for your environment.