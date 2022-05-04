# Development Environment & Using GitHub

This page highlights the installation of any needed software, the deployment of local changes, and how changes should be made and integrated with the GitHub workflow.

## Development Environment

Lorem ipsum

## Using GitHub

This GitHub project uses branch protection to minimize the possibility of messy merges. Please base all of your potential changes off of the ```develop``` branch. Make your own branches off of develop that follow the pattern of ```feature/my-feature-name-here```. By doing this, your changes can be merged back into ```develop``` which will be tested before being merged back into ```main``` for major releases. 

Here's some commands that may help:
```bash
# make a new branch from develop
git checkout develop
git checkout -b feature/<super-cool-feature>
```