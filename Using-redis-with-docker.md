Redis is one of the most popular key value stores. As part of this article we will start a redis container on default redis port `6379`

* Pull the redis 3.2 image.<br>
`docker pull redis:3.2` <br>  

* Start the container using pulled image. <br>
`docker run -d --name redis-host -p 6379:6379 -v data:/data redis:3.2` <br>
Here we have used a docker volume to store redis data which is stored in directory /data in redis container. <br> 

* Check docker and logs for verification. <br>
`docker ps` <br>
`docker logs redis-host` <br>
`docker inspect redis-host` <br> 