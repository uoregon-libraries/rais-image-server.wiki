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


Load testing: Tiles
---

*Load testing was done on October 22, 2018*

Setup:

- We ran RAIS in a docker container behind an nginx docker container
  (basically, the demo setup we use in the RAIS repository)
- We had the stack running on a "t3.medium" EC2 instance (4 gigs of RAM, 2 vCPUs)
- RAIS had all caching disabled
- We ran `siege` from a system in the UO network (i.e., not a local process in
  the same place RAIS was running)
- The EC2 server had six JP2s ranging from 400 to 800 megapixels, and all were
  RGB images
- The urls list contained 1500 tile requests: 250 for each image
- None of the tiles are the same as any others in the list
- Each tile was either at maximum zoom or one level above maximum
- The URL list (with the server name scrubbed since it's a dynamic EC2 URL):
  [urls.txt](https://raw.githubusercontent.com/wiki/uoregon-libraries/rais-image-server/urls.txt)
- RAIS never exceeded 700 megs of RAM during the ten-minute load test
  - RAIS doesn't spawn external processes, so this RAM usage includes all image processing

Results:

```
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


$ siege -c 8 -i -t 10m -b -f urls.txt
** SIEGE 4.0.4
** Preparing 8 concurrent users for battle.
The server is now under siege...
Lifting the server siege...
Transactions:                   6173 hits
Availability:                 100.00 %
Elapsed time:                 599.03 secs
Data transferred:            1108.83 MB
Response time:                  0.78 secs
Transaction rate:              10.30 trans/sec
Throughput:                     1.85 MB/sec
Concurrency:                    8.00
Successful transactions:        6173
Failed transactions:               0
Longest transaction:            1.59
Shortest transaction:           0.18
```

Load testing: Resize
---

Resizing is typically slower than loading tiles, hence the separate load test.

*Load testing was done on November 7, 2018*

Setup was largely the same as the tile load test, other than the URLs used:

- We ran RAIS in a docker container behind an nginx docker container
  (basically, the demo setup we use in the RAIS repository)
- We had the stack running on a "t3.medium" EC2 instance (4 gigs of RAM, 2 vCPUs)
- RAIS had all caching disabled
- We ran `siege` from a system in the UO network (i.e., not a local process in
  the same place RAIS was running)
- The EC2 server had six JP2s ranging from 400 to 800 megapixels, and all were
  RGB images
- The urls list contained 120 tile requests: 20 per image
  - Each URL was for the full image, resized in the range of 390x390 to
    409x409 in order to mimic semi-random resize requests
- The URL list (with the server name scrubbed since it's a dynamic EC2 URL):
  [urls-resize.txt](https://raw.githubusercontent.com/wiki/uoregon-libraries/rais-image-server/urls-resize.txt)
- RAIS never exceeded 400 megs of RAM during the ten-minute load test
  - RAIS doesn't spawn external processes, so this RAM usage includes all image processing

Results:

```
$ siege -c 8 -i -t 10m -b -f ./urls-resize.txt
** SIEGE 4.0.4
** Preparing 8 concurrent users for battle.
The server is now under siege...
Lifting the server siege...
Transactions:                   4199 hits
Availability:                 100.00 %
Elapsed time:                 599.93 secs
Data transferred:             106.59 MB
Response time:                  1.14 secs
Transaction rate:               7.00 trans/sec
Throughput:                     0.18 MB/sec
Concurrency:                    7.99
Successful transactions:        4199
Failed transactions:               0
Longest transaction:            3.32
Shortest transaction:           0.41


$ siege -c 8 -i -t 10m -b -f ./urls-resize.txt
** SIEGE 4.0.4
** Preparing 8 concurrent users for battle.
The server is now under siege...
Lifting the server siege...
Transactions:                   4213 hits
Availability:                 100.00 %
Elapsed time:                 599.35 secs
Data transferred:             106.74 MB
Response time:                  1.14 secs
Transaction rate:               7.03 trans/sec
Throughput:                     0.18 MB/sec
Concurrency:                    7.99
Successful transactions:        4213
Failed transactions:               0
Longest transaction:            2.08
Shortest transaction:           0.40
```
