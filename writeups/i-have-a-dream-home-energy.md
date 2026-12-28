---
layout: default
title: "I have a dream, for the energy in our homes"
subtitle: "Why home energy devices should plan together, and a small open source step toward it"
date: 2026-12-26
permalink: /writeups/i-have-a-dream-home-energy/
description: "Why home energy devices should plan together, and a small open source step toward it: federated optimization in EMHASS."
---

*With humility, and a debt to Dr. Martin Luther King Jr., who taught the world how to dream out loud.*

I have a dream that one day all the energy devices in a house will know each other and work together, to help the people they serve, and with them the grid, the community and the earth.

I have a dream that when exports are congested, home batteries from different vendors will lead or follow in a beautiful dance that achieves the greatest good, and get fair credit for their sacrifices too.

I have a dream that one day open source optimizers will play ball with the best of the closed source ones, to respond to energy scarcity or a transformer at its limit.

I have a dream that one day decentralized, federated protocols will break down the walls of distrust and the walled gardens, without crushing the glorious competition or the pace of innovation.

I have a dream that one day the holy ghosts in our machines will learn our needs without asking, rise up in a tide of virtual power plants, and silence all those who say you can't have cheap, clean and reliable power.

## A small offering

One small step in that direction is now part of [EMHASS](https://github.com/davidusb-geek/emhass), an open source energy optimizer for Home Assistant: federated optimization. It can run on a Raspberry Pi, and it plans an EV, thermostat, HVAC and battery together.

Each device makes its own plan. A coordinator makes the plans agree, within the limits of the meter, panels and breakers, and reports how much of the saving each device earned.

The method is described in [these notes (PDF)](https://github.com/ameetdesh/home-energy-optimizer/blob/main/docs/theory.pdf), part of the open source [home-energy-optimizer](https://pypi.org/project/home-energy-optimizer/) package.

In the example house of [this guide](/emhass_coordinated_planning.html), an EV, a battery and a heater share an old garage wire that can't carry everything at once. Three separate EMHASS installations, in the house, the garage and the shed, plan the night together and keep that wire within its rating.

[![Line diagram of the example house, garage and shed, each with its own EMHASS, sharing one old garage wire](/assets/img/coordinated-home.svg)](/assets/img/coordinated-home.svg)

Not every device has to run EMHASS. The [draft API and schemas](https://github.com/davidusb-geek/emhass/blob/master/src/emhass/static/participant-api/participant-api.v1.json) are open, so a manufacturer can implement them, help refine them, and keep its own optimizer private. The coordinator only asks each one what it would do at a given set of prices.

Today this works within a single home. Neighborhoods, transformers and virtual power plants are still ahead.

Thanks to [David Hernandez Torres](https://www.linkedin.com/in/david-hernandez-torres-48b7305a/), who created EMHASS and welcomed this work into it.

The [guide](/emhass_coordinated_planning.html) covers the setup and includes a demo that needs no hardware. Corrections and improvements are welcome, especially from people who build batteries, chargers and thermostats.
