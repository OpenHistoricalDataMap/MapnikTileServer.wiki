# Create Mapnik Style XML

Convert the `project.mml` from `openstreetmap-carto` into a mapnik configuration XML.

This is useful when `openstreetmap-carto` is updated and it should implemented into the MapnikTileServer.

To execute the command, use:

```bash
$ docker-compose -f local.yml run --rm django python manage.py create_sytle_xml
```

This command will create a new mapnik `sytle.xml` with `carto`. Only useful when
debugging `project.mml`.
