# Intro

The MapntikTileServer is a time sensitive mapnik based Tile-Server for
[OpenStreetMap](https://www.openstreetmap.org/) and [Open Historical Data Map](http://www.ohdm.net/).
Written in python with the web framework [Django](https://www.djangoproject.com/) and
the official [OpenStreetMap](https://www.openstreetmap.org/) style sheets.

![MapntikTileServer Frontend](_static/ohdm2mapnik-bremen-2020.png)

## What is a tile?

A tile is a part of a map. On each zoom level, the map is split into zoom^4 map parts (tiles). On zoomlevel 0, the world map equals one tile. On each consecutive zoomlevel, the number of tiles is multiplied by four.

![Tile](_static/tms/tms.png)

## What is a Tile-Server?

A Tile-Server is a web service which handle user request over the `HTTP` / `HTTPS`
protocol. A user request is defined over the request URL and contains the requested date and position.
The Tile-Server send a single tile as a response.
a single tile of a map.

![Tile-Server overview](_static/tile-server/tile-server-task.png)

![tiles of a map](_static/tile-server/map.png)

There are some JavaScript libraries, which can handle Tile-Server request and
merge each tile to a map. The two most common libraries are [Leaflet](https://leafletjs.com/)
and [OpenLayers](https://openlayers.org/).

## MapntikTileServer vs other Tile-Servers

The main difference is, that this can handle time request. So you
can request a map of a specific date. To handle date specific request,
the project [openstreetmap-carto](https://github.com/gravitystorm/openstreetmap-carto/)
was use as base. [Openstreetmap-carto](https://github.com/gravitystorm/openstreetmap-carto/)
is the github repository for the style sheets, which are used on https://openstreetmap.org/.
To add time sensitive request, the project was [forked](https://github.com/OpenHistoricalDataMap/openstreetmap-carto/)
and the `project.mml` file was modified to make `SQL` request for a specific day.

On the diagram below, we depict the workflow of the MapntikTileServer.

![MapntikTileServer workflow](_static/tile-server/tile-server.png)

## Cookiecutter Django

    Cookiecutter Django is a framework for jumpstarting production-ready Django projects quickly. ([Source](https://github.com/pydanny/cookiecutter-django))

The project was created with
[Cookiecutter Django](https://github.com/pydanny/cookiecutter-django) and
build up with docker. So if you unsure how to use this MapntikTileServer,
read the [Cookiecutter Django Docs](https://cookiecutter-django.readthedocs.io/en/latest/)
for help.

For faster developing and better testing, this project use Docker and Docker-Compose
to build and run the MapntikTileServer.

## Celery Task Queue

For the production setup, the produce in a [Celery-Task-Queue](https://celeryproject.org/).
Celery is a python task queue, which run in extra threads to increase the
performance and stability. Celery auto scale the background tile processing threads depending
on the system load.
For every URL of a tile, which is not already in the cache, there
will be triggered a new task on the queue.

Every celery container has multiple threads, where it can process tile request. To scale
up the production you can use with docker:

```bash
$ docker-compose -f production.yml scale celeryworker=2
```

More on: https://cookiecutter-django.readthedocs.io/en/latest/deployment-with-docker.html#building-running-production-stack

![Celery-Task-Queue](_static/tile-server/tile-server-celery-muiple-task.png)

## Contents:

1. [Getting start local](getting_start_local)
2. [Getting start remote](getting_start_remote)
3. [Commands](commands/index)
4. [Frontend](frontend)
5. [Settings](settings)
6. [Config](config)
7. [View](view)
8. [Caching](caching)
9. [Monitoring](monitoring)
10. [URL's](urls)
11. [Openstreetmap-carto](openstreetmap-carto)
12. [Sourcecode](sourcecode)
13. [Tests](tests)
14. [Deployment](deployment)
15. [Deployment Docker](deployment_docker)
16. [Continuous Integration](ci)
17. [Troubleshooting](troubleshooting)
