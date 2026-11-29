# ◪ Origami Notifications

<div>
<a href="https://github.com/hazymorning/origami_notifications/releases/latest"><img alt="Latest release" src="https://img.shields.io/badge/Release-V1.7.0-F6F4F1?labelColor=181715"></a>
<a href="https://github.com/hazymorning?tab=repositories&q=origami"><img alt="Origami suite" src="https://img.shields.io/badge/Origami-Suite-F6F4F1?labelColor=181715&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMyIgeT0iMyIgd2lkdGg9IjE4IiBoZWlnaHQ9IjE4IiBmaWxsPSJub25lIiBzdHJva2U9IiNGNkY0RjEiIHN0cm9rZS13aWR0aD0iMiIvPjxwb2x5Z29uIHBvaW50cz0iMjEsMyAyMSwyMSAzLDIxIiBmaWxsPSIjRjZGNEYxIi8%2BPC9zdmc%2B"></a>
</div>

<br>

<img alt="The closed card in light and dark mode, with a washer that finishes in 34 minutes and rain from 15:00 while two windows are open" src="https://raw.githubusercontent.com/hazymorning/origami_notifications/main/images/hero.webp">

Origami Notifications is a notification card for Home Assistant. It shows one thing at a time, like a door that's still open, a running timer or rain later today. When nothing needs attention, the card hides.

Home Assistant's own notifications and updates show up without any setup, and admins also see repairs. For everything else, pick the entities to watch, and the card shows each one only while it matters.

[![Open Origami Notifications in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=hazymorning&repository=origami_notifications&category=plugin)

[Get started](#get-started) · [Using the card](#using-the-card) · [Examples](#examples) · [Reference](REFERENCE.md)

## Get started

<details>
<summary><b>Install the card</b></summary>

<br>

Origami Notifications needs Home Assistant 2026.4 or newer. Open it in HACS with the button above. If HACS asks to add the repository, select **Add**. Then select **Download** and reload the page.

Without HACS, copy [`dist/origami-notifications.js`](https://github.com/hazymorning/origami_notifications/blob/main/dist/origami-notifications.js) to `/config/www`. Then add `/local/origami-notifications.js` as a **JavaScript module** under [Resources](https://my.home-assistant.io/redirect/lovelace_resources/) and reload the page.

</details>

<details>
<summary><b>Add the card</b></summary>

<br>

Edit a dashboard, add the **Origami Notifications** card and pick the entities to watch. The card can also watch every entity that has a certain label.

Everything can be set up in the visual editor, except for extra buttons, which go in YAML.

</details>

## Using the card

<img alt="The open card in light and dark mode, with a water leak, a finished laundry notification, a pizza timer with Pause and Cancel, and rain from 15:00" src="https://raw.githubusercontent.com/hazymorning/origami_notifications/main/images/list.webp">

The card rotates through everything that needs attention, 8 seconds per entry. A swipe moves to the next or previous one. The ring around the icon fills up until the next entry, and the badge shows how many there are.

A tap opens the list. Each entry has its time, buttons where they make sense, like **Pause** for a timer, and usually a cross to dismiss it. If there's only one thing in the list, a tap opens it directly.

Smoke, a water leak or a triggered alarm turns the card [red](REFERENCE.md#colors), and it then shows only critical entries. Warnings, such as rain while a window is open, are orange. A [dismissed](REFERENCE.md#dismissing) entry stays hidden until it changes or happens again. A low battery stays hidden until it's been charged.

## Examples

Each example is a complete card. Paste it into the code editor and change the entity IDs. The [reference](REFERENCE.md) covers every option.

<details>
<summary><b>Everything with a label</b></summary>

<br>

The card watches every entity with the label Notify and works out what each one is. The weather adds warnings for rain, snow and frost, and low batteries from the whole house show up too.

```yaml
type: custom:origami-notifications
label: notify
weather: weather.home
batteries: true
```

</details>

<details>
<summary><b>Kitchen timers</b></summary>

<br>

Timers count down to the second, with Pause and Cancel in the list. The oven counts down to the end of its program, and the dishwasher only shows up for its last 10 minutes.

```yaml
type: custom:origami-notifications
entities:
  - timer.pizza
  - timer.pasta
  - entity: sensor.oven_program_finish_time
    name: Oven
  - entity: sensor.dishwasher_remaining_time
    name: Dishwasher
    type: countdown
    before: 10
```

</details>

<details>
<summary><b>Doors and windows</b></summary>

<br>

Two open windows share one row that names their rooms, and the rain warning turns orange while a window is open. The doorbell shows the camera's picture for 10 minutes, with a button to open the door. Anyone who comes or goes shows up for an hour.

```yaml
type: custom:origami-notifications
weather: weather.home
entities:
  - binary_sensor.front_door
  - binary_sensor.kitchen_window
  - binary_sensor.bedroom_window
  - lock.front_door
  - zone.home
  - entity: event.doorbell
    after: 10
    actions:
      - label: Open the door
        tap_action:
          action: perform-action
          perform_action: lock.open
          target:
            entity_id: lock.front_door
          confirmation: true
```

</details>

<details>
<summary><b>Calendar, chores and bins</b></summary>

<br>

The next family event shows up 2 hours ahead, chores on the day they're due and the bins from noon the day before collection. The phone's next alarm appears 12 hours before it goes off.

```yaml
type: custom:origami-notifications
entities:
  - entity: calendar.family
    before: 120
  - entity: todo.chores
    type: todo
  - sensor.waste_collection
  - sensor.pixel_next_alarm
```

</details>

<details>
<summary><b>Smoke and water alarms</b></summary>

<br>

Smoke, gas, a water leak, a triggered alarm and severe weather warnings turn the card red. Only Anna sees updates, and Ben and Mia don't see the weather warnings.

```yaml
type: custom:origami-notifications
entities:
  - binary_sensor.hallway_smoke
  - binary_sensor.boiler_gas
  - binary_sensor.bathroom_leak
  - alarm_control_panel.home
  - sensor.berlin_current_warning_level
audience:
  updates:
    only: [person.anna]
  sensor.berlin_current_warning_level:
    except: [person.ben, person.mia]
```

</details>

<details>
<summary><b>Always visible</b></summary>

<br>

This card stays visible even when there's nothing to report. Anna, the next sunrise, the weather and the next family event show after any entries. The attic temperature only appears above 28 °C.

```yaml
type: custom:origami-notifications
hide_when_empty: false
weather: weather.home
entities:
  - calendar.family
  - entity: sensor.attic_temperature
    name: Attic is hot
    visibility:
      - condition: numeric_state
        above: 28
infos:
  - entity: person.anna
    show_entity_picture: true
    show_battery: true
  - entity: sun.sun
    name: Sunrise
    state_content: next_rising
```

</details>

[Troubleshooting](REFERENCE.md#troubleshooting) lists the usual reasons something doesn't show up.
