# Set indexes to database

To speedup the tile rendering, set indexes on the osm tables.::

```bash
$ docker-compose -f local.yml run --rm django python manage.py set_indexes
```
