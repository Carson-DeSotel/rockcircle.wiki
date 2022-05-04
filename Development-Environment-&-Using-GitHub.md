# Development Environment & Using GitHub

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

You can build the Docker image with the following command:
```bash
docker build -t rockcircle .
```

You can then run the Docker container with the following command:
```bash
docker run -dp 42069:42069 --name rockcircle rockcircle
``` 

## Using GitHub

This GitHub project uses branch protection to minimize the possibility of messy merges. Please base all of your potential changes off of the ```develop``` branch. Make your own branches off of develop that follow the pattern of ```feature/my-feature-name-here```. By doing this, your changes can be merged back into ```develop``` which will be tested before being merged back into ```main``` for major releases. 

Here's some commands that may help:
```bash
# make a new branch from develop
git checkout develop
git checkout -b feature/<super-cool-feature>
```