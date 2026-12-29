# Project BALDR

Affordable, open-source, climate-adapted thermal-imaging UAV platform for search and rescue.

**[Read the Snowy Owl project brief](PROJECT-BRIEF.md)** · December 28, 2026

See the estimated $1,200 hardware budget, how the thermal and visible cameras work together, and what remains to be tested in cold weather.

BALDR aims to extend the useful life of the 3DR Solo with accessible thermal imaging and modern companion computing. The design goal is an affordable platform for smaller organizations; cost and operational performance have not yet been validated.

## Aircraft family

| Variant | Environment | Status |
| --- | --- | --- |
| Snowy Owl | Cold regions | Active prototype |
| Tawny Owl | Temperate regions | Future concept |
| Desert Owl | Hot regions | Future concept |

Snowy Owl is the sole active development aircraft.

## Prototype architecture

- 3DR Solo airframe and original controller, running Open Solo.
- Raspberry Pi 4 Model B companion computer.
- Skydroid C12 Pro visible and thermal camera with wired Ethernet.
- Independent compressed video streams to a ground-control application.
- Planned battery modernization and climate-specific enclosure and thermal management.

## Development status

Bench testing has demonstrated dual video, automatic video startup, receiver reconnection and receiver handoff. Initial controller-to-gimbal movement has also been demonstrated, but motion is not yet satisfactory. Video latency and intermittent dropouts remain unresolved.

Battery, power, environmental, structural and flight qualification are outstanding. This is a development prototype, not a flight-ready or certified search-and-rescue product.

## Publication and licensing

Original project software is intended to be released under GNU GPL v3.0 (see LICENSE). Third-party components retain their respective licenses. Detailed build instructions and source files will be published selectively after review. No third-party proprietary designs or firmware are included in this initial release.
