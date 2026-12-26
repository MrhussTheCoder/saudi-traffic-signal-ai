# Event-Driven Multi-Agent AI for Traffic Signals at Saudi Junction Types

**Hussain AlMoosa** | Mawhiba Ibdaa 2027, Robotics and Intelligent Machines (Machine Learning)

Many traffic signals run on settings chosen when they were installed, while traffic keeps growing.
This project tests whether a team of communicating AI agents, one per junction, can do better than
the sensor-based signal control used today, even after an engineer has re-timed it for the current
traffic. Each agent also decides *when* to act, instead of following a fixed timer.

![The AI controlling the centre junction](figures/demo.gif)

*A real simulation run at the centre junction, shown at five times normal speed. Coloured bars are
the signals. Cars are yellow and orange, trucks are red.*

## Main result

Tested on 30 unseen simulated days at each of three traffic levels (today, +15% and +30%), in 9 test
sets of 10 days:

| Compared with | Average delay per vehicle | Statistically significant |
|---|---|---|
| Controller re-timed by an engineer | **3 to 11% lower** | 7 of 9 test sets |
| Installed timing | **3 to 16% lower** | 8 of 9 test sets |

Compared with the installed timing, the AI also cut stops by 11 to 20% and the average side-street
wait by 40 to 55%.

![Main result](figures/main_result.png)

*The first of the three groups of test days. Here the lead over the re-timed controller is
significant at +15% traffic only; n.s. means not significant.*

## The road network

Five junction types found in Saudi cities, connected in one network: a 4-way grid, a median U-turn,
a freight artery with 35% heavy vehicles, a T-junction and a major-minor junction. Signal timing
follows a real 2024 Riyadh controller sheet, clearance times follow the Saudi Highway Code, and
simulated drivers are calibrated to measured Saudi driving behaviour.

![Network](figures/network.png)

## How it works

![How it works](figures/how_it_works.png)

- **One agent per junction.** Each reads its own traffic and exchanges messages with its neighbours.
- **It chooses its own moments.** A junction decides again only when its judgement of the traffic has
  changed enough. This needs about half as many decisions as deciding every 2 seconds.
- **It is built to be fair.** The agent is penalised for long waits, which discourages it from keeping
  the main road green and forgetting the side streets.
- **Five trained networks are combined** into one controller.

## Were side streets treated fairly?

Waiting times on side streets were measured separately and never used as a training score. The AI's
worst side-street wait was never longer than the re-timed controller's in any test set.

![Side streets](figures/side_streets.png)

## Limitations

- **It fails under long overload.** Over a full hour at +30% traffic, the AI was 18% worse than the
  re-timed controller on all 5 days tested. Fixing this is the next step.
- **One network is not enough.** A single trained network did not beat the re-timed controller. The
  lead comes from combining five.
- **Simulation only.** Traffic is generated, sensors are perfect, and there are no pedestrians,
  buses, accidents or weather. This is a proof of concept, not a system ready for real streets.

![Full hour](figures/full_hour.png)

## Next steps

1. Fix the weakness under long overload
2. Test with failed sensors and with measured Saudi traffic
3. A field trial where the AI only gives suggestions beside a real controller

## Code

The code and trained networks are not public. They are available to reviewers and judges on request.

Copyright (c) 2026 Hussain AlMoosa. All rights reserved.
