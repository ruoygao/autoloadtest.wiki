# Automatic Load Testing Framework

## Motivation
This is an automatic load testing framework based on Python. The idea of creating this project is simple: I hate manual load testing and I want to leverage my existing ~~stable~~ scripts. 

## Overview
In terms of performance testing, a round of test is divided to five parts: test design, pre-processing, load execution, post-processing, result analysis. For regression testing, test design is a one-time work, followed by many circles of the other four parts. This framework focuses on automating the highly repeated ones, but it can also be used to generate new test case with proper analysis module. 

## Talking About Ambition
This framework is very flexible, each module can be plugged into different tools (e.g., plug jmeter or YCSB to load execution). It used to have a R module to perform automatic bottleneck searching, and it will be released when it's ready.


