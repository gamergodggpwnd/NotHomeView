# NotHomeView

[![Create NotHomeView dashboard](https://img.shields.io/badge/Create%20NotHomeView%20dashboard-18bcf2?logo=homeassistant&logoColor=white)](https://my.home-assistant.io/redirect/lovelace_dashboards/)

**Settings > Dashboards > Add dashboard** > tap the **NotHomeView** card.

Or use the **Create NotHomeView dashboard** button in the Home Screen card editor or in Settings > General. It also pops up once for admins.


Apple‑HomePad‑style frosted‑glass cards for Home Assistant (V2): Home Screen, thermostat, lights, scenes, Media / Now Playing,
TV, calendar, camera, battery, people, garage chooser, screensaver settings, edit button and more, each with a visual editor.
New in V2: the Activity Bar (media, games, timers, charging) and Settings > Activity Bar, the Media | Game switcher, Night / Day
themes with a label halo, a time‑of‑day screensaver, custom Home Screen apps, a redesigned Home app and Recently Updated.

Requires **Wallpanel**, **card-mod** and **browser_mod**; optional: kiosk-mode, button-card, layout-card, auto-entities. The matching **HomeView Glass / Light** themes (card‑mod), the style helper and example
dashboards are in the repository (`themes/`, `button_card_templates/`, `examples/`); see the README for setup.

**v2.0.5:** New dashboards show a welcome guide popup once, covering Add Apps, Add Widgets, Assistant, Settings and User Profiles. A fresh setup puts Photos (small), Calendar (small) and Reminders (small) on the Home Screen. Removed the Now Playing, Glass, TV Player, TV and My Home widget cards from the widget editor. Existing dashboards that use them still show them. Fixed "Could not save: the Home Screen changed since it loaded" on a newly set-up dashboard. Fixed the clock screensaver hanging when dismissed. Swiping from the left edge opens the Home Assistant sidebar in landscape. Fixed the Photos app freezing on swipe or next/previous. Wallpaper and screensaver can sync per profile, with an on/off setting in Settings › Wallpaper and Settings › Faces. This is on by default; turning it off keeps the shared wallpaper. Adding or deleting apps and cards now stays on the profile where the change was made. Nothing covers apps or cards in Home Screen edit mode in portrait.
