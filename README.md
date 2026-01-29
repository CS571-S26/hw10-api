build
```bash
docker build . -t ctnelson1997/cs571-s26-hw10-api
docker push ctnelson1997/cs571-s26-hw10-api
```

run
```bash
docker pull ctnelson1997/cs571-s26-hw10-api
docker run --name=cs571_s26_hw10_api -d --restart=always -p 58111:58111 -v /cs571/s26/hw10-api:/cs571 ctnelson1997/cs571-s26-hw10-api
```
