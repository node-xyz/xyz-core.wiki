# Microservice Architecture 

This project is entirely influenced by [**microservice**](http://microservices.io/patterns/microservices.html) architecture. It's crucially important to grasp its meaning and its goals. In this section a brief introduction of this architecture is given.

[for sake of simplicity _microservice_ will be referred to _ms_/_MS_ from now on]

## Microservice Vs. Monolithic

The basis of MS is based as on being against **monolithic application**. That is to say, an application is to be divided into different modules, preferably small modules, each doing a small subset of processes. Sounds simple, doesn't it? 

## But i already do that! my apps are always divided into separate modules and files. How cool am I? 

What you probably already do is very encouraging and admirable, but, the thing about MS is that it is not only concerned about an application's file/module structure. If fact, it also suggest a **_Distributed deployment_** scheme for these tiny modules. Why is this useful, you might ask: 

![](https://s12.postimg.org/uefc4sbnx/ms_split.png)

1. It eliminates the problems of _**large-scale** monolithic applications_. We all know how frustrating and nasty it could go. A big team working on a single (even bigger) code base is a time-bomb. Soon or late, something is going to go horribly wrong. 

2. On the Other hand, we can split our one tiny module, into sub-services (aka microservices). by sub-service, we mean **_truly independent modules that only communicate with each other over a messaging protocol_** (HTTP etc.). This by itself is a great benefit for big organizations maintaining large scale applications. Henceforth, each module can be **developed independently**, **tested** and **deployed** independently. 

3. Most importantly, it enables us to **scale independently**. That is to say, we can deploy and scale each MS on a separate cluster of machines (or a single machine), whit task-specific hardware, without having any impact on other parts of our system. Consequently, this will make the system more _**resilient**_. In other words, if one part of the system, entirely or partially crashes, there is a good chance that the rest of the system can keep working, regardless of the failure. This can only cause a section of our data/system to be wrong/inconsistent. 


## In case you want to know more about Microservices

- [A Great series of comprehensive articles by Nginx](https://www.nginx.com/blog/introduction-to-microservices/?utm_source=building-microservices-inter-process-communication&utm_medium=blog)
- [A minimal slide set enumerating both positives and negatives](http://www.slideshare.net/KianPeymani/micro-service-arthicetcure)
