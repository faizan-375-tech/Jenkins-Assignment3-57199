# CloudBridge Labs - Jenkins Assignment 3

CloudBridge Labs is a fictional software company used to demonstrate a single-file static website CI/CD workflow. The main branch contains index.html with embedded CSS and a visible release label.

## Prerequisites

- Windows 10/11 with Docker Desktop using Linux containers
- Local Jenkins controller with Pipeline, Git, Git client and dependencies enabled
- A GitHub repository and Git
- A local Nginx container

## Deployment

Jenkins checks out the main branch using its native Git step. It verifies that index.html exists, is non-empty and contains the required CloudBridge Labs heading. After verification, Jenkins copies only index.html into /var/jenkins_home/website using a temporary file and atomic rename. Nginx serves the website directory through a read-only mount. Identical files are skipped by the final pipeline.

- Jenkins: http://localhost:8080
- Expected website URL: http://localhost:9090

The Pipeline job is named Assignment3-Website-Deployment. Configure one trigger at a time: Build periodically (H/2 * * * *) or Poll SCM (* * * * *). Do not store credentials in the repository. GitHub Pages is not used for this lab.
