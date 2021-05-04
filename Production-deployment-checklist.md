## Production deployment checklist

There are a few things that need to be done to deploy the project to the real world.
There is a "production-ready" docker-compose.yml available [here](https://github.com/ohtu2021-kvantti/WebMark/blob/main/docker-compose-staging.yml) that does a few things:
* DEBUG has been set to False in settings.py.
* A real web server (Gunicorn) is used instead of Django's development server.
* A reverse proxy (nginx) has been set up.
* Static files are served by nginx for better performance. Static files are collected on start-up with `python manage.py collectstatic` and shared with volumes.
* Access to `/handleResult` has been blocked from the internet.
* Default RabbitMQ username and password has been changed.
* Free disk space allocated to RabbitMQ has been increased from 50 Mb to 1Gb. This has been recommended in RabbitMQ documentation [here](https://www.rabbitmq.com/production-checklist.html).

All the environment variables should be provided by a `.env` file. An example file can be found [here](https://github.com/ohtu2021-kvantti/WebMark/blob/main/.env.example). All password-like fields in `.env` should be replaced with long random strings.

The production configuration can be started like this:
```
sudo docker-compose -f docker-compose-prod up
```
Commands like 
```
sudo docker-compose -f docker-compose-prod run web python manage.py makemigrations
```
and 
```
sudo docker-compose -f docker-compose-prod run web python manage.py migrate
```
and
```
sudo docker-compose -f docker-compose-prod down
```
also work normally.

Obviously all of this assumes that the production environment is similar to the staging server. That is, it is a server with Docker and Docker Compose installed. In that case, it should be easy enough to also set up [Watchtower](https://github.com/containrrr/watchtower) to pull new Docker images for updates. There are also "production-ready" Dockerfiles [here](https://github.com/ohtu2021-kvantti/WebMark/blob/main/Dockerfile-prod) and [here](https://github.com/ohtu2021-kvantti/WebMark/blob/main/BenchMark/Dockerfile-prod) for web server and benchmarking environment respectively. Those can be used to create containers that do not run as root.

Of course, all of this is probably not directly usable but hopefully it's an useful starting point.

Things that have not been done:
* Setting up HTTPS (because that requires a domain).
* Running benchmarks on a separate machine for better security.

## Sources

https://docs.djangoproject.com/en/3.2/howto/deployment/checklist/

https://docs.djangoproject.com/en/3.2/howto/static-files/deployment/

https://www.rabbitmq.com/production-checklist.html

https://gunicorn.org/#deployment