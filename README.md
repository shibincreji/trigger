# TRIGGER 2K23

The website for TRIGGER 2K23, a national-level technical symposium held on 11 April 2023 by the Department of Computer Science and Engineering at RajaRajeswari College of Engineering, Bangalore.

Live at [trigger2k23.netlify.app](https://trigger2k23.netlify.app).

## What is on it

- **Home**: what the event is, the event categories, featured speakers and an FAQ
- **Schedules**: the agenda for the technical, non-technical and sports events, with registration links
- **Speakers** and **Organizers**: the guests, and the team behind the event

The site is responsive, with a separate header and side menu for phones.

## Built with

React 17, React Router, Tailwind CSS 2 (through CRACO) and Create React App. There is no backend: speakers, schedules, organizers and FAQs are plain files in `src/data`.

## Run it

```bash
npm ci --legacy-peer-deps
```

```bash
npm start
```

On Node 17 or later, Create React App 4 needs an extra flag:

```bash
NODE_OPTIONS=--openssl-legacy-provider npm start
```

Use the same flag with `npm run build`.

## Made by

[Shibin C Reji](https://github.com/shibincreji) and [Sanskar Drolia](https://github.com/sanskardrolia)
