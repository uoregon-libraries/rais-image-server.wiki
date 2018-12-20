RAIS - Installation
===

RAIS is most easily installed by using Docker.  If you choose to install
manually, please use the Dockerfile for reference, as maintaining a separate
"manual install" process has proven problematic in the past.

Pre-requisites
---

1. Install [Docker CE](https://docs.docker.com/install/) and [Compose](https://docs.docker.com/compose/install/).
2. Grab the RAIS repository:
   ```bash
   git clone git@github.com:uoregon-libraries/rais-image-server.git
   cd rais-image-server
   ```
3. If you use docker-compose, consider creating a `.env` file to set up various
   RAIS environment variables you might want.  For example:
   ```bash
   # Note that this URL is only used in the docker-compose demo, and *not* in a production setup!
   URL=http://mydemo.university.edu
   RAIS_LOGLEVEL=DEBUG
   RAIS_S3CACHE=/var/tmp/rais
   RAIS_S3ZONE=us-west-2
   RAIS_S3BUCKET=mydemo-testfiles
   RAIS_TILECACHELEN=1000
   RAIS_PLUGINS=s3-images.so,json-tracer.so,datadog.so
   ```

Dockerhub
---

If you pull RAIS from [Dockerhub](https://hub.docker.com/r/uolibraries/rais/),
please note that you'll be getting the latest *stable* version.  It may not
have the same features as the development version.  You can look at the latest
stable version in github by browsing
[our master branch](https://github.com/uoregon-libraries/rais-image-server/tree/master).

Running RAIS from Docker is fairly simple:

```bash
# This example passes environment variables to the container for configuration
docker run -d \
  --name rais \
  --privileged=true \
  -e RAIS_ADDRESS=":12415" \
  -e RAIS_IIIFURL="http://localhost:12415/iiif" \
  -e RAIS_IIIFINFOCACHESIZE=10000 \
  -e RAIS_TILEPATH="/var/local/images" \
  -p 12415:12415 \
  -v $(pwd)/docker/images:/var/local/images \
  uolibraries/rais

# If you want to use a config file rather than the environment variables, you
# might use this instead:
docker run -d \
  --name rais \
  --privileged=true \
  -p 12415:12415 \
  -v $(pwd)/docker/images:/var/local/images \
  -v $(pwd)/rais-example.toml:/etc/rais.toml \
  uolibraries/rais
```

*The various configuration options are documented in the repository's
[rais-example.toml](https://github.com/uoregon-libraries/rais-image-server/blob/develop/rais-example.toml)
file.*

On the first run, there will be a large download to get the image, but
after that it will be cached locally.

Once the container has been created, it can then be started and stopped via the
usual docker commands.

Local Image
---

You can also build an image locally via `make docker`.  This can take some time, but
can be helpful if you need to manually build the codebase for development or if
you simply want to use a branch other than master.

The image you build will be named "uolibraries/rais:latest-indev".  Use that
instead of "uolibraries/rais" in the commands above, and make sure you use a
docker-compose override that specifies that image.
