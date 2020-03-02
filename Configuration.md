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

### Basic settings

Most RAIS settings have reasonable defaults.  The most important settings which
you should know and/or alter follow.

- `Address` specifies the IP and port RAIS listens on, and defaults to any IP
  the server uses and port 12415.  This is where an Apache / nginx proxy would
  have to point, e.g., `proxy_pass http://localhost:12415;`
- `TilePath` specifies the base path on disk where images reside, and defaults
  to `/var/local/images`.  The files here must be readable by the RAIS process
  owner.

### Host and path

- `IIIFBaseURL` has no default, as RAIS tries to infer the site's Base URL.  If
  set, this overrides the base URL RAIS reports when an `info.json` request is
  made.  If this is set, it must be set to a host (and optionally port) which
  reaches RAIS.
- `IIIFWebPath` specifies the base path RAIS handles, and defaults to `/iiif`.

RAIS can often infer the host and port, but not the path.  If you need a path
other than `/iiif`, you must set `IIIFWebPath` in `rais.toml`,
`RAIS_IIIFWEBPATH` in the environment, or `--iiif-web-path` on the command
line.

Inferring the host and port is typically doable, but often requires a proxy
(nginx, Apache, HAProxy, etc.) to set special headers which aren't set by
default.  See [[On Inferring BaseURL]].

If IIIFBaseURL is set to `https://oregonnews.uoregon.edu:8443` and
`IIIFWebPath` is left at its default, then image requests from a client (like
OpenSeadragon) will look something like this:
`https://oregonnews.uoregon.edu:8443/iiif/someimage.jp2/full/330,/0/default.jpg`.

Your server must be configured such that this URL gets to RAIS.  RAIS doesn't
need to be listening on port 8443; it just needs to have the request make its
way to RAIS eventually, via proxies or otherwise.
