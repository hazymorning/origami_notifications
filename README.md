# ◪ Origami Notifications

<div>
<a href="https://github.com/hazymorning/origami_notifications/releases/latest"><img alt="Latest release" src="https://img.shields.io/badge/Release-V1.7.0-F6F4F1?labelColor=181715"></a>
<a href="https://github.com/hazymorning?tab=repositories&q=origami"><img alt="Origami suite" src="https://img.shields.io/badge/Origami-Suite-F6F4F1?labelColor=181715&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHJlY3QgeD0iMyIgeT0iMyIgd2lkdGg9IjE4IiBoZWlnaHQ9IjE4IiBmaWxsPSJub25lIiBzdHJva2U9IiNGNkY0RjEiIHN0cm9rZS13aWR0aD0iMiIvPjxwb2x5Z29uIHBvaW50cz0iMjEsMyAyMSwyMSAzLDIxIiBmaWxsPSIjRjZGNEYxIi8%2BPC9zdmc%2B"></a>
</div>

<br>

<img alt="Origami Notifications in every size, with a recipe, a pizza timer, an oven, a door, smoke and a robot vacuum in light mode, and rain, a bath, the weather, a window, a garage and a leak in dark mode" src="https://raw.githubusercontent.com/hazymorning/origami_notifications/main/images/hero.webp">

Origami Notifications is a Home Assistant card for whatever needs attention right now. An open door, a running timer or rain on its way shows while it matters. When all is quiet, the card folds away.

[![Open Origami Notifications in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=hazymorning&repository=origami_notifications&category=plugin)

[Get started](#get-started) · [How it works](#how-it-works) · [Recipes](#recipes) · [Reference](REFERENCE.md) · [More](#more)

## Get started

<details>
<summary><b>Install the card</b></summary>

<br>

Origami Notifications needs Home Assistant 2026.4 or newer. Download it in HACS with the button above and reload the page. If HACS asks to add the repository first, select **Add**.

Without HACS, copy [`dist/origami-notifications.js`](https://github.com/hazymorning/origami_notifications/blob/main/dist/origami-notifications.js) to `/config/www`. Add `/local/origami-notifications.js` as a **JavaScript module** under [Resources](https://my.home-assistant.io/redirect/lovelace_resources/) and reload the page.

</details>

<details>
<summary><b>Add the card</b></summary>

<br>

1. Edit a dashboard and add the **Origami Notifications** card.
2. Pick the entities to watch, or a label that marks them.

Home Assistant's notifications and updates need no setup. Admins also see repairs. The visual editor covers every option except `actions`, which go in YAML.

</details>

## How it works

<img width="800" alt="The card in light and dark mode with a pizza timer, rain while a window is open, a water leak and the current weather" src="https://raw.githubusercontent.com/hazymorning/origami_notifications/main/images/states.webp">

The card shows one entry at a time and turns to the next every 8 seconds, or with a swipe. The ring around the icon fills until then. The badge counts the entries.

Each entity shows when it [matters](REFERENCE.md#entities). A door shows while it's open, a timer while it runs and the bins from noon the day before. Whatever just happened takes over right away.

Smoke, a leak or a triggered alarm [pulses red](REFERENCE.md#how-urgent). The card then stays on it. Warnings, like rain with a window open, show in orange.

<img width="800" alt="The open card in light and dark mode with a water leak, a notification, a pizza timer, a recipe and rain" src="https://raw.githubusercontent.com/hazymorning/origami_notifications/main/images/list.webp">

A tap opens the list with every entry and its buttons, like **Pause** on a timer. With a single entry and no infos, the tap opens that entry instead. The cross [dismisses](REFERENCE.md#dismissing) an entry until it changes or happens again. A low battery stays dismissed until it's charged.

## Recipes

Each recipe is a complete [card](REFERENCE.md#options) for the code editor.

<details>
<summary><b>The whole house at a glance</b></summary>

<br>

The card watches every entity labelled Notify and works out what each one is. The weather warns of rain, snow and frost. Every low battery shows too.

```yaml
type: custom:origami-notifications
label: notify
weather: weather.home
batteries: true
```

</details>

<details>
<summary><b>The kitchen</b></summary>

<br>

Timers count down by the second, with buttons to pause or cancel in the list. The oven counts down to its finish time. The dishwasher shows for its last 10 minutes.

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
<summary><b>Coming and going</b></summary>

<br>

Two open windows share a row named after their rooms. Rain ahead turns orange while a window is open. The doorbell shows the camera's picture for 10 minutes, with a button that asks before it opens the door. Whoever comes or goes shows for an hour.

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
<summary><b>Family life</b></summary>

<br>

The next event shows 2 hours ahead, chores from their due day and the bins from noon the day before. The phone's alarm shows in the 12 hours before it rings.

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
<summary><b>Safety first</b></summary>

<br>

Smoke, gas, a leak, a triggered alarm and severe weather warnings make the card pulse red. Only Anna sees updates. Ben and Mia don't see the weather warnings.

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
<summary><b>Always on the dashboard</b></summary>

<br>

The card stays when all is quiet. After the entries, its [infos](REFERENCE.md#infos) show Anna, the sunrise, the weather now and ahead, and the next family event. The attic shows only above 28 °C.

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

## More

<details>
<summary><b>Sizes and places</b></summary>

<br>

<img width="800" alt="The card in different sizes in light and dark mode, with a recipe picture, a pizza timer, an oven, an open door, smoke and a robot vacuum" src="https://raw.githubusercontent.com/hazymorning/origami_notifications/main/images/sizes.webp">

The card can shrink to half a section's width, or a quarter with `vertical: true`. In a sections view's footer, it stays at the bottom, at most a quarter of the screen high. It follows the theme, here [Origami](https://github.com/hazymorning/origami). With the default theme, it looks like a tile card.

</details>

When something doesn't show as expected, [Good to know](REFERENCE.md#good-to-know) has the answer.

## License

Origami Notifications is licensed under [MIT](LICENSE).
