```
# check version
docker --version
```

```
# build image
docker build -f friendly-name .
```
```
# run
docker run -p 8000:80 hello-world
docker run -d -p 8000:80 hello-world
```

```
# tag
docker tag image username/repository:tag
```

```
# bin/bash
docker run -i -t hello-world /bin/bash
```

```
# list out image/ container
docker images
docker containers
```
