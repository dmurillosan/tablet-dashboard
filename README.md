# Tablet Dashboard

An always-on wall-tablet dashboard I wrote in Python: the time, weather, the family calendar and live commute times in one glance, with dozens of animated themes.

![Dashboard home with clock, weather, agenda and traffic panels](screenshots/01-home.png)
*Home: large clock and date, current weather with hourly and 7-day forecast, today's agenda, and drive times to saved places (place names replaced).*

## Overview

I wanted one screen by the door that answers the morning questions: what time is it, what is the weather doing, what is on the calendar, and how long will the drive take right now. Commercial dashboards either need a cloud account or burn through paid map API calls, so I built my own. A small Python server gathers calendar, weather and traffic data, caches it, and serves a full-screen web page made for a 1280x800 tablet. The tablet only ever talks to my server; the server decides when it is worth calling the upstream APIs.

This repository holds the documentation and pictures. The source code is not included.

## Architecture

```mermaid
flowchart LR
  weather["Open-Meteo<br/>weather"] --> server
  cal["Radicale<br/>CalDAV calendar"] --> server
  routes["Google Routes API<br/>live traffic"] --> server
  subgraph lxc["LXC 111, Brazilnode2 (Tailscale-only)"]
    server["Python server<br/>ThreadingHTTPServer"]
    cache["TTL cache<br/>serves last good value"]
    sched["Quota-aware scheduler<br/>active hours, monthly cap"]
    server --> cache
    sched --> server
  end
  sched -.->|"limits paid calls"| routes
  server -->|"HTTPS via Tailscale Serve"| tablet["Wall tablet (PWA)<br/>1280x800"]
```

*The tablet only ever talks to my server. The server caches every upstream source and decides, within a monthly quota, when a live traffic call is worth making.*

## Walkthrough

### Home screen

*Pictured at the top of this page.*

The home screen is readable from across a room. Weather shows the current conditions, "feels like", highs and lows, the next hours, rain chance, wind, humidity, sunrise and sunset, and a 7-day strip with temperature bars. The traffic panel lists drive times to saved places with a traffic status for each. Outside the hours I set, it says "Paused outside active hours" and keeps the last result instead of spending API calls overnight.

### 7-day calendar

![Week view with seven day columns and events](screenshots/02-week.png)
*Next 7 days: one column per day with all-day and timed events (event titles replaced).*

Tapping the calendar icon opens a week view with one column per day, a count of events still ahead, and arrows to move between weeks.

### Themes

![Theme picker grid next to the dashboard](screenshots/05-theme-picker.png)
*Theme picker: groups such as Calm and Ocean & Nature, each with a preview and a short note (place names replaced).*

The palette button opens the theme picker. There are dozens of animated backgrounds, from flowing light and ocean waves to layered hills, star fields and a "Live Sky" whose sun and moon move with the real time of day. A mood setting (auto, dawn, day, dusk, night) shifts the colors of a theme through the day, and the dashboard can also cycle through themes on its own.

![Dashboard in the light Paper theme](screenshots/06-theme-paper.png)
*Paper: a light theme with warm pastels and a serif clock (place names replaced).*

## How it works

- **Server:** `/opt/tablet-dashboard/server.py` is a Python 3.13 server built on the standard library (`ThreadingHTTPServer`, `urllib`, `tomllib`, `zoneinfo`) plus `icalendar`. Tailscale Serve provides HTTPS on the tailnet; the app is not exposed on the LAN.
- **Data sources:** weather from Open-Meteo (refreshed every 10 minutes), the calendar over CalDAV from my Radicale server on the tailnet (every minute), and drive times from the Google Routes API with live traffic.
- **Cache:** every upstream call goes through a thread-safe TTL cache. If a source fails, the server keeps serving the last good value, so the tablet never calls an external API directly.
- **Quota-aware commute schedule:** each place has its own hours and refresh interval, with faster refresh windows at busy times and a "leave by" time. A monthly cap keeps usage inside Google's free tier, a daily limit is derived from it, and low-priority places are skipped first when the day's budget runs short. Calendar events that have a location can add temporary rows a few hours before they start. Commute refreshes also pause when nobody is home.
- **Configuration:** everything above lives in one TOML config file (timezone, refresh intervals, active hours, routes and per-route schedules).
- **Front end:** a single page installed as a PWA. A network-first service worker keeps the last good page as an offline fallback but never caches API data, so the tablet recovers on its own after network trouble.
- **Service:** `tablet-dashboard.service` runs as a dedicated `dashboard` user with NoNewPrivileges, ProtectSystem=strict, ProtectHome and PrivateTmp, restarts automatically, and starts after `tailscaled`.
- **Hosting:** unprivileged Debian 13 LXC 111 (1 vCPU, 512 MB RAM, 4 GB disk) on Proxmox node Brazilnode2.

## Tech stack

Python 3.13 (standard library HTTP server, `tomllib`, `zoneinfo`), `icalendar`, CalDAV (Radicale), Open-Meteo, Google Routes API, HTML/CSS/JavaScript with animated canvas backgrounds, PWA service worker, TOML configuration, systemd, Tailscale Serve, Debian 13 LXC on Proxmox VE.
