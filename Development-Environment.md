# Development Environment

This page highlights the installation of any needed software, the deployment of local changes, and how changes should be made and integrated with the GitHub workflow.

## Development Environment

### Prerequisites:
* [Python](https://www.python.org/downloads/)
* [Docker](https://docs.docker.com/get-docker/)
* [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

The project contains a ```requirements.txt``` file which details any additional Python libraries needed to run the project. 

Install these libraries with:
```bash
pip install -r requirements.txt
```

### Optional
* [DBeaver](https://dbeaver.io/)

## Using Docker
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

Both of these commands can be ran together with the following command:
```bash
docker compose up --build
```

## Using DBeaver
DBeaver is a tool that can be used to view the database and modify it. It provides another entry point into the database aside from the app itself.

When running the app locally, you can establish a DBeaver connection by setting up another PostgreSQL connection on ```localhost:5432```. This will allow you to view the database. Be sure to update frequently to see any changes.