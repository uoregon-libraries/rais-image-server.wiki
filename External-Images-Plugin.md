RAIS External Images Plugin
===

Demo
---

1. Grab the repository

```bash
# Grab the repo and get in the directory
git clone https://github.com/uoregon-libraries/rais-image-server.git
cd rais-image-server/
```

2. Build a suitable set of docker images

```bash
docker build --rm -t rais_build --target build -f ./docker/Dockerfile .
```

This command will create a build image tagged from the "develop" branch, which
ensures you have the latest code.  The build image is necessary for this demo
as it has the commands necessary for grabbing and converting external images to
JP2 format.

3. Create a docker-compose.override.yml file like this:
```yaml
version: "3.4"
services:
  rais:
    image: rais_build
    entrypoint: /opt/rais-src/bin/rais-server
    environment:
      - RAIS_IIIFURL=http://localhost/images/iiif
      - RAIS_PLUGINS=external-images.so
      - RAIS_ALLOW_INSECURE_PLUGINS=1
```

Note that if you have a different public URL than "localhost", such as may be
the case if you're running this in an EC2 instance or on a Linode, you can ust
that instead of "localhost" in the override file.  But the path **must** be
precisely `/images/iiif`.

4. Fire it up!

```bash
docker-compose up
```

Browse to "http://localhost" and click on the "IIIF" test link.  **Please note
that none of the images will show up like they do with a normal demo!  This is
normal behavior because the external images demo is a very "special snowflake"
kind of thing.**

Browse past all the errors via OpenSeadragon's right-arrow button.  Once there
are no more images (the button is disabled), wait 15 to 30 seconds.  After
that, you should see an image which was requested from hubblesite.org,
converted to JP2, and which is now cached inside the RAIS container.

For Developers
---

This demo shows a very quick and hacky solution to grabbing non-IIIF images and
making them work in RAIS.  It's not elegant, and it is definitely not secure
as-is, but it does the job, and does it in under 100 lines of code (excluding
comments and empty lines).

The [[S3 Images Plugin]] is certainly more robust, but also more complicated.
For an example of dramatically changing how a IIIF id is treated by RAIS, the
external images plugin can't be beat for simplicity.
