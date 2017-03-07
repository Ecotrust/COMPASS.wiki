# Installing COMPASS

## Dependencies
* git
* vagrant

## VM Setup
* Check out the code
* Create and update mp/settings_local.py
  * MEDIA_ROOT = '/home/vagrant/marine-planner/media' 
  * MEDIA_URL = '/media/'
  * SOCKET_URL = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_KEY = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_SECRET = ''
  * ADMIN_MEDIA_PATH = '/home/vagrant/.virtualenvs/marine-planner/lib/python2.7/site-packages/django/contrib/admin/static/admin/'
* `vagrant up`
  * (ignore) Exceptions: Exception: Your MEDIA_ROOT setting has to be a directory other than your madrona or project media folder!
  * Likely this will choke on not being able to find ElementTree
    * Copy ElementTree libraries from a live source
    * run `vagrant provision`
* `vagrant ssh`
  * `dj syncdb`
    * create superuser now
  * `dj migrate`
  * ~~`dj loaddata data_manager/fixtures/ofr_data_manager.json`~~ [ dj is alias for `python manage.py` ]
  * ~~`dj loaddata mp-settings/fixtures/ofr_mp_settings.json`~~
  * `dj loaddata ../mp/fixtures/project_settings.json`
  * `dj loaddata ../mp/fixtures/layer_data_proxy.json`
* `dj site localhost:8000`
* `dj createsuperuser`
* `djrun` [ same as `python manage.py runserver 0.0.0.0:8000` ]
* Point a browser at http://localhost:8000

## Independent Server Setup
* install:
  * git
  * python-dev
  * python-pip
  * python-virtualenv
  * postgresql-9.3
  * postgresql-9.3-postgis-2.1
  * postgresql-server-dev-9.3
  * libjpeg-dev

* Check out the code into /usr/local/apps/
* Create and update mp/settings_local.py
  * SECRET_KEY = [something new]
  * DATABASES 
    * 'NAME': 'compass'
    * 'USER': 'compassdbuser'
  * MEDIA_ROOT = '/usr/local/apps/COMPASS/mediaroot/' 
  * MEDIA_URL = '/media/'
  * SOCKET_URL = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_KEY = ''
  * SOCIAL_AUTH_GOOGLE_PLUS_SECRET = ''
  * ADMIN_MEDIA_PATH = '/usr/local/apps/COMPASS/odfw-env/python2.7/site-packages/django/contrib/admin/static/admin/'


`cp /usr/local/apps/COMPASS/scripts/compass_provision.sh.template /usr/local/apps/COMPASS/scripts/compass_provision.sh`

`chmod +x /usr/local/apps/COMPASS/scripts/compass_provision.sh`

`vim /usr/local/apps/COMPASS/scripts/compass_provision.sh`
  * DBUSER="compassdbuser"          <--- SET THIS
  * USER="username"                 <--- SET THIS
  * PROJECT_NAME="COMPASS"
  * PROJECT_DIR=/usr/local/apps/COMPASS/mp
  * VIRTUALENV_DIR=/usr/local/apps/COMPASS/odfw-env
  * APP_DB_NAME="compass"

`sudo su postgres`

`createuser -P compassdbuser` <- from settings above, same with pw

`exit`

Add db user to pg_hba.conf:
* `vim /etc/postgresql/9.3/main/pg_hba.conf`
* add lines:
  * `host    dbname(or 'all')    compassdbuser    127.0.0.1/32  trust`   
  * `host    dbname(or 'all)     compassdbuser    ::1/128       trust`
* save and close
* restart postgres: `sudo service postgresql restart`

`sudo /usr/local/apps/COMPASS/scripts/compass_provision.sh`

`sudo chown -R {username} /usr/local/apps/COMPASS/mp/logs/`

`dj syncdb`

`dj migrate`

`dj install_media`

`dj loaddata /usr/local/apps/COMPASS/mp/fixtures/layer-data.json`

`dj loaddata /usr/local/apps/COMPASS/mp/fixtures/project-settings.json`

use `djrun` to test that things are working as expected

## Installing on NGINX/uWSGI 
For reference [go here](http://uwsgi-docs.readthedocs.org/en/latest/tutorials/Django_and_nginx.html)

From inside your virualenv:
* `sudo apt-get install libpcre3 libpcre3-dev`
* `apt-get install uwsgi uwsgi-plugin-python`
* `pip install uwsgi`
* test uwsgi install with `uwsgi --http :8000 --wsgi-file /usr/local/apps/COMPASS/mp/wsgi.py`
* `sudo apt-get install nginx`
* `sudo cp /usr/local/apps/COMPASS/deploy/compass.conf /etc/nginx/sites-available/compass`
* `sudo rm /etc/nginx/sites-enabled/default`
* `sudo ln -s /etc/nginx/sites-available/compass /etc/nginx/sites-enabled/compass`
* `sudo service nginx (re)start`
* copy relevant content from deploy/rc.local.template to /etc/rc.local to run uwsgi ini (deploy/compass_uwsgi.ini) on boot
* `sudo chmod 777 /usr/local/apps/COMPASS/mp/logs/main.log` <- TODO: make this not necessary
* `sudo reboot`
* In a few minutes, test your URL in a browser to see that everything came up as expected

## PUBLIC DRAWING
If you are intending to allow public drawing on your install, you will want to follow these additional steps:
* get fetch/merge
* the scenarios/migrations/0003_auto__del... file does not seem to play well. Grab the version on the ODFW production server
* manage.py syncdb, migrate, and install_media
* In the admin, create a user with username 'public'
* chown www-data the following directories:
  * media/extracted/
  * media/planning_unit_sql/
  * mediaroot/csvs/
* Use the admin hex-import script to import new base data
* Be sure that you have the correct species lookups (manage.py import_report_lookups)
* Set a cron job to clean out the mediaroot/csvs/ directory
* Set settings_local.py with `PUBLIC_CSV_DIR = '/home/vagrant/marine-planner/mediaroot/csvs/'` or similar
* Be sure to install the public-drawing branch of Madrona in your environment
