This guide walks you through installing a dev instance of Compass alongside a previously installed production instance.

# Why Dev
Having a Dev instance allows an admin to try out adding layers and themes without exposing them to the public site - being sure layer, metadata, and legend are all in place and displaying as expected prior to the reveal.

# Step 1: Install Compass
It is expected that you have an Ubuntu 18.04 LTS server with a running instance of Compass already installed. If you have not done this, please follow this guide first: [Install Compass](Install)

# Step 2: Clone the Repo
Since you already have COMPASS sitting at `/usr/local/apps/` and all of the helper scripts assume 'dev-compass', we can't just clone 'COMPASS' into apps without having a naming conflict. To avoid this, we'll clone into a temp directory, then rename and move the repo's root folder back into apps:
* `mkdir /usr/local/apps/dev`
* `cd /usr/local/apps/dev/`
* `git clone https://github.com/Ecotrust/COMPASS.git`
* `mv /usr/local/apps/dev/COMPASS/ /usr/local/apps/dev-compass`
* `cd /usr/local/apps/`
* `rm -r /usr/local/apps/dev/`

# Step 3: Create the Dev Database
The following steps will refer to `USERNAME` as a shorthand for the compass database user you created in the production Compass install. This does not have to be the same user, but if not, you will need to refer to those instructions to create a new DB user.
* create a new DB named 'compass_dev' (by default the production database is named 'compass')
   * `sudo -u postgres createdb -O USERNAME compass_dev`
* IF you are creating a database from scratch:
      * `sudo -u postgres psql -c "CREATE EXTENSION postgis; CREATE EXTENSION postgis_topology;" compass_dev`
      * From scratch you will need to perform some additional tasks after migration, including creating the 'public' user. See the 'Public Drawing' section of the production installation instructions for more info.
   * else, if you have another DB (perhaps your prod DB) you want to load in:
      * DUMP the template DB (we'll use the local 'compass' db in this case)
      * `sudo -u postgres pg_dump compass > /tmp/compass_dump.sql`
      * `sudo -u postgres psql compass_dev < /tmp/compass_dump.sql`
Add db user to pg_hba.conf:
* `vim /etc/postgresql/10/main/pg_hba.conf`
* add line to bottom:
   ```
   local   compass_dev    USERNAME                  trust
   ```
* save and close
* restart postgres: `sudo service postgresql restart`

# Step 4: Virtual Environment


