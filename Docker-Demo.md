RAIS - Docker Demo
===

A demo-friendly `docker-compose.yml` file has been set up for convenience, and
uses nginx to serve up a web page running OpenSeadragon which pulls image
tiles from a proxied RAIS backend.

This docker-compose setup should serve as a decent starting point for production use.

Usage
---

You can run a quick demo simply by running `make docker` and then
`docker-compose up` from this project's root.  This may take a few minutes, but
once it's complete, you can visit `http://localhost` (or configure a custom URL
via `export URL=http://...` if you can't use "localhost" for some reason).

Click the IIIF link, and you'll be able to see the test JP2 in two different
forms using OpenSeadragon: it will look the same, but its INFO response will
be slightly different from one to the other due to one of the two images having
an explicitly overridden info response.

Additionally, if you put other images into `docker/images`, the docker setup
scripts will automatically add them to the OSD tile source list, allowing you
to quickly test a variety of files.

Note that at the end of the file list, you'll likely get an error with the
image.  The final image in the demo is actually an external resource for
testing out the example plugin, external-images.  See the [[Plugins]] wiki page
for more details.

You can also test out the experimental DeepZoom support by choosing the second
link from the main page.
