# Lab 02 - Modularity, Tests and Asynchronous Programming

## Modularity - ECMAScript Modules

Include the two functions from **Exercise 9 and 10** in an **ECMAScript module** so that they can be imported and reused.  
Create a separate module containing example code that imports this module and demonstrates how to call the functions.  

## Unit Tests with Mocha

Write a set of **unit tests** for the functions from **Exercise 9 and 10 ** using the **Mocha** testing framework.  
The tests should verify that each function behaves correctly with various inputs, including edge cases.

----

## Asynchronous Programming – Promises

### File System with Promises

Using the Node.js promises API for file access, write a program that reads the contents of file [liga.json](https://github.com/isel-leic-pi/PI-2526i-LEIRT51D/blob/main/json/liga.json), which contains information about the current standings of the first league in JSON format, and then creates file **liga10goals.json** with the teams that have scored more than 10 goals.  
