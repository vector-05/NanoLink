<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# NanoLink
## URL Shortener System Design

**Project Link:** [View Project](https://nextwork.ai/projects/02a35a5b-1d8b-43ee-9982-6ceef44145e5)

**Author:** Raghav Mathur

---

![](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/02a35a5b-1d8b-43ee-9982-6ceef44145e5_kqswhxb2)

## Project Overview

### What we're building and why

In this project, I'm building a URL shortener, both learning and implementing my theoretical system design skills.

## Setting Up the Environment

### Environment setup goals

In this step, I'm setting up my project folder to work on, install docker desktop to run services as containers and install cursor as IDE.

![Setting Up the Environment](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/02a35a5b-1d8b-43ee-9982-6ceef44145e5_qj4lc3tb)

### The three core services

The three services are... The first is an API service that handles incoming requests... The second service is a database which stores the mapping between long URLs and their shorter versions... The third service is a redis in-memory cache which provides faster cache access to frequently accessed URLs.

## Designing the System Architecture

### Architecture design goals

In this step, I'm creating the infrastructure files that define how these services are built, connected and started so that I can create the basic skeletal infra structure of this project to work and develop the application on.

![Designing the System Architecture](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/02a35a5b-1d8b-43ee-9982-6ceef44145e5_pnungqem)

### Services defined in docker-compose.yml

The three services are web app, the postgres database and the redis cache... Each one handles the web application service, the postgres database and the redis cache service respectively.

![Designing the System Architecture](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/02a35a5b-1d8b-43ee-9982-6ceef44145e5_ymp8agg2)

### Infrastructure file deep dive

I chose requirements.txt. Its role is to list all the dependencies required for the app. It tells docker to install these dependencies before running any scripts.\
Dockerfile tells Docker the steps to create and run the app container\
init.sql automatically executes and creates the db table for storage when docker container runs

## Building the URL Shortener Logic

### Application logic goals

In this step, I'm writing the code for the python file app.py which will handle voth jobs of URL shortener and redirecting incoming requests to respective long URLs

### The URL shortening flow

When a long URL hits /shorten, the app first run the shorten\_url function. It converts the json format into python readable format, storing it in data. Then it performs a data check to ensure the incoming request is not empty and includes the url field. then extracts the url, connects to the postgres server using get\_db function. It stores the new long URL, auto-increments the id, and then fetchs the id of the currently inserted URL. It then uses the Base62 encoding to encode the URL, sets it in the cache for fater redirects then it returns the request in JSON format with a 201 (resource created) message.

![Building the URL Shortener Logic](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/02a35a5b-1d8b-43ee-9982-6ceef44145e5_seusouy2)

### Handling redirect lookups

When someone visits a short URL, the app first checks if the short code is present in the redis cache. If it hits it logs cache hit and returns the log url. If that misses, it logs cache miss, then queries the database for the long URL using the id which it calculates using Base62\_decode of the short id. If not present it return 404 error else it stores the long\_url, sets it in the cache for next time and finally return the long\_url with 302 status code.

## Launching and Verifying the System

### Launch goals

In this step, I'm starting the docker container so that I can run the app locally

![Launching and Verifying the System](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/02a35a5b-1d8b-43ee-9982-6ceef44145e5_3w4aoken)

### Health endpoint response

When I ran curl http://localhost:5000/health I saw {"Status":"healthy"}

## Testing and Observing the System

### Testing goals

In this step, I'm testing the short url service so that I can observe how it works and fucntions.

### Redis cache flush behavior

After flushing Redis, the app had to fetch the url from the db instead of the redis cache

## Implementing Rate Limiting with Redis

![Implementing Rate Limiting with Redis](https://nextwork.ai/easygoing_navy_joyful_kaki/uploads/02a35a5b-1d8b-43ee-9982-6ceef44145e5_i71om2um)

### Why Redis excels at rate limiting

In this project extension, Redis is better for rate limiting because since every request first hits the redis cache, and redis has atomic counters that can correctly implment rate limiting avoiding the issue of counter increment by two separate services simultaneously

## Reflections and Key Takeaways

### Tools and concepts learned

The key tools I used include python flask, docker, redis, postgres. Key concepts I learnt include url shortener design, docker containers, redis cache, rate limiting

### Time and challenges

This project took me approximately 3 hours. The most challenging part was understanding the logic code of how the service actually functions.

### Final thoughts

I did this project today to learn how to implement theoritical system design concepts that I have learnt like URL shortener into practical projects.

