---
layout: default
title: 3D Scanner
permalink: /3d-scanner-progress/
---

# 3d scanner

The first time I got a 3D graph to show up on my computer I was pretty excited, and then I realized that if I showed someone the graph and asked them what we scanned, I honestly had no idea if they could tell. By the end of the four weeks Patrick, Sam and I got our scanner to plot 229 points from a roll of blue tape. The part I was most interested in was what would happen when the sensor pointed straight through the hole.

## week 1 · getting a distance

With my [spinning scanner](/spinning-scanner/) I could already get a motor to turn and print a bunch of numbers. Originally our idea for this project was to rotate the object and stack scans taken at different heights. At the time we had one motor working and could get readings from our sensor. The issue was that if I had a list of distances, even if every single one was right, I still had no idea where to put them on a graph.

We used a Sharp 2Y0A21 infrared sensor connected to A0 on our Arduino Uno. What I got back from `analogRead(A0)` was a number between 0 and 1023. To get a voltage we multiplied that number by 5 and divided by 1023. The slightly annoying part was that doubling the voltage didn't mean the object was twice as close. We used the approximation `distance = 33.895 / voltage - 4.737` in Python to get centimeters and kept estimates between 10 and 80 cm.

## week 2 · why does it only work when I press R?

We ended up keeping the object still. The bottom stepper motor turns the whole setup left and right (pan), and the one mounted sideways tilts the sensor up and down. That way I could keep track of where we were looking by counting how many steps each motor had taken from the center. Each motor had an A4988 driver. One pin tells the driver which direction to go and the other gets a pulse every time you want it to take a step.

<figure style="margin:1.5em auto;max-width:390px">
  <img src="/scanner-assembly.webp" alt="Sharp sensor on a metal bracket attached to the horizontal tilt motor, above the pan motor" style="width:100%;height:auto">
  <figcaption>The bottom motor has to turn everything above it, including the other motor.</figcaption>
</figure>

For a while I was convinced the tilt motor wasn't working. Then I pressed R in the motor test and it moved. I think that was more confusing than when it didn't move at all. We had the connections reversed, so I had to check which wire was actually going to STEP and which was going to DIR. We ended up using pin 6 for STEP and 5 for DIR on tilt, and 3 and 2 respectively on pan. Running that little test saved me from trying to debug the entire scanner every time I wanted to see one motor move.

## week 3 · where does one dot go?

I wanted to be able to run one Python file and have the whole thing go on its own. We pointed the sensor level at the middle of the object and used that as zero. Python finds the Arduino over USB and sends `INFO` to check that it's talking to the scanner. Once it sends `SCAN`, the Arduino moves across a row, tilts one step and comes back the other way. At each stop it waits 150 milliseconds, takes seven readings and picks the middle one after sorting them so one weird reading has less of an effect. It sends the pan steps, tilt steps and voltage back together on one line over serial at 115200 baud.

The way I figured out the math was to imagine the sensor pointing straight ahead at something 20 cm away. That's just (0, 0, 20). Now imagine tilting it up 30 degrees and still reading 20 cm. The point is 10 cm higher because 20 times sin(30°) is 10. It's also only about 17.3 cm forward. That was the part I had to account for before splitting up the remaining distance into left or right and forward. In Python, with both angles converted to radians, it looks like this.

```python
horizontal = distance * cos(tilt)
x = horizontal * sin(pan)
y = distance * sin(tilt)
z = horizontal * cos(pan)
```

Doing that once gives you a dot. Repeating it for every position gives you a point cloud. Python plots the points in Matplotlib as they come in and saves the scan as CSV and PLY files so we can look at it again without running the motors.

## week 4 · scanning a roll of tape

We tried a grid of 13 by 7 positions, which sounds like a decent amount until you realize you only have seven rows to show the entire height of something. We went up to 21 by 11 and actually ran all 231 positions. With the motors still moving one step at a time, that let us see more of what was around the center. The spacing between adjacent readings stayed the same.

<figure style="margin:1.5em auto;max-width:340px">
  <video controls playsinline preload="metadata" style="width:100%;height:auto" aria-label="Scanner aimed at a blue tape roll and the graph updating on my laptop" src="/tape-demo.mp4"></video>
  <figcaption>We stood the tape up so the sensor could see through the middle. The base stayed in one spot.</figcaption>
</figure>

<figure style="margin:1.5em auto;max-width:720px">
  <img src="/tape-scan.webp" alt="Rotated 3D scatter plot of the tape scan showing 229 points from 231 samples, with a gap near the center" style="width:100%;height:auto">
  <figcaption>Our finished scan. Python kept 229 of the 231 measurements.</figcaption>
</figure>

I can make out a gap near the middle, but I wouldn't have guessed it was tape just from looking at this. What I hadn't really thought about was that the sensor can look through the hole and pick up something behind the roll. That would still be a perfectly valid reading. The two readings we filtered out don't tell us where the hole is. If I did this again I'd move the background farther back and scan the same roll twice to see which points moved. I'd also measure how far each motor actually turns. I used an estimate of 200 pulses per revolution, so if that's off, the whole shape can get stretched even when the distances are right.

## groupwork

Patrick and Sam did most of the physical build, including the wiring and mounting the motors and sensor together. I took the lead on the code, laid out how the two programs would work together and worked out the math for the point cloud. The tilt problem was probably the best example of where our parts overlapped. I could change a pin number in a couple seconds, but I needed to know where the other end of that wire went for the change to mean anything.

## classroom community

We showed other groups how we put the scanner together and how we constructed our point field. The easiest way for me to explain it was to follow one reading from the sensor to the graph. If two readings are both 20 cm, they can still end up on completely different sides of the graph depending on which way the motor was facing. That's why we kept the two motor positions on the same line as the reading. It's also what I wish I'd understood when I was staring at a list of numbers in the first week.

## resources + AI use

I started with the class files `move_and_read.ino` and `read_sensor_and_plot.py`. I used [Pololu's A4988 guide](https://www.pololu.com/product/1182) for the driver connections. The [Sharp datasheet](https://global.sharp/products/device/lineup/data/pdf/datasheet/gp2y0a21yk_e.pdf) shows the voltage curve, and the references for [pySerial](https://pyserial.readthedocs.io/en/latest/pyserial_api.html) and [Matplotlib's 3D scatter plot](https://matplotlib.org/stable/api/_as_gen/mpl_toolkits.mplot3d.axes3d.Axes3D.scatter.html) cover the two main parts of the Python program.

I used [ChatGPT](https://chatgpt.com/) and Codex to help write and debug both programs. I gave ChatGPT my Arduino sketch, the pins we were using and the sensor model, and asked it to build on the starter files using my plan for the scan and the math. When tilt didn't move I asked for a separate motor test and told it what happened when I pressed R. I also had it help with connection bugs because the USB port name on my Mac kept changing. It wrote the code to look for the board and check its reply automatically. I sent screenshots of the graphs back, asked it to simplify the code so I could follow it and had it expand the grid from 91 to 231 positions. We tested those changes on our hardware. I also used AI to organize and draft this entry from my notes and our conversation, pick the photos and video, and format it for my site.

[Download our Arduino and Python code](/pan-tilt-code.zip)
