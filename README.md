
# DevOps Capstone Project – Account Microservice

![Build Status](https://github.com/Apurv-Jankar/devops-capstone-project/actions/workflows/ci-build.yaml/badge.svg)

IBM DevOps and Software Engineering Professional Certificate


This repository contains my implementation of the DevOps Capstone Project, completed as part of the IBM DevOps and Software Engineering Professional Certificate.

The project focuses on developing and testing a RESTful microservice for managing customer account information. It also provides practical experience with software development, database integration, automated testing, containerization, and DevOps practices.

Project Overview

The main objective of this project is to build an Account Management microservice using Python and Flask, with PostgreSQL as the database.

The application provides REST API operations to create, retrieve, update, delete, and list customer account records.

Throughout this project, I applied Test-Driven Development (TDD) principles and worked with tools and practices used in modern DevOps environments.

Technologies Used
Python – Application development
Flask – REST API development
PostgreSQL – Database management
SQLAlchemy – Database integration and ORM
Docker – Containerization and database environment
Kubernetes – Container orchestration
Tekton – CI/CD pipeline tooling
Pytest – Automated testing
Git & GitHub – Version control and source code management
Key Features
Create new customer accounts.
Retrieve account information.
Update existing account details.
Delete customer accounts.
List all available accounts.
Store account information using PostgreSQL.
Handle API requests and responses using Flask.
Test application functionality using automated tests.
Follow Test-Driven Development practices.
Work with containerized development environments.
Project Structure
text
devops-capstone-project/
│
├── service/
│   ├── common/
│   ├── config.py
│   ├── models.py
│   └── routes.py
│
├── tests/
│   ├── factories.py
│   ├── test_cli_commands.py
│   ├── test_models.py
│   └── test_routes.py
│
├── deploy/
├── tekton/
├── bin/
│
├── .devcontainer/
├── Makefile
├── requirements.txt
├── setup.cfg
├── LICENSE
└── README.md

Account Data Model

The application uses an Account model to store customer information.

Field	Data Type	Description
id	Integer	Unique account identifier
name	String	Customer name
email	String	Customer email address
address	String	Customer address
phone_number	String	Customer phone number (optional)
date_joined	Date	Account registration date
REST API Operations

The microservice supports the following account management operations:

HTTP Method	Operation	Description
POST	Create	Creates a new account
GET	Read	Retrieves account information
GET	List	Retrieves all accounts
PUT	Update	Updates an existing account
DELETE	Delete	Removes an account

The exact API endpoint paths and request formats are defined in service/routes.py.

Development Environment Setup

The project was designed to work with the IBM Skills Network Cloud IDE environment.

1. Clone the repository
bash
git clone https://github.com/Apurv-Jankar/devops-capstone-project.git

cd devops-capstone-project

2. Initialize the development environment

Source the setup script:

bash
source bin/setup.sh


This prepares the Python development environment and activates the virtual environment.

3. Install dependencies

If dependencies need to be installed separately, run:

bash
make install

4. Start the PostgreSQL database

Start the PostgreSQL Docker container using:

bash
make db


Verify that the container is running:

bash
docker ps

Testing

Testing is an important part of this project.

I used automated tests to verify the functionality of the application, including database models, REST API routes, and CLI commands.

The project follows Test-Driven Development (TDD), where tests are written to validate expected behavior before implementing the corresponding functionality.

The testing objective for this capstone is to maintain at least 95% code coverage.

To execute the test suite, use:

bash
nosetests

Kubernetes and CI/CD Development

The repository also provides configuration and tooling for local Kubernetes and Tekton development.

The following commands are available for setting up the local development environment:

1. Create a local Kubernetes cluster

bash
make cluster


2. Install Tekton

bash
make tekton


3. Install the required ClusterTasks

bash
make clustertasks


These commands are intended for the supported local development environment and help provide a foundation for working with Kubernetes and Tekton.

Learning Outcomes

Through this project, I gained practical experience in:

Building RESTful APIs using Python and Flask.
Working with relational databases and PostgreSQL.
Implementing CRUD operations in a microservice.
Writing and executing automated unit tests.
Applying Test-Driven Development principles.
Working with Docker and containerized applications.
Understanding Kubernetes and CI/CD concepts.
Managing source code using Git and GitHub.
Author

Apurv Jankar

GitHub: @Apurv-Jankar

Acknowledgements

I would like to thank IBM and the Skills Network team for providing the learning resources and project guidance through the IBM DevOps and Software Engineering Professional Certificate.

This project is part of the DevOps Capstone assignment.

License

This project is licensed under the Apache License 2.0. See the LICENSE file for details.
