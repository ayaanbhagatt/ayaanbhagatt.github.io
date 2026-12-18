---
layout: default
title: 3D Scanner
permalink: /3d-scanner-progress/
---

{% include navigation.html %}
{% include eye-background.html %}

<style>
#main_content .scanner-entry { max-width: 740px; margin: 2rem auto 4rem; font-size: clamp(18px, 2vw, 21px); line-height: 1.5; overflow-wrap: anywhere; }
.scanner-entry h1, .scanner-entry h2 { line-height: 1.15; margin: 1.4em 0 .5em; }
.scanner-entry p { margin: 0 0 1em; }
.scanner-entry figure { margin: 1.5em auto; text-align: center; }
.scanner-entry figure img, .scanner-entry figure video { display: block; width: 100%; height: auto; margin: 0 auto; }
.scanner-entry figcaption { font-size: .82em; line-height: 1.35; margin: .6em auto 0; }
.scanner-entry pre { overflow-x: auto; font-size: .85em; line-height: 1.45; }
</style>

<div class="scanner-entry" markdown="1">

# 3d scanner

Over the past four weeks, Patrick, Sam and I worked on building a 3D scanner using two stepper motors, an Arduino Uno and an infrared distance sensor. I had already made a [spinning scanner](/spinning-scanner/) that printed out distances. This time I wanted to be able to put something in front of the scanner, run one Python file and see the shape of the object on my computer.

## week 1

Our original idea was to rotate the object, scan it at different heights and stack those scans on top of each other. At this point we had one motor working and could get readings from our sensor. My main issue was figuring out how to keep track of where each reading came from. I could have a whole list of distances and still have no idea where to put a single point.

We connected a Sharp 2Y0A21 sensor to A0. The Arduino gave us a number from 0 to 1023, which we multiplied by 5 and divided by 1023 to get the voltage. I initially thought converting that to centimeters would be just as straightforward. If you look at the graph in the [sensor datasheet](https://global.sharp/products/device/lineup/data/pdf/datasheet/gp2y0a21yk_e.pdf), the voltage drops a lot faster up close than it does farther away. We ended up using `33.895 / voltage - 4.737` to approximate the distance in centimeters and kept readings between 10 and 80 cm.

## week 2

We ended up leaving the object in place and moving the sensor instead. The bottom motor turns the whole assembly left and right (pan) and the second motor tilts the sensor up and down. This made the math easier for me since I could use the number of steps each motor took from the starting position to figure out where the sensor was pointing.

<figure style="max-width:380px">
  <img src="/scanner-assembly.webp" alt="The tilt motor and Sharp sensor mounted above the pan motor on a metal bracket">
  <figcaption>Our setup with the sensor mounted directly on the tilt motor.</figcaption>
</figure>

I spent a decent amount of time trying to figure out why the tilt motor wasn't working. What helped was running a separate motor test. When I pressed R, the motor actually moved, so I went back and checked the connections. Each A4988 driver has a DIR pin that sets the direction and a STEP pin that takes a pulse to move the motor. We had those reversed for tilt. Our working setup used pin 6 for STEP and 5 for DIR on tilt, and 3 for STEP and 2 for DIR on pan.

## week 3

I set up the scan so wherever the sensor was pointing when we started became the center. We aimed it straight ahead at the object and ran the Python script. Python finds the Arduino over USB, sends `INFO` to check that it's connected to our scanner and sends `SCAN` to start. The Arduino moves across a row, tilts up one step and scans back in the opposite direction. At each position it waits 150 milliseconds, takes seven readings and uses the median so one bad reading has less of an effect. It sends the pan position, tilt position and voltage back together on one line over serial.

The easiest way for me to think about the math was to start with something 20 cm straight ahead. On my graph that would be (0, 0, 20). If the sensor tilted up 30 degrees and still read 20 cm, the point would now be 10 cm higher and only about 17.3 cm forward. I used that same idea twice, first to find the height and then to split the remaining horizontal distance into how far right and how far forward the point was.

~~~python
horizontal = distance * cos(tilt)
x = horizontal * sin(pan)
y = distance * sin(tilt)
z = horizontal * cos(pan)
~~~

Python converts the angles to radians before doing this calculation. Matplotlib adds each point to the graph as the data comes in. Together those points form a point cloud, which we also saved as CSV and PLY files.

## week 4

Our first 91-position setup only had seven rows of 13 points each. It was hard to tell what we had scanned, so we increased it to 21 positions across and 11 rows. We ran all 231 positions on a roll of blue tape. The motors still moved one step at a time, so we covered a larger area without getting the points any closer together.

<figure style="max-width:320px">
  <video controls playsinline preload="metadata" src="/tape-demo.mp4" aria-label="The scanner moving in front of the upright tape roll and the live plot on my laptop"></video>
  <figcaption>We stood the roll upright so the sensor could see through it.</figcaption>
</figure>

<figure style="max-width:620px">
  <img src="/tape-scan.webp" alt="Our 3D plot with a gap near the center of the points from the tape scan">
  <figcaption>Python plotted 229 of the 231 samples.</figcaption>
</figure>

I can see a gap in the middle, but I honestly don't think I could've identified the tape from the graph alone. One thing I hadn't considered was that the sensor could pick up whatever was behind the hole and still give us a valid distance. If I did this again I'd scan the tape twice and move just the background between scans to see which points changed. I'd also check our estimate of 200 pulses per revolution on each motor. If that's off, every angle I used in the math is off too.

## groupwork

Patrick and Sam handled most of the wiring and figured out how to mount the two motors and sensor together. I took the lead on the code. I laid out how the Arduino and Python programs would communicate and worked out the math for the point cloud. The tilt issue was where our work overlapped the most. I needed to know exactly how they'd connected the driver to tell whether the pins in my code made sense.

## classroom community

We showed other groups how we put the scanner together and how we built our point field. I explained why we kept the motor positions with each reading. Two points can both be 20 cm away and end up on opposite sides of the graph. Following one measurement from the sensor to the screen made it a lot easier to explain what the code was doing.

## resources + AI use

I built on the starter files `move_and_read.ino` and `read_sensor_and_plot.py`. I used [Pololu's A4988 guide](https://www.pololu.com/product/1182) for the driver connections. The [pySerial documentation](https://pyserial.readthedocs.io/en/latest/pyserial_api.html) and [Matplotlib scatter plot reference](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.scatter.html) cover how Python reads and displays the measurements.

I used [ChatGPT](https://chatgpt.com/) and Codex to help write and debug both programs. I gave ChatGPT my sketch, pin assignments, sensor model and plan for the math. I asked it to add the second motor and write a separate test when tilt wasn't working. I described what happened when I pressed R so we could narrow down the problem. The USB port name on my Mac also kept changing, so I had it write the part that finds the Arduino and checks its response automatically.

I sent it screenshots of the scans, asked it to simplify parts of the code I was having trouble following and had it expand the grid to 231 positions. We tested the changes on the actual scanner. I also used AI to help draft and edit this journal from my notes and our conversation, select the media and format the page for my site.

[Download our Arduino and Python code](/pan-tilt-code.zip)

</div>
