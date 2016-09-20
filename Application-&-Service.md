1. [Simple Webapp Integration](#simple-webapp-intergation)
2. [Web Service](#web-service)

## Simple Webapp Integration

We have started to work on a simple web app to illustrate what pddl4j can do and how it is simple to use it.
This application is develop entirely with Java based on Spring framework.

Got to [PDDL4J application](pddl4j.imag.fr/remote/app)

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


We also provide a test page to "play" with the API and illustrate the way to use it in a web application. The page test is available at [API test](http://pddl4j.imag.fr/apitest/#/)

### Angular Service source code

This is a simple AngularJS service to match PDDL4j REST API. You can simply copy/paste this service into your AngularJS code to integrate automated planning solving into your application.
Don't forget to replace the "APP_NAME_HERE" tag by your application name. 

    'use strict';

    /* Services */
    var app = angular.module('<APP_NAME_HERE>.services', []);

    app.factory('Pddl4jService', ['$http', function($http) {
       return{
          resolve: function(domain, problem) {
             $http({
                method: 'POST',
                url: 'http://pddl4j.imag.fr/remote/service/search',
                data: JSON.stringify({domain:domain, problem:problem})
             }).then(function successCallback(response) {
                $('#id').val(response.data);
             }, function errorCallback(response) {
                alert("Some error occured: " + response.status);
             });
          },
          getResult: function(id) {
             $http({
                method: 'GET',
                url: 'http://pddl4j.imag.fr/remote/service/search/'+id,
             }).then(function successCallback(response) {
                if(response.data.startsWith('0:') || response.data.startsWith('00:')) {
                   $('#status').val("Success");
                   $('#plan').val(response.data);
                   $('#toggleType').removeClass('hide');
                } else {
                   $('#status').val(response.data);
                }                
             }, function errorCallback(response) {
                alert("Some error occured: " + response.status);
             });
          },
          getJSONResult: function(id) {
             $http({
                method: 'GET',
                url: 'http://pddl4j.imag.fr/remote/service/search/json/'+id,
             }).then(function successCallback(response) {
                if(response.data.status != undefined) {
                   $('#status').val(response.data.status);
                } else {
                   $('#status').val("Success");
                   $('#plan').val(JSON.stringify(response.data)); 
                }                
             }, function errorCallback(response) {
                alert("Some error occured: " + response.status);
             });
          },
          delete: function(id) {
             $http({
                method: 'DELETE',
                url: 'http://pddl4j.imag.fr/remote/service/search/'+id,
             }).then(function successCallback(response) {
                $('#plan').val("");
                if(response.data === 'true') {
                   $('#status').val('Deleted');
                } else {
                   $('#status').val('error');
                   console.log(response.data);
                }
             }, function errorCallback(response) {
                alert("Some error occured: " + response.status);
             });
          }
       }
    }]);
