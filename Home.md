# API Explorer
API Explorer is featured to call the third-party API's via any interfaces.
[[#toc|API Explorer Architecture]]
## How it supports to Quick Book API Explorer
API Explorer implements the Quick Book Adapter which supports to get the following information
* Quick Book access token
* Execute HTTP Request for any HTTP method( Get, Post, Put, Delete ) 
* Get all endpoints 

## API Explorer Architecture 
### Component Diagram
The component diagram shows how application layer interconnects with each other layers.
[[/images/API-Explorer Componen.jpg|component diagram]]
### API Middleware class Diagram
The class diagram describes how class arranges in its own package.
[[/images/cl-tech.png|class diagram]]
* HTTPClient class implements IClient interface and current implementation basically handles with Guzzle client but it support extend with other client implementation( eg : CURL) 
* API Adapter package use Adapter design pattern and system support many third-party API adapters as long as Adapter implements IAdapter interface. Currently, System supports QuickBook API adaptor.

## API Web application
[[/images/api-explorere-web-app.jpg|web app]]
* API Web application implement as single page application ( SPA)
* Connect button make a call to API middleware and derive access token
* Access token and application metadata keeps in browser local storage
* Endpoint request form load dynamically based on access point information
* Response box load dynamically based on API middleware response information 

## How to scale the microservice 
[[/images/API-Explorer-Scaling.jpg|scale diagram]]
* API middleware develop as a microservice and it can be deployed as docker container
* Based on number of requests for the application it's possible to spin up another container

## CI/CD Pipeline
### Build
This project integrated with travis-ci.com and build the project for following PHP version 
* PHP 5.6 [![Travis Test](https://img.shields.io/travis/samanthajayasinghe/cl-tech/master.svg)](https://travis-ci.org/samanthajayasinghe/cl-tech)
* PHP 7.0 [![Travis Test](https://img.shields.io/travis/samanthajayasinghe/cl-tech/master.svg)](https://travis-ci.org/samanthajayasinghe/cl-tech)
* PHP 7.1 [![Travis Test](https://img.shields.io/travis/samanthajayasinghe/cl-tech/master.svg)](https://travis-ci.org/samanthajayasinghe/cl-tech)
* PHP 7.2 [![Travis Test](https://img.shields.io/travis/samanthajayasinghe/cl-tech/master.svg)](https://travis-ci.org/samanthajayasinghe/cl-tech)

### Code Coverage 
Code coverage report integrated with codecov.io and it shows code coverage prcentage
* Coverage : [![codecov](https://codecov.io/gh/samanthajayasinghe/cl-tech/branch/master/graph/badge.svg)](https://codecov.io/gh/samanthajayasinghe/cl-tech)

