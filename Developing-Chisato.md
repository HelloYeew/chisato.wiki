Chisato include mainly 1 main app (this repositories) and 2 microservices which is:

- [Takina](https://github.com/HelloYeew/Takina) : osu! database and collection file processor
- collection processor : process message sent from Takina and update the database (The code is inside this repository)

## Start developing Chisato

This project required

- [Python 3.11](https://www.python.org/downloads/)
- [Poetry](https://python-poetry.org/docs/#installation)
- [Docker](https://docs.docker.com/get-docker/)
- [.NET 7](https://dotnet.microsoft.com/download/dotnet/7.0)

Since we use the microservice architecture, we also require the [Amazon S3](https://aws.amazon.com/s3/) to store the collection file so other microservice can access the file.

### Run the main app

Clone this repository

```bash
git clone https://github.com/HelloYeew/chisato.git
```

Running the RabbitMQ on Docker

```bash
docker run -d --hostname my-rabbit --name some-rabbit -p 5672:5672 -p 15672:15672 -e RABBITMQ_DEFAULT_USER=user -e RABBITMQ_DEFAULT_PASS=password rabbitmq:3-management
```

Copy `.env.example` to `.env` and fill the value

```bash
cat .env.example > .env
```

Install dependencies

```bash
poetry install
```

Migrate database

```bash
poetry run python manage.py migrate
```

Create new superuser

```bash
poetry run python manage.py createsuperuser
```

Run server

```bash
poetry run python manage.py runserver
```

If you want to stay in the poetry shell, you can run

```bash
poetry shell
```

## Run Takina

Takina is a microservice that process the osu! collection file and update the database.

Clone Takina repository

```bash
git clone https://github.com/HelloYeew/Takina.git
```

Copy `appsettins.Example.json` to `appsettings.json` and fill the value

```bash
cat appsettins.Example.json > appsettings.json
```

Run the project

```bash
cd Chisato.Takina
dotnet run -c Release
````

## Run collection processor

Collection processor is a microservice that process the message sent from Takina and update the database.

The code is inside this repository. You can run it by

```bash
poetry run python manage.py processbeatmap
```


## Essential command

Export `requirements.txt` from poetry

```bash
poetry export --without-hashes --format=requirements.txt > requirements.txt
```

Reprocess all latest backup of all user

```bash
poetry run python manage.py reprocess
```

Test importing the beatmapset
```bash
poetry run python manage.py importbeatmapset <beatmapset_id>
```