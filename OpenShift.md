OpenShift
=========

Jay's Container 이야기 ... 그리고 OpenShift 4
--------------------------------------------

Youtube URL: 

https://www.youtube.com/watch?v=_QneATfeew4&feature=youtu.be&fbclid=IwAR0AV2ZyO7WNqBEbwe0vD2YpWkDcZEm3hupZtIPGqvNGsz_bcbZqPW-wfhg

Doc: https://docs.google.com/presentation/d/1e2WeJ65wvl1m9DgQ1eFzr7c2BCOo6z2rAVdyb9-2f5U/edit?fbclid=IwAR10TG2g1LHyN-75YvEDo4lCAsFml4Bk_I0LwkLDbGTDl3ETPMdunA1J02k#slide=id.p

__Online lecture:__

https://learn.openshift.com/?fbclid=IwAR2biu85T_opD0OlNzxqDcWb6G4LdclYy5z8Kn6dzwEjSqWd9J7neeAdfMY

__Operator book:__

https://github.com/JongkukJayLee/Kubernetes/blob/master/docs/cl-oreilly-kubernetes-operators-ebook-f21452-202001-en_2.pdf


Kubernetes를 이용한 서비스 구축과 Openshift - 이준호
--------------------------------------------------


![pc1](https://github.com/JongkukJayLee/Kubernetes/blob/master/images/OpenShift/os1.jpg)

__Out-of-box experience__: how fast source code can be deployed to production

OpenShift - once deciding the running environment and the approaching GIT address, then we can immediately deploy source code.

__OpenShift > GKE > Kubernetes__

App Store:

OpenShift has App Gallery, which shows the building applications in pages and provides one click deploy function

Source to Image: provides containerising function, convert source code to image to deploy
 
![pc1](https://github.com/JongkukJayLee/Kubernetes/blob/master/images/OpenShift/os2.jpg)

__CI/CD:__ OpenShift and GKE provide scripts to build pipeline; on the other hand, Kubernetes doesn't provide any function to build pipeline, so we should create script by ourselves.

__Monitoring__:

Cockpit - helps us to view performance and logging data on web console

A Powerful Tool to Monitor and Administer Multiple Linux Servers Using a Web Browser

https://www.tecmint.com/cockpit-monitor-multiple-linux-servers-via-web-browser/

Heaster - collects performance and logging data

an acronym for three major open source projects: __Elasticsearch__, __Fluentd__ and __Kibana__. ... Fluentd to receive, clean and parse the log data. Kibana lets users visualize data with charts and graphs in Elasticsearch.

https://medium.com/@yobitelcommunications/efk-kubernetes-stack-in-cloud-native-way-scope-about-retail-industry-77c526402a27

Hawkular - receive and store data on Casandra db and alert in abnormal cases 

Open Source Monitoring Components.

https://www.hawkular.org/


BOOK
====

Learn OpenShift
---------------

https://proquestcombo-safaribooksonline-com.ezproxy.torontopubliclibrary.ca/book/software-engineering-and-development/9781788992329



 






