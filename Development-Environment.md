# Development Environment

This page highlights the installation of any needed software, the deployment of local changes, and how changes should be made and integrated with the GitHub workflow.

## Development Environment

### Prerequisites:
* [Python](https://www.python.org/downloads/)
* [Docker](https://docs.docker.com/get-docker/)
* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

To install Flask, you can run the following command from a terminal (assuming you have Python installed already):
```bash
pip install flask
``` 

### Using Docker
Docker is the primary deployment tool. By using Docker, we can limit the amount of packages needed to configure and install on your personal machine while also ensuring the project remains portable across different operating systems. 

As of the migration to PostgreSQL, docker-compose is the preferred build tool.

You can build the Docker image with the following command:
```bash
docker compose build
```

You can then run the Docker container with the following command:
```bash
docker compose up
``` 

Both of these commands can be ran together with
```bash
docker compose up --build
```