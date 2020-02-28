# RAIS Configuration

Generally speaking, it's best to read over the entire `rais-example.toml`
file, as configuration is documented there, and there's no need to worry about
keeping documentation in sync.

Much of the configuration won't need to be used, however, so the more common
configs are documented here.  Always refer to the TOML file, however, as it
will always contain the most up-to-date information.

## Configuration Approaches

The easiest option is simply copying the example file to `/etc/rais.toml` and
then editing it as needed.  However, all settings can also be specified in
environment variables, making RAIS easy to configure in a more cloud-centric
setup.  All environment variables will start with `RAIS_` (note the trailing
underscore) and then contain the TOML file's value in all caps.  e.g.,
`Address` can be configured via `RAIS_ADDRESS`.

## Settings

Most RAIS settings have reasonable defaults.  The most important settings which
you should know and/or alter follow.

- `Address` specifies the IP and port RAIS listens on, and defaults to any IP
  the server uses and port 12415.  This is where an Apache / nginx proxy would
  have to point, e.g., `proxy_pass http://localhost:12415;`
- `IIIFWebPath` specifies the base path RAIS handles, and defaults to `/iiif`.
  A typical request might look like
  `https://oregonnews.uoregon.edu/iiif/someimage.jp2/full/330,/0/default.jpg`.
- `TilePath` specifies the base path on disk where images reside, and defaults
  to `/var/local/images`.  The files here must be readable by the RAIS process
  owner.
- `IIIFBaseURL` defaults to trying to infer the site's Base URL.  See "On
  Inferring the Base URL" below for details.

## On Inferring the Base URL

Can RAIS infer your site's URL?  The answer is "usually"....

RAIS is typically proxied from a IIIF-enabled application, not exposed directly
to the Internet.  This allows a site, like an Open ONI instance, to dispatch
most requests to the "main" application, but match a URL prefix like
`http://example.edu/iiif` and dispatch that to RAIS.

By default, many proxies do not give the proxied applications a full set of
information to know where the request actually came from.  For example, if a
request comes from a user's client to your proxy server, and the proxy sends
that to RAIS, RAIS will see your proxy server as the client.  RAIS won't know
that the user's client exists at all.  Things like the request URL can get lost
in translation when this happens, which prevents RAIS from properly reporting
image IDs in the "info" request (a critical piece of the process which IIIF
viewers need).

If you've got RAIS behind one proxy, like HAProxy, nginx, or Apache, setting
headers should be enough for RAIS to infer the site's URL.  You can look at our
sample nginx config in the docker demo
[`docker/nginx.conf`](https://github.com/uoregon-libraries/rais-image-server/blob/master/docker/nginx.conf)
to see which headers RAIS needs set.

There are cases, however, where RAIS won't get the information it needs.  This
is often the case when something like Docker is remapping ports before the
proxy service even gets the request - then no headers can be used to infer the
proper URL.  In some cases, it's just easier to not try and set up your proxy
to "do the right thing."  In these situations, setting `IIIFBaseURL` to the
external hostname + port is best.  e.g., `IIIFBaseURL =
https://oregonnews.uoregon.edu:12415`.
