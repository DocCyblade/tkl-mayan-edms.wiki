=========
Starting Source Taken from:
https://mayan.readthedocs.io/en/latest/topics/deploying.html


Posted here for my use in getting a TKL up and running

***


Install on TKL PostgreSQL v14.1
===============

These instruction are for TKL PostgreSQL v14.1. MayanEDMS is a Django Web Framework Application written in python

Additional Software Needed for MayanEDMS

* PIP (Used to install MayanEDMS and other requirements)
	* The PyPA recommended tool for installing Python packages.
	* More Info: https://pip.pypa.io/en/stable/

* Virtualenv (Used to install MayanEDMS in an isolated environment)
	* virtualenv is a tool to create isolated Python environments.
	* More Info: https://virtualenv.pypa.io/en/stable/

* Django (Python Web Framework that MayanEDMS is built on)
	* Django is a high-level Python Web framework that encourages rapid development and clean, pragmatic design.
	* More Info: https://www.djangoproject.com
	
* uWSGI (Application stack that connects the MayanEDMS Django python framework to Nginx)
	* The uWSGI project aims at developing a full stack for building hosting services.
	* More Info: https://uwsgi-docs.readthedocs.io/en/latest/

* Nginx (Used to host the application)
	* Very Fast Web Server / Reverse Proxy
	* More info: http://nginx.org/en/

* Celery (Job Queue)
	* Celery is an asynchronous task queue/job queue based on distributed message passing
	* More Info: http://www.celeryproject.org	

* Redis (Used as a backend for Celery)
	* Redis is an open source (BSD licensed), in-memory data structure store, used as database, cache and message broker.
	* More Info: http://redis.io

* Supervisor (Process monitoring)
	* Supervisor is a client/server system that allows its users to control a number of processes on UNIX-like operating systems
	* More Info: http://supervisord.org/introduction.html

* PoastgreSQL (Backend Database)
	* PostgreSQL is a powerful, open source object-relational database system.
	* More Info: https://www.postgresql.org/about/


***

At this point, it is assumed that you have a running default settings TurnKey Linux PostgreSQL v14.1 appliance 

***


Stop/disable all web services (otherwise nginx will not install):
    
    service lighted stop


Install all system dependencies::

    apt-get install nginx supervisor redis-server postgresql \
    libpq-dev libjpeg-dev libmagic1 libpng-dev libreoffice \
    libtiff-dev gcc ghostscript gpgv python-dev python-virtualenv \
    tesseract-ocr unpaper poppler-utils python-pip -y


Upgrade python-virtualenv:: (Not sure why, but virtualenv does not work until you upgrade it)

    pip install --upgrade virtualenv


***

Change to the directory where the project will be deployed::

    cd /usr/share

Create the Python virtual environment for the installation::

    virtualenv mayan-edms

Activate the virtualenv::

    source mayan-edms/bin/activate

Install Mayan EDMS from PyPI::

    pip install mayan-edms

Install the Python client for PostgreSQL, Redis, and uWSGI::

    pip install psycopg2 redis uwsgi

***

Create the database for the installation::

    createuser -P mayan  (provide password)
    createdb -O mayan mayan


Create the directory for the log files::

    mkdir /var/log/mayan

Change the current directory to be the one of the installation::

    cd mayan-edms

Make a convenience symbolic link::

    ln -s lib/python2.7/site-packages/mayan .

Create an initial settings file::

    mayan-edms.py createsettings

Append the following to the ``mayan/settings/local.py`` file, paying attention to replace the ``PASSWORD`` value::

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2',
            'NAME': 'mayan',
            'USER': 'mayan',
            'PASSWORD': '<password used when creating postgreSQL user>',
            'HOST': 'localhost',
            'PORT': '5432',
        }
    }

    BROKER_URL = 'redis://127.0.0.1:6379/0'
    CELERY_RESULT_BACKEND = 'redis://127.0.0.1:6379/0'

Migrate the database or initialize the project::

    mayan-edms.py initialsetup

***

Disable the default NGINX site::

    rm /etc/nginx/sites-enabled/default

Create a ``uwsgi.ini`` file with the following contents::

    [uwsgi]
    chdir = /usr/share/mayan-edms/lib/python2.7/site-packages/mayan
    chmod-socket = 664
    chown-socket = www-data:www-data
    env = DJANGO_SETTINGS_MODULE=mayan.settings.production
    gid = www-data
    logto = /var/log/uwsgi/%n.log
    pythonpath = /usr/share/mayan-edms/lib/python2.7/site-packages
    master = True
    max-requests = 5000
    socket = /usr/share/mayan-edms/uwsgi.sock
    uid = www-data
    vacuum = True
    wsgi-file = /usr/share/mayan-edms/lib/python2.7/site-packages/mayan/wsgi.py

Create the directory for the uWSGI log files::

    mkdir /var/log/uwsgi

Create the NGINX site file for Mayan EDMS, ``/etc/nginx/sites-available/mayan``::

    server {
        listen 80;
        server_name localhost;

        location / {
            include uwsgi_params;
            uwsgi_pass unix:/usr/share/mayan-edms/uwsgi.sock;

            client_max_body_size 30M;  # Increse if your plan to upload bigger documents
            proxy_read_timeout 30s;  # Increase if your document uploads take more than 30 seconds
        }

        location /static {
            alias /usr/share/mayan-edms/mayan/media/static;
            expires 1h;
        }

        location /favicon.ico {
            alias /usr/share/mayan-edms/mayan/media/static/appearance/images/favicon.ico;
            expires 1h;
        }
    }

Enable the NGINX site for Mayan EDMS::

    ln -s /etc/nginx/sites-available/mayan /etc/nginx/sites-enabled/

***

Create the supervisor file for the uWSGI process, ``/etc/supervisor/conf.d/mayan-uwsgi.conf``::

    [program:mayan-uwsgi]
    command = /usr/share/mayan-edms/bin/uwsgi --ini /usr/share/mayan-edms/uwsgi.ini
    user = root
    autostart = true
    autorestart = true
    redirect_stderr = true

Create the supervisor file for the Celery worker, ``/etc/supervisor/conf.d/mayan-celery.conf``::

    [program:mayan-worker]
    command = /usr/share/mayan-edms/bin/python /usr/share/mayan-edms/bin/mayan-edms.py celery --settings=mayan.settings.production worker -Ofair -l ERROR
    directory = /usr/share/mayan-edms
    user = www-data
    stdout_logfile = /var/log/mayan/worker-stdout.log
    stderr_logfile = /var/log/mayan/worker-stderr.log
    autostart = true
    autorestart = true
    startsecs = 10
    stopwaitsecs = 10
    killasgroup = true
    priority = 998

    [program:mayan-beat]
    command = /usr/share/mayan-edms/bin/python /usr/share/mayan-edms/bin/mayan-edms.py celery --settings=mayan.settings.production beat -l ERROR
    directory = /usr/share/mayan-edms
    user = www-data
    numprocs = 1
    stdout_logfile = /var/log/mayan/beat-stdout.log
    stderr_logfile = /var/log/mayan/beat-stderr.log
    autostart = true
    autorestart = true
    startsecs = 10
    stopwaitsecs = 1
    killasgroup = true
    priority = 998

***

Collect the static files::

    mayan-edms.py collectstatic --noinput

***

Make the installation directory readable and writable by the webserver user::

    chown www-data:www-data /usr/share/mayan-edms -R

***

Restart the services::

    /etc/init.d/nginx restart
    /etc/init.d/supervisor restart
    
    
***

You should now be able to login with your browser at `http://your-ip-here`
