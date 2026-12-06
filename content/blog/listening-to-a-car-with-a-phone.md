---
title: Can a phone tell what's wrong with a car?
date: 2026-12-06
summary: The first months of Acoustic Car Mechanic, a side project that records what a phone feels in a moving car. An Android logger, a Python analysis program, and what the data says so far.
tags: [android, kotlin, python, signal-processing]
---

Every car has noises its driver learns to ignore, until one of them turns out to be a wheel bearing.
A mechanic often recognises a fault by ear. A phone has a microphone, an accelerometer, a gyroscope and
GPS. So the question behind this project is simple: **could a phone in the cabin notice that a car
sounds or vibrates differently than it should?**

I call it *Acoustic Car Mechanic*. This post is about the first part, which turned out to be most of the
work: getting data I can trust.

## Narrowing the question

I started with research instead of code. Two findings shaped everything after:

- **There is almost no public labelled data** of cars with known faults. The best results in the
  literature come from companies that collected their own recordings with help from service centres.
- **A phone can't diagnose everything.** Wheel imbalance, tyre pressure, wheel bearings and belts leave
  a trace a phone can plausibly pick up. Many other faults don't.

So the goal changed from "an app that diagnoses faults" to something more honest: learn what a healthy
car looks like, and detect when it **changes**. That only needs recordings of normal driving, which I
can make myself. And before any of that, I need to know what the phone actually measures.

## The logger: an Android app that only records

[car-sensors-android](https://github.com/mmileticc/car-sensors-android) is a native Kotlin app. It doesn't
diagnose anything. It records raw sensor data and computes a few things live, so I can check the
numbers during a drive.

The phone (a Redmi Note 13 Pro+) sits in a holder on the air vent. The accelerometer and the gyroscope
run at the fastest rate the phone allows, which is **420.8 samples per second** with practically no
jitter. That means I can see vibrations up to about 210 Hz, enough for engine and wheel frequencies. GPS
runs at 1 Hz and is the independent reference for speed.

A few problems were more interesting than I expected:

- **Which way is forward?** The phone can be tilted any way in its holder. "Up" comes from a slow
  average of the accelerometer, since at a steady speed that average is gravity. "Forward" is the
  horizontal direction in which the phone's acceleration best matches the change in GPS speed.
- **Android's gravity sensor didn't work.** On this phone, `TYPE_GRAVITY` leaked real acceleration. The
  correlation between the phone's forward acceleration and GPS was 0.17. After switching to my own
  low-pass filter, it went up to about 0.8.
- **Free cross-checks from physics.** The heading from the gyroscope matches the GPS heading with a
  correlation of 0.97. In a curve, lateral acceleration should equal speed × yaw rate. That check
  still doesn't line up well, which tells me the axes need more work.
- **Two vibration bands.** One signal is split with Butterworth filters into the **engine** band (above
  10 Hz, all three axes) and the **road** band (1 to 10 Hz, vertical only). The road band shows potholes
  and speed bumps. They hit 2 to 2.7 m/s², while smooth asphalt stays around 0.22.
- **Labels from the driver.** Buttons mark potholes, speed bumps and idling. The press always comes a
  moment late, so the app looks back up to five seconds for the bump that caused it. The threshold for
  "this was a bump" went from 0.25 to 0.4 m/s² after real drives showed too many false regions.

Everything is written as plain CSV on one shared clock, flushed to disk every second, so a crash loses
at most a second. It comes to about 140 MB per hour. There is also a log-only mode with no screen
recording and no microphone, because a microphone in a car records conversations too.

## The analysis: Python, after the drive

[car-sensors-analysis](https://github.com/mmileticc/car-sensors-analysis) takes one recorded session and
produces a report with numbers, tables and plots. It covers data health, vehicle axes, turns, the engine
spectrum, vibration by speed, and the driver's markers. It uses pandas and SciPy, and the same code runs
as a small FastAPI service, so I can upload a session from my phone right after a drive.

The tests are my favourite part. They build a **synthetic drive with a known truth**: a known phone
tilt, a known engine tone, one turn and one bump. Then they check that the analysis gets all of them
back. Without that, I could never tell a bug in the code from something strange in the car.

![Drive overview: GPS speed, forward acceleration from the accelerometer against GPS, and lateral acceleration](images/blog/acoustic-car/overview.webp)

The middle plot shows the core idea working: the phone's forward acceleration (blue) follows the change
in GPS speed (orange). The bottom plot shows the lateral check that still doesn't agree.

## What the data says so far

![Vibration spectrogram of a highway drive, with the speed below it](images/blog/acoustic-car/spectrogram.webp)

This is three and a half minutes on the highway at 80 to 104 km/h. Each bright line is a frequency
that keeps vibrating the car, and most of them go up and down with speed. The strongest one sits around
**13.8 Hz**.

That number has two possible explanations. It could be an engine harmonic. But a tyre about 63 cm across
also turns about 13 times a second at 95 km/h. I don't want to guess, so the next step is ground truth.
I'll record the engine's real rpm from the car's ECU over the diagnostic port (it's a Fiat Stilo 1.9 JTD)
at the same time as the phone, holding fixed rpm levels while standing still. The same session will
check whether the air conditioning changes the idle signature, which I've seen once and want to
confirm.

Other open issues I found along the way:

- The phone overheated on the first drive (the sun, the screen recording, or both), and sensors can
  slow down when the screen is off. The latest build holds a wake lock and logs the phone's power state, so the next drives will
  show whether 420 Hz holds.
- The holder is flexible, so absolute vibration levels change with how the phone sits. The shape of the
  spectrum and the ratios between bands are more reliable than raw amplitudes.

## What comes next

None of this is machine learning yet, and that's on purpose. First come clean data, reliable labels
and a healthy baseline that repeats across days and roads. After that comes anomaly detection trained
only on normal drives, and later recordings before and after real repairs. Those are the most valuable
data, and the hardest to get.

I'll write more as the measurements come in.
