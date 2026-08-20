# Docker Basic Project 1 - Nginx Web Server

## Project Overview

This is a beginner-level Docker project that demonstrates how to containerize a simple HTML website using Nginx.

The project uses a Dockerfile to create a Docker image from the official Nginx image and runs the website inside a Docker container.

## Architecture

```text
User Browser
     |
     | HTTP :8080
     v
AWS EC2 Instance
     |
     v
Docker Container
     |
     | Port 80
     v
Nginx Web Server
     |
     v
index.html
