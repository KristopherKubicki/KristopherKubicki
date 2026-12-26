# Projects and experiments

[Back to my profile](https://github.com/KristopherKubicki) · [Patents and research](#patents-and-research) · [YouTube](https://www.youtube.com/@KristopherKubicki)

## Cameras and computer vision

- [Glimpser](https://github.com/KristopherKubicki/glimpser) collects camera images over time. You can watch a timelapse or read a summary of what changed. Here are a few [examples from weather cameras and satellites](https://github.com/KristopherKubicki/glimpser/blob/main/docs/weather_sky_showcase.md).
- [Autocamera](https://github.com/KristopherKubicki/autocamera) is how I use a DSLR as a webcam.
- **Momento** uses an array of fixed cameras to take high-resolution photos at stadiums and events.
- [video2data](https://github.com/KristopherKubicki/video2data) was an early attempt to turn video and audio into a stream of events. In this [Deep.Ad prototype from 2018](https://www.youtube.com/watch?v=Hq8-2D2iGok), you can watch it work through a TV broadcast.
- I also fly drones for photography. [Ceilinator](https://github.com/KristopherKubicki/ceilinator) is a small OpenCV experiment in identifying the ceiling in an indoor image.

<p align="center">
  <a href="https://www.youtube.com/watch?v=Hq8-2D2iGok"><img src="https://user-images.githubusercontent.com/478212/35298409-bb758734-0047-11e8-9f8b-8a1fd7205cc7.png" alt="Watch the 2018 Deep.Ad prototype identify objects on television" width="560"></a>
</p>

## Web and data

- [CostCrawler](https://github.com/KristopherKubicki/CostCrawler) collects hospital pricing files and matches procedure codes across facilities. You can see an example at [Waymed](https://www.waymed.com/).
- [Adblock Tester](https://kristopherkubicki.github.io/adblock-tester/) runs a set of browser tests. The [source](https://github.com/KristopherKubicki/adblock-tester) shows how each test works.
- **Artdrop** watches for new art releases online. [Drops.art](https://drops.art/) is the public feed.
- The [Data Archive Request format](https://github.com/GapIntelligence/DAR-Schema) lets a web crawler save the rendered page alongside its HTTP requests and responses.

## Home automation and radio

I’m a licensed ham radio operator and a co-founder of [Hubitat](https://hubitat.com/). Here are a few apps and device drivers I wrote for the original SmartThings platform.

- **Lighting** · [Circadian Daylight](https://github.com/KristopherKubicki/smartapp-circadian-daylight) · [Candle flicker](https://github.com/KristopherKubicki/smartapp-flicker)
- **Receivers** · [Denon AVR](https://github.com/KristopherKubicki/device-denon-avr) · [Yamaha RX-V](https://github.com/KristopherKubicki/device-yamaha-rx)
- **Sensors** · [PlantLink soil moisture](https://github.com/KristopherKubicki/device-plantlink-direct) · [Foobot air quality](https://github.com/KristopherKubicki/device-foobot) · [NOAA space weather](https://github.com/KristopherKubicki/device-space-weather)

[Browse the Groovy repositories](https://github.com/KristopherKubicki?tab=repositories&language=groovy)

## Local AI

I’m building **Norman** to run agents on my own machines. **Norllama** helps route requests to models. [The Golem Covenant](https://golem.md/) is my proposal for how to set limits on what an agent can do, inspect its actions and revoke access. The [draft is on GitHub](https://github.com/KristopherKubicki/golem-covenant). A test I care about is whether an agent that could act a minute ago actually loses that ability when its access is revoked.

## Music

<p align="center">
  <a href="https://github.com/KristopherKubicki/wafermancer"><img src="https://raw.githubusercontent.com/KristopherKubicki/wafermancer/HEAD/cover.jpg" alt="Wafermancer, Illumina album cover" width="280"></a>
</p>

I released [*Illumina*](https://github.com/KristopherKubicki/wafermancer) as Wafermancer. It’s a collection of 16 classical remixes. Each piece has its own visualizer, so the [album](https://github.com/KristopherKubicki/wafermancer/releases/latest) comes as a set of MP4s.

## Patents and research

I’ve worked on [pangenome graphs](https://github.com/pangenome). I’ve used [POASTA](https://github.com/pangenome/poasta), which aligns a sequence to a graph, and [SeqRush](https://github.com/pangenome/seqrush), which uses a lock-free union-find structure to merge matching positions.

My earlier work on web crawling and product comparison led to these U.S. patents.

| Issued | Patent | Co-inventor |
| --- | --- | --- |
| 2014 | [US 8,688,534 · Gathering ecommerce data](https://patents.google.com/patent/US8688534B2/en) | Lawrence Hsieh |
| 2015 | [US 9,117,239 · A data grid for monitoring and recommending products](https://patents.google.com/patent/US9117239B2/en) | Lawrence Hsieh |
| 2016 | [US 9,397,932 · Routing network information](https://patents.google.com/patent/US9397932B2/en) | Mordechai Nunberg |

Lawrence Hsieh, Brian Stratman and I are also listed as inventors on [a separate application on product recommendations](https://patents.google.com/patent/US20140279189A1/en). It was published in 2014 and later abandoned.

[ORCID 0009-0001-8074-6202](https://orcid.org/0009-0001-8074-6202) · [Patent citations in BibTeX](./patents.bib) · [Public identifiers in JSON-LD](./profile.jsonld)

---

Thanks to [Harper Reed](https://github.com/harperreed), [Erik Garrison](https://github.com/ekg) and [Mathias Gatti](https://github.com/mathigatti).
