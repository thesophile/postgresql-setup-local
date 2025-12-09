# postgresql-setup-local

## 1.Install Postgres + dev libs

```
sudo apt update
sudo apt install postgresql postgresql-contrib libpq-dev # for Django DB driver (dev)
pip install psycopg2-binary
```

## 2.Start and enable service
```
sudo systemctl enable --now postgresql
sudo systemctl status postgresql   # confirm it's active
```

## 3.Create DB user and database (replace myuser/mydb)
```
sudo -u postgres createuser -P myuser   # it'll ask for password
sudo -u postgres createdb -O myuser mydb
```

Or via psql:

```
sudo -u postgres psql -c "CREATE USER myuser WITH PASSWORD 'secret';"
sudo -u postgres psql -c "CREATE DATABASE mydb OWNER myuser;"
```

Quick check
```
sudo -u postgres psql -c '\l'   # lists DBs
sudo -u postgres psql -c '\du'  # lists roles
```

## 4.Update Django settings.py (example)

```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'mydb',
        'USER': 'myuser',
        'PASSWORD': 'secret',
        'HOST': 'localhost',   # or '' to use unix socket
        'PORT': '5432',
    }
}
```

If you prefer sockets (no TCP): set HOST = ''.

## 5.Run migrations & server

```
python manage.py migrate
python manage.py runserver
```
