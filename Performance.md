RAIS Performance
===

Production Monitoring
---

As of late 2018, we have about a million JP2 images, which take up roughly 4
terabytes and are mounted from external network storage.  Our back-end is very
modest:

- We have a single VM with 6 gigs of RAM
- Our server runs Solr, MariaDB, and [Open ONI](https://github.com/open-oni/open-oni)
  (a django application) in addition to RAIS
- We set up Apache to cache thumbnails to disk in order to reduce load when
  search results are displayed
- All non-thumbnail images are served from RAIS
- We configured our instance of RAIS to cache up to 1000 tiles just in case
  many people are drawn to a single newspaper for any reason.

Despite our minimal hardware, RAIS uses roughly 600 megs of RAM, *including the
tile cache*.  Prior to adding tile-level caching, RAM usage was generally in
the range of 50-100 megs with brief spikes up to 400 megs during peak usage.
Despite the hefty costs of JP2 decoding and the number of incoming requests,
RAIS uses roughly 2-4 CPU hours per day, which is roughly equivalent to the
django stack's CPU usage.

Actual performance monitoring data on a moderate-traffic 24-hour span:

![Performance monitoring statistics for RAIS](https://raw.githubusercontent.com/wiki/uoregon-libraries/rais-image-server/rais-perf-20181012-1004.JPG)

The P99 latency graph pretty much tells it all: during the entire span, 99% of
requests were handled in under one second.  95% of requests were under 500ms.
This is despite some heavy spidering around 5am which caused a handful of
thumbnail requests (about 10) to take 4-6 seconds each.


Load testing
---

*Load testing was done on October 22, 2018*

We ran RAIS in a docker container on a "t3.medium" EC2 instance (4 gigs of RAM,
2 vCPUs).  We ran `siege` from a separate system in the UO network (i.e., not a
local process in the same place RAIS was running):

    $ siege -c 8 -i -t 10m -b -f urls.txt

    ** SIEGE 4.0.4
    ** Preparing 8 concurrent users for battle.
    The server is now under siege...
    Lifting the server siege...
    Transactions:                   5989 hits
    Availability:                 100.00 %
    Elapsed time:                 599.94 secs
    Data transferred:            1080.11 MB
    Response time:                  0.80 secs
    Transaction rate:               9.98 trans/sec
    Throughput:                     1.80 MB/sec
    Concurrency:                    7.99
    Successful transactions:        5989
    Failed transactions:               0
    Longest transaction:            1.62
    Shortest transaction:           0.18

The `siege` command above requests 8 concurrent requests at a time pulling
random URLs from the list for 10 minutes with no breaks between each request.

The EC2 server had six JP2s ranging from 400 to 800 megapixels, and all were
RGB images.  The urls.txt file contains 1500 unique tile requests: 250 for each
image.  Each request is at a different location within the image, and there
were requests for the most zoomed-in tile as well as one zoom level out.

- [urls.txt](https://raw.githubusercontent.com/wiki/uoregon-libraries/rais-image-server/urls.txt)
