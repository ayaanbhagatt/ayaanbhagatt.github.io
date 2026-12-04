---
layout: default
title: 3D Scanner Progress Log
permalink: /3d-scanner-progress/
---
{% include navigation.html %}
{% include eye-background.html %}

# 3D Scanner Progress Log

So far this unit, my group got one A4988 stepper driver working and got readings from the distance sensor. We’re still at the breadboard stage, so the next thing to figure out is how to make the motor and sensor work together during a scan.

## Overall plan

The idea is to rotate an object in small steps and take a distance reading at each position. One full turn would give us a slice of the object. Then we can change the height, repeat the scan, and use those slices to build up a rough 3D shape.

## Where we are now

We have the Uno, breadboard, A4988 driver, and stepper motor set up for testing. One driver can move the motor, and the sensor gives us readings. Getting those two pieces working gave us a starting point before we add the second driver.

![Breadboard prototype with the Uno, A4988 stepper driver, jumper wires, and stepper motor]({{ '/3d-scanner-circuit.jpg' | relative_url }})

*Our breadboard setup for the first motor test.*

<video controls playsinline preload="metadata" width="360" poster="{{ '/3d-scanner-circuit.jpg' | relative_url }}" aria-label="Seven-second clip of the 3D scanner breadboard setup">
  <source src="{{ '/3d-scanner-demo.mp4' | relative_url }}" type="video/mp4">
</video>

[Watch the seven-second bench-test clip]({{ '/3d-scanner-demo.mp4' | relative_url }})

## What I learned

The part I had to think through was how the motion and the readings fit together. A distance reading only helps us rebuild the shape if we know where the motor was when we took it. Having a working motor setup and a working sensor gives us something to compare against when we start testing both in the same loop.

## Next steps

1. Wire and test the second A4988 driver on its own.
2. Program the Uno to move one step or a fixed number of steps, let the setup settle, and record the distance with the motor position.
3. Try one full turn with a simple object, like a cylinder, and plot the readings. If the first slice looks right, repeat it at another height.

## Reference

[Pololu’s A4988 stepper driver guide](https://www.pololu.com/product/1182) covers the wiring, what the STEP and DIR pins do, and how to set the current limit. It’s a reference for setting up the second driver.
