
1. First run the registry on your server
docker run -d -p 5000:5000 --name registry registry:2

2. Tag your Image
docker image tag my-image localhost:5000/my-image

3. Push to the registry
docker push localhost:5000/my-image

4. Pull from the registry
docker pull localhost:5000/my-image

5. If accessing outside of server, replace localhost with your network IP public or private
docker pull 192.168.56.100:5000/my-image