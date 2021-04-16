# Bullet dynamics
- [Cahier des charges](Specifications)
- [Schéma base de donnée](database_schema.pdf) (pdf)
- [Maquette](maquette)

## Server connection
- `ssh -p 1444 poweruser@bullet.srvz-webapp.he-arc.ch`

## Database connection
- `mysql -u$GROUPNAME -p$PASSWORD -h$MYSQL_HOST`

We did this fix: https://stackoverflow.com/questions/61649764/mysql-error-2026-ssl-connection-error-ubuntu-20-04

## Git procedure
- https://www.cyberciti.biz/faq/how-to-set-up-ssh-keys-on-linux-unix/
- `git status`, `git pull`, `git checkout dev` or `git checkout master`

## Backend procedure
- Create database admin : `(winpty) python manage.py createsuperuser`
- Launch server : `python manage.py runserver`
- Migrate new models : `python manage.py migrate`
- Migrate change in models : `python manage.py makemigrations`
- Seed with random datas : `python manage.py seed api --number=X`
- Flush database (including db admins) : `python manage.py flush`
### Avec Mysql
- Lancer le server mysql : C:\Program Files\MySQL\MySQL Server 8.0\bin> mysqld.exe --console (en mode admin sur windows)

## Frontend procedure
- Update package: `npm update`
- Dev: `npm run serve`
- Production: `npm run build`