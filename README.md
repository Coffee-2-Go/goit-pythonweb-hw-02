# Tier 2. Module 6 - Fullstack Web Development with Python

## Topic 2. Homework - Docker Technology Basics

### Local launch

- `git clone https://github.com/Coffee-2-Go/goit-pythonweb-hw-02`
- `cd goit-pythonweb-hw-02`
- rename `.env.example` to `.env`, set your environment variable values
- `docker-compose up --build`
- open [localhost:8000](http://localhost:8000/)

### Result

![Web App Main Page](./readme_img/result.png)

### Technical task

it is necessary to clone the FastAPI application, configure it and run it in a Docker container. After that, check the correct operation of the application and ensure a successful connection to the database.

1. Using the `git clone` command, clone the repository at https://github.com/GoIT-Python-Web/FullStack-Web-Development-hw2. Change to the cloned directory.

2. Create a `Dockerfile` with instructions for creating a Docker image of the application.

**WARNING! Use Python version 3.10 for the app to work properly**

3. Write `docker-compose.yaml` with configuration for the application and PostgreSQL.

4. Use Docker Compose to build the environment, `docker-compose up` command to start the environment.

Make changes to the `SQLALCHEMY_DATABASE_URL` database connection string: it is located in the `\\conf\\db.py` file. Instead of `localhost`, paste the PostgreSQL service name from your `docker-compose.yaml` file.

```Python
SQLALCHEMY_DATABASE_URL = f"postgresql+psycopg2://postgres:567234@localhost:5432/hw02"
```

When you use Docker Compose, each service (container) has its own network, and they usually cannot reach each other using `localhost`. Instead, you should use the service name as the hostname.

5. Check the functionality of the application and the availability of the database.
