# Comparison between Django and Pyramid

## Introduction
This wiki presents a brief comparison between Django and Pyramid for the development of the IAS Web Server. According to our research, both are mature and well developed frameworks intended for big applications, but take different approaches towards flexibility and extensibility. In order to make a comprehensive comparison we identified certain comparison criteria, regarding the requirements for this specific project.

There is also an extension of Django called Django Rest Framework (DRF), which is intended to use Django to build Rest APIs. In this analysis, we consider tools from both Django and DRF.

## Preliminary requirements
We need to be able to:
* Receive alarms from the IAS Core and display them to users in real time
* Acknowledge and shelve alarms
* Manage users and their permissions
* Maintain a modular design, in order to facilitate maintenance
* Ensure the functionality works properly through tests

## Extra Comparison Criteria
* **Real Time Connection:** in order to notify the GUIs of new alarms, the web server must allow the GUIs to subscribe to it and send them messages in real time. We are considering two options for this: Server Sent Events or Websockets, and thus, the chosen framework must provide tools to implement either of this easily.

* **Rest API:** the Web Server may provide a Rest API to allow the communication with other systems, therefore it is desirable the framework has this capability. 

* **User Management:** we need to be able to create users and assign them different permissions.

* **Modularity:** in order to facilitate replacement of software components, the framework must provide or allow a modular approach.

* **Updated framework and documentation / Community size:** the chosen framework must be documented well enough in order to ensure we will not face "unsolvable" problems later on.

* **Testing tools:** the chosen framework must provide testing tools that allows us to be sure the software is working properly, independently of the IAS Core and the Web GUIs.

## Comparison
|Criteria|Django|Pyramid|Conclusion|
|--------|------|-------|----------|
|Main Characteristics|Django's philosophy is to include all the "batteries" a web application will need, allowing developers to choose what to include or ignore. For example it includes its own ORM| Pyramid focuses on flexibility and leaves the developer the choice and configuration of the right tools for its project. For example, the developer must decide and configure the ORM to use (if they want to)| For fast development use Django, for custom settings and flexibility use Pyramid |
|Real Time Connection|Django does not include support for SSE nor Websockets out of the box, but there are libraries for that: Django Channels is an official extension from Django intended to implement Websockets. There is also a library for SSE, Django EventStream, although it is not as mature as Django Channels|In Pyramid there is a library to implement Websockets called Stargate, however it has not been updated since 2011. There are no libraries for SSE, but they can be implemented from scratch using Gevent for thread handling|Django wins here, because it has solid tools for websockets. |
|Rest API|Django Rest Framework is an extension from Django intended to build Rest APIs instead of direct web pages. It provides many tools for this purpose|Pyramid is not intended for Rest APIs, it is more like the "pure" Django. However, there are libraries intended for API creation, such as Cornice. |Django wins here because, DRF is a whole extension intended for this purpose. |
|User Management| Django provides good and secure authentication support straight out of the box, but there are also additional libraries for specific purposes, such as Token authentication, easy permissions management, etc. However the big plus here is the Django Admin, a web interface intended for admin users that enable creation and management of users accounts, as well as interaction with all the models of the database.|Pyramid does not include something like the Django Admin out of the box, but there may be an external library to provide similar functionality. |Django wins here, because it has authentication out of the box, and the Django Admin is a big plus that comes with the framework.|
|Modularity|Django provides a command to create a project and another one to create "apps" inside that project. Each app has its own models, controllers, serializers, url configuration, tests, etc. | Pyramid provides a command to create a well defined project skeleton. |Both allow a modular approach |
|Documentation and Community Size|Over 150.000 StackOverflow Questions, and many blogs from developers and users.|Around 2.000 StackOverflow Questions. However the mailing list community is active |Django community is much bigger|
|Testing Tools|Django provides its own testing libraries and environment. Which include "Clients" used to mock HTTP requests to the API, allowing developers to assert the correct responses from the API and actions taken by the Web Server |Pyramid also provides testing libraries which are meant to be used with standard Python testing environment for unit tests. | Both frameworks provide testing tools|

## Conclusions

According to the comparison, it will be used Django for the development of the webserver, considering the advantages provided by the available libraries. Notice that there are available Python packages to consume Kafka messages and several options to establish a database connection, if necessary.

## References
### Django
* The Django Book: https://djangobook.com/
* Django Project: https://www.djangoproject.com/
* Django Rest Framework: http://www.django-rest-framework.org/
* Django Channels (Websockets for Django): https://channels.readthedocs.io/en/stable/
* Django EventStream (SSE for Django): http://blog.fanout.io/2017/08/03/reliable-server-sent-events-for-django/,
 https://github.com/fanout/django-eventstream

### Pyramid
* Pyramid: https://trypyramid.com/resources-extending-pyramid.html
* Cornice (Rest API for Pyramid): https://cornice.readthedocs.io/en/latest/index.html

### Comparisons
* https://www.airpair.com/python/posts/django-flask-pyramid
* https://www.reddit.com/r/Python/comments/2r4tky/pyramid_vs_django_drf/
