# Cyber News - Complete Multi-Container Deployment with Docker

# Overview

This repository provides an automated, containerized solution to build and spin up both the Frontend (React served via Nginx) and Backend (Node.js API) of the Cyber News application concurrently. Using Docker Compose, the whole ecosystem is deployed isolated from your local host setup.

# Table of Contents

  - [Prerequisites](#prerequisites)
  - [Configuration](#configuration)
    - [Docker Compose Variables](#docker-compose-variables)
  - [Deployment](#deployment)
    - [Docker Build and Run](#docker-build-and-run)
    - [Stopping Environment](#stopping-environment)

# Prerequisites

**Before you begin, ensure you have the following prerequisites:**

 - Docker Desktop installed and running on your machine
 - MongoDB Atlas cluster Network Access Whitelist set to `0.0.0.0/0` (Universal Access)

# Configuration

**Docker Compose Configuration**

Open the global `docker-compose.yml` file located at the root directory and update your backend database credentials directly inside the environment block:

```yaml
    environment:
      - PORT=3000
      - MONGODB_URI=mongodb+srv://your-username:your-password@cluster0.xxxx.mongodb.net/cyber_veille?retryWrites=true&w=majority

# Deployment

Docker Build and Run

To build the images (Alpine Linux Node environments and Nginx server) and launch the containers altogether, run the following command from the project root:

        docker compose up --build

Once the scripts are fully executed and operational:

    Access the Frontend web page at: http://localhost:5173

    Access the Backend REST API endpoint at: http://localhost:3000

Stopping Environment

To halt and remove all isolated active containers smoothly, execute:

        docker compose down

Happy containerizing !