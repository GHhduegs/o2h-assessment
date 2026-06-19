# o2h DevOps Assessment

## Candidate

Yuvaraju

## Tasks Completed

* Git & GitHub
* Linux Commands
* Dockerization
* CI/CD Workflow
* Troubleshooting Scenarios
* Bash Script Automation

## Application

A simple Node.js Express application that displays:

```text
Hello from o2h DevOps Assessment
```

## Homepage Feature

Homepage branch created successfully.

---

## Scenario 1: Docker Container Exits Immediately After Startup

### Possible Reasons

* Application crashes on startup
* Wrong command in Dockerfile
* Missing dependencies
* Port configuration issues
* Environment variables not set

### How to Debug

```bash
docker ps -a
docker logs <container_id>
docker run -it o2h-app sh
```

### Check

* Application logs
* Dockerfile CMD instruction
* Installed dependencies
* Port configuration

---

## Scenario 2: Application Works Locally but Not on Server

### What Will You Check?

* Server firewall rules
* Port accessibility
* Application configuration
* Docker container status
* Network connectivity

### How Will You Identify the Issue?

```bash
docker ps
docker logs <container_id>
curl http://localhost:3000
netstat -an
```

### Verify

* Container is running
* Port is exposed
* Application logs show no errors
* Server allows incoming traffic
