# Hi, I’m Kristopher.

I like figuring out what changed while I wasn’t looking. Sometimes it’s a price on a web page. Sometimes it’s the view across Lake Michigan.

I live in Chicago and work at [OpenBrand](https://openbrand.com/). I co-founded [Hubitat](https://hubitat.com/) and spend a fair amount of my free time tinkering with cameras, radios and lights.

[Projects](https://github.com/KristopherKubicki/KristopherKubicki/blob/main/PROJECTS.md) · [Patents](https://github.com/KristopherKubicki/KristopherKubicki/blob/main/PROJECTS.md#patents-and-research) · [ORCID](https://orcid.org/0009-0001-8074-6202) · [YouTube](https://www.youtube.com/@KristopherKubicki)

## What did I miss?

I built [**Glimpser**](https://github.com/KristopherKubicki/glimpser) so I could catch up on several cameras at once. It takes snapshots of camera feeds and web dashboards, checks for motion, and turns the frames into timelapses. I can skim the captions across cameras, then [scrub through a recording](https://github.com/KristopherKubicki/glimpser/blob/main/docs/live_scrub.md) when something catches my eye.

<p align="center">
  <a href="https://github.com/KristopherKubicki/glimpser"><img src="https://github.com/user-attachments/assets/ea3e094e-1fc5-447b-87f8-9772c9086e5f" width="760" alt="Glimpser replaying four camera views with individual timelines and captions"></a>
</p>

The [weather examples](https://github.com/KristopherKubicki/glimpser/blob/main/docs/weather_sky_showcase.md) show the same idea at two scales, from a camera almost three miles off Chicago to a satellite watching clouds move across the country.

## What’s in the frame?

<p align="center">
  <a href="https://github.com/user-attachments/assets/7abe7b14-10ca-4307-b7d5-1f106658e3db"><img src="https://github.com/user-attachments/assets/7abe7b14-10ca-4307-b7d5-1f106658e3db" width="48%" alt="Momento marking spectators across several sections of stadium seating"></a>
  <a href="https://github.com/KristopherKubicki/video2data"><img src="https://user-images.githubusercontent.com/478212/35298409-bb758734-0047-11e8-9f8b-8a1fd7205cc7.png" width="49%" alt="video2data labeling a person, a hat and a vehicle in a TV frame"></a>
</p>

**Momento** used hundreds of fixed cameras to photograph a stadium. Finding a particular section in all those pixels meant figuring out exactly where each camera was pointing.

[**video2data**](https://github.com/KristopherKubicki/video2data) started with a security camera. Then I let it [watch TV](https://www.youtube.com/watch?v=Hq8-2D2iGok). It read text on the screen, tracked objects and tried to tell when the shot changed.

<p align="center">
  <a href="https://github.com/KristopherKubicki/ceilinator"><img src="https://user-images.githubusercontent.com/478212/41077963-76234b1a-69df-11e8-8977-acc955a8c09f.gif" width="196" alt="An upward-facing fisheye camera with the ceiling outlined in green"></a>
</p>

[**Ceilinator**](https://github.com/KristopherKubicki/ceilinator) makes one useful assumption. If the camera points straight up, the center pixel is probably ceiling. OpenCV finds similar pixels and keeps the largest contour around the center. Put a ceiling fan in the middle and you can see where this breaks down.

## Around the house

I wrote [**Circadian Daylight**](https://github.com/KristopherKubicki/smartapp-circadian-daylight) for the original SmartThings platform. A motion sensor or light switch gave the app a chance to recalculate the sun’s position and adjust the bulbs, from warm white at dawn to a cooler white at midday.

<p align="center">
  <a href="https://github.com/KristopherKubicki/glimpser/blob/main/docs/weather_sky_showcase.md"><img src="https://raw.githubusercontent.com/KristopherKubicki/glimpser/main/docs/assets/showcase/chicago-lake-sky.gif" width="48%" alt="Timelapse of the Chicago skyline from Lake Michigan"></a>
  <a href="https://github.com/KristopherKubicki/smartapp-circadian-daylight"><img src="https://cloud.githubusercontent.com/assets/478212/6904334/b8decdac-d6e5-11e4-97ec-e48c53a8b96e.png" width="46%" alt="My 2015 lighting diagram, from 2700 K at sunrise to 6000 K at noon"></a>
  <br>
  <em>Daylight outside and in. Lake images from NOAA’s Great Lakes Environmental Research Laboratory.</em>
</p>

## Crawlers and other bots

- [**CostCrawler**](https://github.com/KristopherKubicki/CostCrawler) collects hospital price files and matches procedure codes so you can compare rates across hospitals.
- [**Adblock Tester**](https://kristopherkubicki.github.io/adblock-tester/) lets you see which requests, scripts and page elements your browser blocks.
- **Norman** runs AI agents on my own machines. If I give a bot permission to do something, how can I tell that taking it away really worked? [**The Golem Covenant**](https://golem.md/) is my attempt to write down a test for that.

I’m also a licensed ham radio operator. I fly drones for photography and make music as **Wafermancer**. Each of the 16 tracks on [*Illumina*](https://github.com/KristopherKubicki/wafermancer) has its own visualizer.

[More projects, research and experiments](https://github.com/KristopherKubicki/KristopherKubicki/blob/main/PROJECTS.md)
