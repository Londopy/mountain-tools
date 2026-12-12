# mountain-tools

**[Londopy](https://github.com/Londopy)'s snow, avalanche-terrain and climbing projects in one place.**

Six projects about the same question from different sides: what the snow and the rope
are doing, and where you can go. Most of them cover the San Gabriel, San Bernardino and
San Jacinto ranges in Southern California. Each one lives in its own repo; this page says
what each is and where to find it.

> **None of this is an avalanche forecast, and none of it is for navigation.** The snow
> projects are learning tools and experiments that have not been validated against field
> observations. For real conditions, read your avalanche center's bulletin and recent
> observations.

## Projects

| Project | What it is | Links |
| --- | --- | --- |
| **[socal-snowpack-sim](https://github.com/Londopy/socal-snowpack-sim)** | Real elevation data for 34 Southern California ski-touring peaks, with 400 simulated winters run through a simple snowpack model to show which avalanche problems turn up on which aspects and elevations. Comes with a 3D viewer that plays a dry, typical or big winter day by day. | [3D viewer](https://londo.me/socal-snowpack-sim/) · [source](https://github.com/Londopy/socal-snowpack-sim) · [changelog](https://github.com/Londopy/socal-snowpack-sim/blob/main/CHANGELOG.md) |
| **[snowrose](https://github.com/Londopy/snowrose)** | The same model run every hour on real weather from NOAA's HRRR: whether the surface is likely ice, soft or wet by aspect and elevation, and how much new and wind-moved snow has landed. The peak page shows the newest hour, today's freeze and thaw, the next two days and the last 14. It covers the same 34 peaks, across seven areas. | [peak page](https://londo.me/snowrose/) · [source](https://github.com/Londopy/snowrose) · [changelog](https://github.com/Londopy/snowrose/blob/main/CHANGELOG.md) |
| **[snow-pit-tests](https://github.com/Londopy/snow-pit-tests)** | An interactive 3D walkthrough of the common snow pit tests, from hand hardness to the extended column test and the propagation saw test. Each one is built, loaded and recorded a step at a time, with which results are warning signs. | [walkthrough](https://londo.me/snow-pit-tests/) · [source](https://github.com/Londopy/snow-pit-tests) · [changelog](https://github.com/Londopy/snow-pit-tests/blob/main/CHANGELOG.md) |
| **[whumpf](https://github.com/Londopy/whumpf)** | Avalanche bulletins drawn onto the mountain in 3D. A bulletin names aspects, elevations and slope angles; whumpf lights up every slope that matches, and the whole range recomputes as you drag a slider. | [source](https://github.com/Londopy/whumpf) · [changelog](https://github.com/Londopy/whumpf/blob/main/CHANGELOG.md) |
| **[baldy-closure-routes](https://github.com/Londopy/baldy-closure-routes)** | Maps and notes on which Mt. Baldy peaks and routes sat outside the Angeles National Forest area closure of December 2026, which the Forest Service ended on December 7. One person's reading of the order, not legal advice. | [maps](https://londo.me/baldy-closure-routes/) · [source](https://github.com/Londopy/baldy-closure-routes) · [changelog](https://github.com/Londopy/baldy-closure-routes/blob/main/CHANGELOG.md) |
| **[ropesim](https://github.com/Londopy/ropesim)**<br>[![PyPI](https://img.shields.io/pypi/v/ropesim?label=pypi)](https://pypi.org/project/ropesim/) | A climbing rope physics engine for lead falls: impact force, rope stretch, friction through each carabiner and what the belayer does to the catch. A Rust core with a Python library, a command line, a terminal UI and a 3D desktop app on top. `pip install ropesim` | [PyPI](https://pypi.org/project/ropesim/) · [source](https://github.com/Londopy/ropesim) · [releases](https://github.com/Londopy/ropesim/releases) · [changelog](https://github.com/Londopy/ropesim/blob/main/CHANGELOG.md) |

## How they fit together

socal-snowpack-sim is the model and the terrain. snowrose imports it as a library and
feeds it real weather instead of simulated winters. whumpf starts from the other end, with
a published bulletin instead of a model. snow-pit-tests, baldy-closure-routes and ropesim
stand on their own.

The reading that goes with them is at [Kickstep](https://kickstep.londo.me/), a site on
backcountry snow and mountain travel. Its [tools page](https://kickstep.londo.me/tools/)
says what each of the snow projects is good for and what it cannot tell you.

## Issues and contributions

Bugs, questions and pull requests go to the project's own repo, where its contributing
guide is. This repo only holds the index.

## More from Londopy

[ham-radio-tools](https://github.com/Londopy/ham-radio-tools) ·
[security-tools](https://github.com/Londopy/security-tools) ·
[medical-tools](https://github.com/Londopy/medical-tools) ·
[python-libraries](https://github.com/Londopy/python-libraries) ·
[agent-skills](https://github.com/Londopy/agent-skills) ·
[scoop-bucket](https://github.com/Londopy/scoop-bucket) ·
[everything, on londo.me](https://londo.me)

## License

This index is [MIT](LICENSE). Each project has its own license in its own repo.
