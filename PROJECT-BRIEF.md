# Project BALDR | Snowy Owl

**An open-source thermal imaging drone for rural search and rescue**

PG Productions LLC · Montana · December 28, 2026

Can a small search and rescue team put thermal imaging in the air for about the price of a new consumer camera drone? Project BALDR is exploring that question with **Snowy Owl**, a thermal search aircraft built from a discontinued 3DR Solo.

For rural teams, the value of an aircraft depends on what it can tell a crew on the ground. In Montana, a search may cover miles of open country cut by coulees, creek bottoms and fence lines. As daylight fades and temperatures fall, a useful aircraft has to help searchers decide where to look next and stay airborne long enough to make a difference.

## Why we chose the 3DR Solo

The first item in our budget was **$150 for a used 3DR Solo and its controller**. A team starting from scratch could look for a secondhand Solo just as we did. The price and condition of the aircraft will vary.

What makes the Solo useful is the access its [open-source flight software](https://diydrones.com/profiles/blogs/introducing-opensolo) gives us. We can use the original controller to aim a replacement camera and add an onboard computer to deliver both thermal and visible video. On a drone with proprietary camera connections or locked software, those same changes may be impractical. This conversion is specific to the Solo.

## What a finished Snowy Owl is likely to cost

As of December 28, 2026, we estimate **about $1,200 in hardware for one complete thermal search build**. That figure includes the aircraft itself. It also allows for buying the onboard computer and storage, even though we reused equipment in the prototype.

| Aircraft or package | Estimated build cost or new U.S. price | Camera capability |
| --- | ---: | --- |
| **Snowy Owl** with controller, two batteries and charger | **About $1,200** | Visible and thermal |
| [DJI Mini 5 Pro](https://www.beachcamera.com/collections/drones/products/dji-mini-5-pro) with RC-N3 and one battery | $759 sale · $999 regular | Visible only |
| [DJI Mini 5 Pro Fly More Combo](https://www.beachcamera.com/products/dji-mini-5-pro-fly-more-combo-dji-rc2) with RC 2, three batteries and charging hub | $1,099 sale · $1,299 regular | Visible only |

**Snowy Owl is about $100 above the Fly More Combo’s sale price and $100 below its regular price.** The base Mini 5 Pro costs less. What the extra money buys in our build is a thermal view alongside the visible image, a capability the [Mini 5 Pro’s camera](https://www.dji.com/ca/mini-5-pro/specs?set_region=CA) doesn’t offer.

Beach Camera’s new DJI packages are retail products. Snowy Owl is a prototype that requires assembly and testing. Our estimate covers the camera, battery conversion, computer, Remote ID module, anti-collision light and installation materials in addition to the items shown. It assumes an existing phone or tablet and excludes labor, development spares, cosmetic work and the optional multispectral camera. The final cost may change as we test the cold-weather enclosure.

## What a search team could see

Imagine a crew searching a coulee at dusk. A warm spot appears in the thermal view near a fence line. The operator checks the visible image alongside it and picks out a bend in the creek and a nearby gate. Now the operator can give the ground crew a landmark and a possible way in.

A heat signature alone can’t tell the crew whether they’ve found the missing person. The benefit of seeing both views at once is that the operator can keep track of the heat source while describing where it is. That could help a team decide which stretch of rough ground warrants a closer look before sending people in on foot.

## Keeping the battery warm with heat already on board

One of the questions we’re researching is whether the same computer that handles the camera feeds can also help keep the flight battery warm. The computer gives off heat while it works. In winter, we want to put some of that heat to use before it escapes into the outside air.

The proposed design would recirculate air warmed by the onboard electronics through an insulated battery compartment. The aim is to slow the battery’s cooling and preserve more useful flight time in the cold **without increasing the aircraft’s electrical load**. That matters because every watt drawn by a dedicated heater comes from the same battery that keeps the aircraft airborne.

We’re exploring interchangeable battery covers so the aircraft can shed heat in summer and retain it in winter. The key question is how much warmth actually reaches the battery in moving air. We plan to compare flights with and without heat recirculation under similar conditions, tracking battery and computer temperatures, total power draw and time in the air with the same landing reserve. Any power used to move the air counts in that comparison. We haven’t yet measured an endurance gain.

## What works today

On the bench, Snowy Owl has displayed live thermal and visible video together on a tablet. A small onboard computer, the Raspberry Pi 4B, delivers both views from the Skydroid C12 Pro camera. The operator can tilt the camera using the paddle on the original Solo controller.

We’ve also demonstrated automatic video startup, reconnection after an interruption and a handoff from a tablet to a phone. For a search crew, the practical goal is simple. If the team changes displays, the operator should be able to get back to the search without rebuilding the video connection by hand.

## What field trials need to prove

Video still lags and occasionally cuts out, and the camera tilt responds too slowly. We need to improve both, verify the structure and power system, and establish a reliable flight baseline before comparing cold-weather configurations.

Controlled search exercises will address a different question. Can an operator spot a known target, keep it in view and guide a ground crew to the right location? Recording the terrain, light, weather and time required to locate each target will help teams understand where the aircraft is useful and where it falls short.

**Snowy Owl is a development prototype. It has not been cleared for operational searches.**

## A design other teams can build

We plan to publish reviewed software, build instructions, an itemized parts list and test results. A team considering a used Solo should be able to judge its condition, price the conversion locally and decide whether it has the skills and time to build and maintain the aircraft.

Snowy Owl is the only aircraft in active development. Lessons from Montana’s cold-weather trials could inform two future designs, **Tawny Owl** for temperate regions and **Desert Owl** for hot climates.

[Explore Project BALDR on GitHub](https://github.com/roscoemcqueen/project-baldr)
