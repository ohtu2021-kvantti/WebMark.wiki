# Production deployment checklist
## Performance
Set DEBUG to False in settings.py or .env

Use a real web server like Gunicorn

Increase free disk space allocated to RabbitMQ from 50 Mb to 1Gb.

Django won't serve static files with DEBUG=False. These need to be collected with 
```
python manage.py collectstatic
```
and served using some other method.
## Security
SECRET_KEY in .env

Change default RabbitMQ username and password

Gunicorn wants to run behind HTTP proxy server (nginx recommended)

Block /handleResult using nginx

Running benchmark in a separate Docker host

Setting up HTTPS
## General
1. Copy the [`.env.example`](https://github.com/ohtu2021-kvantti/WebMark/blob/main/.env.example) file to a new `.env` file. Inside the `.env` file put a long random string as a value for API_KEY (changing _replace_me_). Example:
```
API_KEY=zaCELgL.0imfnc8mVLWwsAawjYr4Rx-Af50DDqtlx
```
2. _extra steps here_
3. Run
```
sudo docker-compose up --build
```
to start the web server. Commands like `sudo docker-compose run web python manage.py makemigrations`, `sudo docker-compose run web python manage.py migrate`, `sudo docker-compose down`, etc. work the same way they would run locally.

## Sources

https://docs.djangoproject.com/en/3.2/howto/deployment/checklist/

https://docs.djangoproject.com/en/3.2/howto/static-files/deployment/

https://www.rabbitmq.com/production-checklist.html

https://gunicorn.org/#deployment