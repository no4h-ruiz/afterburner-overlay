<h1 align="center">Afterburner Overlay - GPU and Fan Monitoring Overlay for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-44cc11?style=flat" alt="Version 2026"></p>
​
<p align="center"><i>Afterburner Overlay - hardware monitoring overlay, GPU temperature display, fan speed tracking, frame rate logging</i></p>

<p align="center"><img src="./assets/cover.png" alt="Afterburner Overlay on Windows, reference page banner" width="100%"></p>

<h2 align="center">Open the Setup Guide</h2>

<p align="center">
  <a href="https://no4h-ruiz.github.io/afterburner-overlay/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A systems integrator and avid flight sim player who has used Afterburner Overlay for about two years. They use it to watch GPU thermals, fan behaviour and frame times during long sessions, then log the data for customer builds and their own tuning.

## Opening question

> Q: What does Afterburner Overlay look like in your day-to-day use?

It sits in the corner during almost every game I run. The GPU temperature readout and the fan speed line are the two things I glance at constantly. I keep the overlay small and semi-transparent so it never covers the HUD, and the frame rate logging runs quietly in the background all session.

## On the workflow
​
> Q: How do you start a session with Afterburner Overlay?

I open the overlay settings first and pick the profile I want, usually a minimal one, then set the logging folder and confirm the GPU temperature and fan speed sensors are ticked. Starting the logger before the game launches means the first minutes of load are captured, which is where the interesting thermal spikes happen.

> Q: What do you adjust or watch mid-session?

Mid-session I mostly watch the GPU temperature graph and the frame rate graph side by side. If the temperature curve keeps climbing, I check whether the fan speed track is actually rising with it. Sometimes I toggle the frame rate logging off and on to isolate a stutter, then leave the graphics card panel untouched.

> Q: How do you finish and hand over the data?

When the session ends I stop the logger and open the log file in the overlay's graph viewer to check the min, max and average figures. If it was a customer build I export the CSV and attach it to my notes, usually with a screenshot of the GPU temperature and fan speed curves.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Colour coding | best kept at defaults |
| Frame time graph | worth learning early |
| Fan curve alarms | overrated in 2024 |
| Overlay opacity | lower than you think |
| CSV export | more useful than screenshots |

## Closing question
​
> Q: What would you tell someone starting with Afterburner Overlay today?

Set a temperature threshold alert on day one, not later. It takes a minute in the hardware monitor settings, and it turns the overlay from something you look at into something that tells you when to look. I would also cap the log file size at the same time.

## Notes

Afterburner Overlay is an independent project and is not affiliated with or endorsed by any graphics card, motherboard or game engine vendor. Mentioned brand names remain the property of their respective owners.

<!-- m:ed81bb3d59 -->

