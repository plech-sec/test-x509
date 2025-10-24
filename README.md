# X.509 Certificate Validation Environment for HTTP and DB Clients

This repository provides an environment for verifying the correctness of X.509 certificate validation for both HTTP and database clients.

## Environment Overview

The environment consists of the following components:

1. **nginx Server Instance**: A dedicated instance of nginx configured with hybrid TLS encryption, running on specific ports for both TLS and mTLS.
2. **Docker Containers**: Running a MariaDB database engine with two authentication plugin variants:
    - `mysql_native_password`
    - `auth_ed25519`

This setup allows for testing and verifying the correctness of X.509 certificate validation in both HTTP (via nginx) and database client (via MariaDB) environments.

## Prerequisites

Before running the environment, ensure that you have the following tools installed:

- Docker & Docker Compose
  - [Install Docker](https://docs.docker.com/get-docker/)
  - [Install Docker Compose](https://docs.docker.com/compose/install/)
- OpenSSL (for creating and managing certificates)
  - [Install OpenSSL](https://www.openssl.org/)

## Architecture

### 1. nginx Server with Hybrid TLS/mTLS
The nginx server is configured to handle:

- **TLS (Transport Layer Security)**: Secures HTTP traffic.
- **mTLS (Mutual TLS)**: Allows client authentication using certificates for added security.

### 2. MariaDB with Authentication Plugins
- **`mysql_native_password`**: The default authentication plugin used by MariaDB.
- **`auth_ed25519`**: An alternative authentication plugin for enhanced security, using the Ed25519 curve.

### 3. Docker Containers
All components (nginx and MariaDB) run inside Docker containers, making it easy to deploy and test in isolated environments.

## Run 
**Before starting, you must make appropriate changes to the configuration files.**

### 4. openssl-generator.sh 
 
```console
sudo chmod +x openssl-generator.sh
./openssl-generator.sh <hostname> <iso8601_extended_start_date> <iso8601_extended_end_date> 
```

### 5. docker-compose 

```console
sudo docker-compose up -d
```
launching a "clean" environment

```console
sudo docker system prune -a -f --volumes
``` 

### 6. Example database connection

![Alt text](screenshots/tlsv12.png)
![Alt text](screenshots/tlsv13.png)
