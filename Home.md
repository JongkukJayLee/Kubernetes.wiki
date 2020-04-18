Welcome to the Kubernetes wiki!

![pc1](https://github.com/JongkukJayLee/ProductCertification/blob/master/images/pharmasync1.jpg)


```
JongkukL@LDM-JONGKUK MINGW64 /c/Kube
$ docker login -u iamapikey -p "ySArR55m_DUPvgbn6MwkRZ-44aUDUvf4wGsYxhkN1gON" us.icr.io/productcert/imageapi:473
WARNING! Using --password via the CLI is insecure. Use --password-stdin.
Login Succeeded

JongkukL@LDM-JONGKUK MINGW64 /c/Kube
$ docker pull us.icr.io/productcert/imageapi:473
473: Pulling from productcert/imageapi
5c939e3a4d10: Pulling fs layer
c63719cdbe7a: Pulling fs layer
19a861ea6baf: Pulling fs layer
651c9d2d6c4f: Pulling fs layer
86e1a6e1ff3c: Pulling fs layer
34ac4f6b7c9e: Pulling fs layer
b92871ec10fa: Pulling fs layer
78d98c791603: Pulling fs layer
86e1a6e1ff3c: Waiting
34ac4f6b7c9e: Waiting
b92871ec10fa: Waiting
78d98c791603: Waiting
651c9d2d6c4f: Waiting
c63719cdbe7a: Download complete
19a861ea6baf: Verifying Checksum
19a861ea6baf: Download complete
651c9d2d6c4f: Verifying Checksum
651c9d2d6c4f: Download complete
86e1a6e1ff3c: Verifying Checksum
86e1a6e1ff3c: Download complete
b92871ec10fa: Verifying Checksum
b92871ec10fa: Download complete
5c939e3a4d10: Verifying Checksum
5c939e3a4d10: Download complete
5c939e3a4d10: Pull complete
c63719cdbe7a: Pull complete
19a861ea6baf: Pull complete
651c9d2d6c4f: Pull complete
86e1a6e1ff3c: Pull complete
78d98c791603: Verifying Checksum
78d98c791603: Download complete
34ac4f6b7c9e: Verifying Checksum
34ac4f6b7c9e: Download complete
34ac4f6b7c9e: Pull complete
b92871ec10fa: Pull complete
78d98c791603: Pull complete
Digest: sha256:612a3a7c9a2bc9791256e9167a50306ad69fd0fbb033d96aaaea5a8d4e8cd910
Status: Downloaded newer image for us.icr.io/productcert/imageapi:473
us.icr.io/productcert/imageapi:473

JongkukL@LDM-JONGKUK MINGW64 /c/Kube
$ docker images
REPOSITORY                       TAG                 IMAGE ID            CREATED             SIZE
us.icr.io/productcert/imageapi   473                 7b27f5bc1cdd        6 hours ago         364MB
dataextract-productdata          latest              06db8fc5af38        2 weeks ago         274MB
adoptopenjdk                     8-jre-hotspot       5c22e05a6c8e        2 weeks ago         205MB

JongkukL@LDM-JONGKUK MINGW64 /c/Kube
$
```

Push Docker Image to IBM Cloud

```
PS C:\dev\SpringBoot\cloudfilemanager-api> docker ps                                                                                                                                           CONTAINER ID        IMAGE                         COMMAND                  CREATED             STATUS              PORTS                     NAMES
a1aae853b5f5        cloudfilemanager-api:latest   "java -jar /opt/app/…"   13 minutes ago      Up 13 minutes       0.0.0.0:32774->8040/tcp   adoring_franklin
PS C:\dev\SpringBoot\cloudfilemanager-api> docker tag d91844bc5c61 us.icr.io/productcert/cloudfilemanager-api                                                                                  PS C:\dev\SpringBoot\cloudfilemanager-api> docker push us.icr.io/productcert/cloudfilemanager-api                                                                                              The push refers to repository [us.icr.io/productcert/cloudfilemanager-api]
5c98acdf1763: Pushed                                                                                                                                                                           e55c03046d7d: Pushed                                                                                                                                                                           26523d50c848: Pushed                                                                                                                                                                           85fa6e80789c: Pushed                                                                                                                                                                           16542a8fc3be: Pushed                                                                                                                                                                           6597da2e2e52: Pushed                                                                                                                                                                           977183d4e999: Pushed                                                                                                                                                                           c8be1b8f4d60: Pushed                                                                                                                                                                           latest: digest: sha256:be2504825c09ed56f08082d532f1b551c6f1e550943adb2d5982b9cc0248ca33 size: 2000
```
