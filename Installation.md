RAIS - Installation
===

Manual Installation
---

RAIS is most easily installed by using Docker, but has a simple enough setup
that manual installation can be preferable.

Some understanding of Linux is necessary for a manual / bare-metal
installation, but it isn't particularly difficult in most cases.

### Prerequisites

- pkg-config is needed for the Go-to-C bindings, e.g., `apt install pkg-config`
- OpenJPEG 2.3 or later, and its dev headers.  e.g., `apt install libopenjp2-7-dev`
- A supported version of the [Go compiler](https://golang.org/dl/) must be
  downloaded (most package managers have versions of Go which are outdated).
  - If you're building on production, you have to download Go there, but it
    doesn't have to be a system-wide installation, and it can be removed after
    the build is complete if desired
- The RAIS source code must be cloned, e.g.,
  `git clone https://github.com/uoregon-libraries/rais-image-server.git`

### Compile

Go to the location where RAIS source code lives, and run `make` to build RAIS
and all plugins.  If you don't want any plugins, running `make rais-server`
will suffice, and is a bit faster.

From the RAIS root directory, `bin/rais-server` and any desired plugins from
`bin/plugins` need to be copied to the production server.

If you have a "build server" with the same OS and architecture as your
production server, you can compile RAIS there, and then copy it up to the
production server.  Production will only need the core OpenJPEG libraries, not
the dev headers, and it will not need any of the Go compiler tools.

RAIS includes a systemd service file in `rh_config/rais.service` which we use
to ensure RAIS is always started on reboot.

Very low-level, step-by-step details can be found in our [[Manual Setup]]
instructions, though those may not always stay in sync.

### Non-JP2 support

If you want to handle more than just JP2s, you'll need ImageMagick libraries
and headers, and you'll have to manually compile the Image Magic decoder
plugin.  e.g.:

```bash
sudo apt install libmagickcore-dev
make bin/plugins/imagick-decoder.so
```

**Note**: Very large images which are not in the recommended JP2 format *will
be very slow* to decode.  If you can't generate JP2s, RAIS will not go fast
without a monstrous cache.

Docker
---

### Pre-requisites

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
   RAIS_TILECACHELEN=1000
   RAIS_PLUGINS=s3-images.so
   ```

### Dockerhub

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

### Local Image

You can also build an image locally via `make docker`.  This can take some time, but
can be helpful if you need to manually build the codebase for development or if
you simply want to use a branch other than master.

The image you build will be named "uolibraries/rais:latest-indev".  Use that
instead of "uolibraries/rais" in the commands above, and make sure you use a
docker-compose override that specifies that image.
