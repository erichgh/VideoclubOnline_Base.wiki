# Instrucciones de despliegue de la aplicación

### Instalación previa

En el desarrollo de la página web, se han instalado los siguientes paquetes, por lo que es recomendable instalarlos en caso de querer lanzar la aplicacion

sudo apt-get install postgresql apache2 libpython3-dev phppgadmin pgadmin3 firefox xsltproc libxml2-utils python3 python3-pip libapache2-mod-wsgi-py3 python3-flask jq python3-virtualenv python3-sqlalchemy python3-flask-sqlalchemy python3-sqlalchemy-utils python3-psycopg2

### Despliegue de la aplicación

Para desplegar la aplicación, tenemos que ejecutar los siguientes comandos en la carpeta raiz del proyecto:

#### Primera vez que ejecutamos:

 - virtualenv -p python3 si1pyenv
 - source si1pyenv/bin/activate
 - pip3 install Flask SQLAlchemy Flask-SQLAlchemy SQLAlchemy-Utils
 - pip3 install psycopg2 itsdangerous Flask-Session
 - python3 -m app
 - deactivate

#### Sucesivas ejecuciones:

 - source si1pyenv/bin/activate
 - python3 -m app
