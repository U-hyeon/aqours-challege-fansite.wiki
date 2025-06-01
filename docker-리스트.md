도커를 활용해 두 서버가 같은 redis, db를 바라보도록 하고, 서버에서 nginx를 리버스 프록시로 사용하여 로드밸런싱, 무중단 배포를 가능하게 한다.

docker network : a9rp
- redis-a9rp
    - image : redis

- aqours-rp1
    - image : amazonlinux:latest
    - bind :
        - └─$ docker run -d -it -p 8091:8090 --name aqours-rp1 -v /ext-disk/image-resources/a9rp:/server/a9rp/image-resources  amazonlinux:latest
    - jar directory : /server/a9rp/version
    - java version : dnf install java-17-amazon-corretto-*
        ```
        bash-5.2# java -version
        openjdk version "17.0.15" 2025-04-15 LTS
        OpenJDK Runtime Environment Corretto-17.0.15.6.1 (build 17.0.15+6-LTS)
        OpenJDK 64-Bit Server VM Corretto-17.0.15.6.1 (build 17.0.15+6-LTS, mixed mode, sharing)
        ```

- aqours-rp1
    - image : amazonlinux:latest
    - bind :
        - └─$ docker run -d -it -p 8092:8090 --name aqours-rp2 -v /ext-disk/image-resources/a9rp:/server/a9rp/image-resources  amazonlinux:latest
    - jar directory : /server/a9rp/version
    - java version : dnf install java-17-amazon-corretto-*
        ```
        bash-5.2# java -version
        openjdk version "17.0.15" 2025-04-15 LTS
        OpenJDK Runtime Environment Corretto-17.0.15.6.1 (build 17.0.15+6-LTS)
        OpenJDK 64-Bit Server VM Corretto-17.0.15.6.1 (build 17.0.15+6-LTS, mixed mode, sharing)
        ```

- mysql-lovelive