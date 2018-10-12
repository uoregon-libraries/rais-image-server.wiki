RAIS on Oregon News
===

[Historic Oregon Newspapers](https://oregonnews.uoregon.edu/) is our "flagship"
project using RAIS, and is in fact the reason RAIS exists.  We had a need to
serve small, but high-quality files without ballooning our server budget.  JP2s
are small and high-quality, but tend to be very slow to decode, making them
impossible to use for pan-and-zoom software (like Open Seadragon) in any
real-time capacity.  Until RAIS.

The Historic Oregon Newspapers site receives anywhere from 50,000 to 100,000
tile requests per day, and response time is rarely above 500ms per tile.  It
can handle a dozen concurrent requests and still respond in under 1s per tile
most of the time.

As of late 2018, we have about a million JP2 images, which take up roughly 4
terabytes and are mounted from external network storage.  Our back-end is very
modest:

- We have a single VM with 6 gigs of RAM
- Our server runs Solr, MariaDB, and [Open ONI](https://github.com/open-oni/open-oni)
  (a django application) in addition to RAIS
- We set up Apache to cache thumbnails **(described below)**.  All other images are served from RAIS.
- We configured our instance of RAIS to cache up to 1000 tiles just in case
  many people are drawn to a single newspaper for any reason.

Despite our minimal hardware, RAIS uses roughly 600 megs of RAM, *including the
tile cache*.  Prior to adding tile-level caching, RAM usage was generally in
the range of 50-100 megs with brief spikes up to 400 megs during peak usage.
Despite the hefty costs of JP2 decoding and the number of incoming requests,
RAIS uses roughly 2-4 CPU hours per day, which is roughly equivalent to the
django stack's CPU usage.

Unlike commercial solutions, RAIS is completely free and a breeze to test out
via Docker (see [[Installation]] for details).

---

Actual performance monitoring data on a moderate-traffic 24-hour span:

![Performance monitoring statistics for RAIS](https://raw.githubusercontent.com/wiki/uoregon-libraries/rais-image-server/rais-perf-20181012-1004.JPG)

The P99 latency graph pretty much tells it all: during the entire span, 99% of requests were handled in under one second.  95% of requests were under 500ms.  This is despite some heavy spidering around 5am which caused a handful of requests (about 10) to take 4-6 seconds each.

---

RAIS can't take all the credit, though.  Without
[OpenJPEG](https://github.com/uclouvain/openjpeg), the open-source libraries
which do all the heavy lifting, RAIS couldn't exist.
