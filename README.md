# Example Voting App

A simple distributed application made up of several small services.

## Getting started

This solution uses Python, Node.js, .NET, with Redis for messaging and Postgres for storage.

The repository contains only the application source code; it no longer ships Dockerfiles, Compose files, Kubernetes manifests or CI workflows. To run the app you need to provide your own way of building and deploying each service.

The services expect to reach each other by these hostnames:

* `redis`: used by `vote` and `worker`
* `db` (Postgres, user `postgres`, password `postgres`): used by `worker` and `result`

## Architecture

![Architecture diagram](architecture.excalidraw.png)

* A front-end web app in [Python](/vote) which lets you vote between two options
* A [Redis](https://hub.docker.com/_/redis/) which collects new votes
* A [.NET](/worker/) worker which consumes votes and stores them in…
* A [Postgres](https://hub.docker.com/_/postgres/) database
* A [Node.js](/result) web app which shows the results of the voting in real time

## Notes

The voting application only accepts one vote per client browser. It does not register additional votes if a vote has already been submitted from a client.

This isn't an example of a properly architected perfectly designed distributed app... it's just a simple
example of the various types of pieces and languages you might see (queues, persistent data, etc), and how to
deal with them at a basic level.
