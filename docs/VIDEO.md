# Video architecture and bench findings

The C12 Pro supplies two compressed HEVC streams over wired Ethernet. The Raspberry Pi forwards each stream as RTP without decoding or re-encoding. The ground application displays both streams using MAVLink camera discovery. The current bench wireless path uses the Pi's own Wi-Fi connection to the Solo controller, not a qualified airborne SoloLink video path.

## Observations

- Direct camera Ethernet: zero ping loss in the recorded test.
- Native visible HEVC over home WLAN: approximately 200–350 ms end-to-end in a bench photograph.
- Native Solo controller network: approximate snapshots of 327, 428 and 959 ms, with intermittent video loss.
- Wireless ping averages approximately 38–44 ms, with peaks of 175–263 ms in short tests.
- Increasing receiver buffering produced growing delay and eventual video loss.
- Automatic startup, receiver rediscovery and device handoff demonstrated on bench.

These are approximate observations under differing conditions, not controlled comparative benchmarks. Camera encoding and receiver decoding contribute latency; wireless delivery and receiver behavior are leading suspects for variable delay. Sender counters alone do not prove packet delivery.

## Next tests

Compare identical camera streams with a wired receiver and then the wireless path; capture receiver RTP sequence gaps, jitter and decoder logs during a freeze. Measure the same configuration before comparing companion computers. Preserve the working automatic service.

## Software release review

The prototype installer is not yet published: it embeds machine-specific paths, network assumptions and experimental discovery behavior. A portable configuration, dependency documentation, receiver/watchdog tests and review of third-party licensing are required before release. No flight readiness claim.
