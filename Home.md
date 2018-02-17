# API Explorer
API Explorer is a project that supports call the API via any interfaces. Currently, It supports to call it via the web interface and project architecture supports to call it via mobile or microdevice.

## How it supports to Quick Book API Explorer
API Explorer implements a Quick Book Adapter which supports to get the following information
* Quick Book access token
* Execute HTTP Request for any HTTP method( Get, Post, Put, Delete ) 
* Get all endpoints 

## API Explorer Architecture 
### Component Diagram
[[/images/API-Explorer Componen.jpg|component diagram]]
### API Middleware class Diagram
[[/images/cl-tech.png|class diagram]]

## How to scale the microservice 
[[/images/API-Explorer-Scaling.jpg|scale diagram]]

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

