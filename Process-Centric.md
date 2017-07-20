This service is used for all requests coming directly from a user (from application interface). This is the gateway to all other modules/services in an application context. This layer is divided in internal and external process. In each section they will do different task. In the first one, it will redirect the following fuction to a proper underlying service or a set of services: CheckLogin, NewGoal and checkGoal. In the latter one it will send a request to get calories regarding food.

***

## Endpoint

