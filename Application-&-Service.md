1. [Simple Webapp Integration](#simple-webapp-intergation)
2. [Web Service](#web-service)

## Simple Webapp Integration

We have started to work on a simple web app to illustrate what pddl4j can do and how it is simple to use it.
This application is develop entirely with Java based on Spring framework.

Got to [PDDL4j application](pddl4j.imag.fr/remote/app)

## Web Service

To offert to every developer an access to pddl solving through PDDL4J we have deployed pddl4j as web service. This service is also destributed from Spring framework. It is available from pddl4j.imag.fr/remote/service.

Here is the API you can use in order to drive your searching request:

    POST /search
       use to start a computation on the server in order to find a solution
       body params
          domain:  Stringify domain text description
          problem: Stringify problem text description
       return:
          id: the id of the corresponding computation use to get results

    GET /search/<id>
       use to retreive computation results or computation status if it is already running
       return:
          res: the plan as string, "error" if something wrong happened or "searching" if the computation is not yet finished

    GET /search/json/<id>
       use to retreive a more detailed computation results or computation status if it is already running.
       return
          res: the detailed plan as a json object, "{status:'error'}" if something wrong happened, {status:'searching'} if the computation is not yet finished

    DELETE /search/<id>
       use to cancel a running computation thread
       return
          res: true if the computation is cancelled and deleted, false otherwise