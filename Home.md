# Cinchotron 

This is the Cinchotron Wiki, the first home in the web for a new continuous integration idea.

This page is just getting started on the building blocks and core aims of the project.

## What is Cinchotron?

CI (Continuous Integration) is a cycle, a machine made out of different services that goes round and round, turning inputs (sources, external libraries) into products (programs, installers, reports), along the way through this software (and sometimes hardware) gets built, tested and packaged.

I've used and enjoyed Jenkins and Buildbot, Jenkins being so easy to get started, buildbot such a versatile toolbox.  

I've been a great follower of the UNIX philosophy of "a tool for one job done well". Jenkins and BuildBot are really many tools, tightly related and connected. It can be hard to see the bits, or isolate the problems or find the right parts to use.  

I want Cinchotron to provide several no-frills well-defined reliable cross-platform tools:

* [Agent](Agent)
    * The thing that gets your 'slave' machines to run your builds or tests, tidies up and sends results and artifacts to the right places
* [Server](Server)
    * Control the agents, configure jobs and the storage service
* Storage
    * The place that sorts out keeping things, discarding old things and perhaps sends artifacts to other places (like artifactory maybe)