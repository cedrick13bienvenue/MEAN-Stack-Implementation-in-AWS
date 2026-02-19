# MEAN Stack Implementation on AWS

## Project Overview

This project involves the deployment of a **MEAN Stack** (MongoDB, Express, Angular, Node.js) web application on an AWS EC2 instance. The architecture consists of an Angular frontend communicating with a Node.js/Express backend, which performs CRUD operations on a MongoDB database stored locally on the server.

---

## Phase 1: Backend Configuration (Node.js)

### 1.1 Node.js Installation

Update the Ubuntu package manager and install Node.js using the Nodesource PPA to ensure compatibility with modern Express routes.

```bash
sudo apt update
sudo apt upgrade
sudo apt -y install curl dirmngr apt-transport-https lsb-release ca-certificates
curl -sL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

```

> **Expected Output:** Running `node -v` should display the installed version (v18.x).

---