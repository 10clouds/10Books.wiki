Each time your start 10Books, it will automatically apply latest database migrations. 

This means that in ourder to update the app, the only thing that you need to do is to start new docker container with fresh `10clouds/10books` image:
1. `sudo docker pull 10clouds/10books`
2. Stop existing docker container if u're running one
3. [Start new container](https://github.com/10clouds/10Books/wiki/Installation-guide#step-4-start-a-docker-container)
