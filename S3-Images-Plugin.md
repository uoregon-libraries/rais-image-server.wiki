RAIS: S3 Images Plugin
===

The S3 plugin is considered production-ready and is enabled by default in the
docker image.  It is very easy to build for non-docker setups as well simply by
running `make s3-images`.

Configuration
---

S3 configuration must be set up for RAIS either in a configuration file or the
environment.  You should look at the example TOML file,
[rais-example.toml](https://github.com/uoregon-libraries/rais-image-server/blob/master/rais-example.toml),
for details on all configuration, but the S3 configuration details follow.
Note that every configuration element can be specified in the TOML file or an
environment variable, so they are listed both ways:

- S3Cache / RAIS_S3CACHE: Location to store cached S3 images.  Pulling from S3 is too
  slow to not cache the source files - it is unlikely many users would request
  only a single tile for a given image, so even a very short-lived cache is
  necessary.
- S3Zone / RAIS_S3ZONE: Your AWS zone in which the S3 assets are stored, such as "us-west-2"
- S3Bucket / RAIS_S3BUCKET: The bucket's id

*Note: Currently only one S3 bucket is supported per RAIS instance.*

Once you have set up `rais.toml` or your server's environment variables, you
also have to set up your AWS credentials.  The easiest way to do this is by
exporting `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment
variables.  You can also use `AWS_SHARED_CREDENTIALS_FILE` and put your
credentials into a specified file.  If you haven't used AWS services before,
you may want to look over the AWS documentation to figure out how to get at
this information, the credentials file format, and other pertinent details.

Demo
---

The above information should be enough to figure out how to set up RAIS for
your S3 assets, but you can also create a very quick demo docker stack to get a
feel for the setup.  See
[the s3 demo's README](https://github.com/uoregon-libraries/rais-image-server/blob/develop/docker/s3demo/README.md)
for full details.

Developers
---

The comments at the top of
[main.go](https://github.com/uoregon-libraries/rais-image-server/blob/master/src/plugins/s3-images/main.go)
also have some helpful information and technical details.

This plugin shows how you can access configuration from a plugin as well as
fundamentally changing how RAIS parses an incoming IIIF ID.  It should be
trivial to use the S3 plugin as a basis for other external storage options.
