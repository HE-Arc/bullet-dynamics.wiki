# Bullet dynamics
- [Cahier des charges](Specifications)
- [Schéma base de donnée](database_schema.pdf) (pdf)
- [Maquette](maquette)

## Server connection
- `ssh -p 1444 poweruser@bullet.srvz-webapp.he-arc.ch`

## Backend procedure
- `python manage.py migrate`
- `python manage.py seed`
- `python manage.py run server`

## Frontend procedure
- Dev: `npm run serve`
- Production: `npm run build`