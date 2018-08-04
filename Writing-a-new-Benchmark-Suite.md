# Introduction

This is largely a placeholder for discussion on what constitutes a good benchmark suite.

However there are some things that the benchmark-suite-analyzer crew would like to have about each benchmark program in each suite. 

# Meta data describing a benchmark test

## Description

What does this benchmark test? How does it test that? 

## Category

Does the thing that is test fall into a general pattern of things that should be analyzed? 
Here are some of the categories we have so far:

* Assertion 
* Call Effect-Free
* Eth Tx-Order Dependence
* Integer Overflow
* Integer Underflow

## Is there a Bug or Vulnerability and what it it? 

This is perhaps the most important thing to note. 

While most of the time benchmarks are written so see if an analyzer will catch a bug, sometimes there are benchmarks that deciptively look like they might have a vulnerability but don't. 