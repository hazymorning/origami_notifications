# Origami Notifications reference

Everything the card shows, when it shows it, and every option. The visual editor covers all options except `actions`. It shows each field only where it applies.

[What shows up](#what-shows-up) · [The card](#the-card) · [The list](#the-list) · [Weather](#weather) · [Infos](#infos) · [Who sees what](#who-sees-what) · [Options](#options) · [Styling](#styling) · [Good to know](#good-to-know)

## What shows up

| Source | What it adds |
| --- | --- |
| Home Assistant | Notifications and updates for everyone, and repairs for admins, see [below](#notifications-updates-and-repairs). With `batteries: true`, every low battery too. |
| `entities` and `label` | Each entity while it matters, see [Entities](#entities). The label must sit on the entity itself, not on its device or area. |
| `weather` | Rain, snow, hail, thunderstorms and frost before they start, see [Weather](#weather). |
| `infos` | Entities shown like tile cards, always after the entries, see [Infos](#infos). |

### Notifications, updates and repairs

| Entry | What the card shows |
| --- | --- |
| Notification | Title and message as plain text, with the message's first picture as the icon. A tap follows its first Markdown link to a web page or a Home Assistant path. |
| Update | The new version, and the progress while it installs. Admins get an **Install** button where the update supports it. |
| Repair | Home Assistant's own title. Below it, the version where something stops working, or else the integration's name. A tap opens the repairs page. |

### Entities

The card takes the first row of this table that fits an entity. `type` sets the row instead. `attribute` without a `type` picks the attribute row.

| Entity and its `type` | When it shows |
| --- | --- |
| Weather warnings from DWD, NINA, Meteoalarm and the like, `warning` | Each warning as its own row until it ends. A warning for later shows right away and says when it starts. |
| Bins from Waste Collection Schedule, as a sensor or a calendar, `waste` | From noon the day before until the end of the pickup day, named after the bins. |
| Calendar, `calendar` | While an event runs. With `before`, also that long before the next one. |
| Update, `update` | While an update is available. |
| Alarm panel, `alarm` | While it's triggered, pending or arming. |
| Alert, `alert` | While it's on. |
| Timer, `timer` | While it runs, counting down by the second, or while it's paused. Buttons pause, resume and cancel it. |
| Entity with an attribute holding a `name` or `title` plus a `description`, `summary` or picture, `attribute` | In any state, like the recipe in the pictures. A dismissed one returns with new text. |
| Event, `event` | For a day after it fires. Its picture, or that of a camera or image on its device, becomes the icon. |
| Person or device tracker, `presence` | For an hour after it arrives in a zone or leaves one, with its picture and the zone on a badge. The moves come from Home Assistant's history, so a restart doesn't count. |
| Zone, `presence` | For an hour after a person arrives in it or leaves it. Device trackers don't count here. |
| Lock, cover, valve, vacuum, lawn mower or siren, `device` | While Home Assistant counts it as active, like an unlocked lock. A button locks, closes, docks or turns it off where the device supports it. It asks before closing. |
| The Android app's next alarm, `next_alarm` | In the 12 hours before it rings. The app's Next alarm sensor is off until it's turned on there. |
| Sensor with a time, `countdown` | Until the time comes, rounded to the minute. A sensor with a duration needs `type: countdown`. |
| To-do list, only with `type: todo` | Each item on its due day or once it's overdue, with a **Done** button where the list allows it. Items without a due date never show. |
| Any entity, only with `type: picture` | The state as the title and the entity's picture as the icon. |
| Battery, as a sensor or a binary sensor, `battery` | At 20 % or less, as in Home Assistant's maintenance view, unless the device's charging sensor is on. A binary sensor shows while it says low. |
| Anything else, `generic` | While it's on or active, or above 0. With `type: generic` or `type: picture`, in any state except off, idle, none, 0, unknown and unavailable. |

A to-do list without `type: todo` shows as one entry with the number of open items. A lock that asks for a code gets no button, since the card can't ask for one. With the sensor of Waste Collection Schedule, a pickup leaves the card at 10:00 on the day by default. With its calendar, the pickup stays all day.

### How urgent

Critical entries pulse red and come first. Warnings show in orange. Everything else takes its entity's color as on a tile, or the one `color` sets.

| Level | Entries |
| --- | --- |
| Critical | A binary sensor for smoke, gas, carbon monoxide, moisture, heat or safety while it's on. A triggered alarm panel, a siren that's on, and critical or error repairs. A DWD warning from level 3, and a severe or extreme one from NINA, Meteoalarm and the like. |
| Warning | A binary sensor for a problem, tamper, battery or sound. A pending or arming alarm panel, an alert, a jammed lock, and a vacuum or mower with an error. A low battery and the other repairs. DWD warnings below level 3, and moderate ones from NINA, Meteoalarm and the like. Rain while a window is open. |

### Before and after

`before` sets how long ahead an entry shows, for calendars, bins, the next alarm, countdowns and to-do lists. `after` sets how long it stays, for events, people, device trackers and zones. Both take minutes, or a duration in quotes like `"1:30"` or `"1:30:00"` for an hour and a half. They also take `days`, `hours`, `minutes` and `seconds`.

```yaml
entities:
  - entity: calendar.family
    before: 120
  - entity: event.doorbell
    after:
      minutes: 10
```

### Conditions

With `visibility`, an entity shows only while all its conditions hold. These are the conditions of the dashboard's visibility tab, like `state`, `numeric_state`, `screen`, `user` or `time`. A condition without an entity checks the listed entity. Automation conditions like `sun` or `template` work too. Home Assistant checks those. A `time` condition takes `weekdays`, as in dashboard conditions.

A `generic` entity or a battery with conditions shows whenever they hold, unless it's unknown or unavailable.

```yaml
entities:
  - entity: sensor.attic_temperature
    name: Attic is hot
    visibility:
      - condition: numeric_state
        above: 28
```

### Shared rows

Two or more binary sensors of one device class that are on share one row, like "3 windows open". It names up to four areas, or else sensors, then a count like "+2". Low batteries share a row the same way. A sensor or battery with its own picture, `tap_action` or `actions` keeps its own row. People arriving at the same place, or going away, always share one. Its title is the place, or Away. It names the people. The badge counts a shared row once.

## The card

The closed card shows one entry or info at a time. A ring around the icon fills until the next turn. The badge counts the entries from 2 to 9+, but not the infos.

| Detail | What happens |
| --- | --- |
| Turning | Every 8 seconds, the text slides up and blurs as the next one springs in. `rotate` sets the seconds. `slide: side` slides the text sideways. With `rotate: 0`, there's no ring and the card turns only by hand. A new first entry still shows. |
| Order | Critical entries come first. The rest follow by time, closest to now first. Infos come last, as listed. |
| Something new | A new entry timed within 2 minutes of now, like a door that just opened, takes over right away. Screen readers read it out. Entities that are already on when the page loads don't count, but a notification from the last 2 minutes does. |
| Critical entries | The card pulses red and turns only between critical entries. The infos wait. The list and the badge still count every entry. |
| Many changes at once | The card shows the latest change once the current entry has shown for 2 seconds. A burst of changes shows as one. |
| Long text | A line that doesn't fit scrolls sideways after a short pause. The card waits for it, up to 10 seconds. |
| Pauses | The card pauses while it's pressed, while its list is open, or while the card or its browser tab is out of sight. Hovering doesn't pause it. |
| Reduced motion in the system | The card changes without sliding, long lines don't scroll, and a critical card stays red without pulsing. |
| Nothing to show | The card folds away until the next entry. Any info or `hide_when_empty: false` keeps it showing. In edit mode, it always shows, changes without sliding, and ignores `audience`. |

| Gesture | What happens |
| --- | --- |
| Tap | The list opens. If the list would hold just one entry or info that opens something, the tap goes straight to it. |
| Swipe sideways | The text follows the finger, and the card turns to the next or the previous entry. A short flick is enough. The card keeps turning from that entry. |
| Arrow keys | They turn the focused card. Enter or Space taps it, and Escape closes the list. |
| Hold or double tap | On an info, these run its `hold_action` and `double_tap_action`. With a double tap action, every tap waits a moment. |

## The list

A tap shows every entry with its time, message and buttons, then the infos. A card narrower than 300 pixels opens the list in a dialog instead. On a small screen, the dialog slides up from the bottom. In the footer, with a fixed height or with `--origami-max-height`, a long list scrolls inside the card.

| Tap on | What happens |
| --- | --- |
| An entry | Its entity opens. A notification follows its link, a repair opens the repairs page, and a to-do item opens its list. `tap_action` replaces all this, and `action: none` turns the tap off. |
| An entry whose message is cut off | All of the text shows, and the next tap folds it again. A tap on the icon opens the entry. On an entry that opens nothing, a long title unfolds too. |
| A shared row, or a notification without a link | Nothing opens. |
| A button | It does what it says. Buttons from `actions` run their own `tap_action`. |
| The cross | The entry is dismissed. |
| **Dismiss all** | It dismisses every entry it can. For an admin, that skips every update and ignores every repair. It shows with two or more entries, at the foot of the list or as an icon at the top of the dialog. |

### Dismissing

| Entry | What dismissing does |
| --- | --- |
| A notification | It's removed for everyone. |
| A repair | It's ignored in Home Assistant. |
| An update | An admin skips the version in Home Assistant. Otherwise, and for updates that install themselves, it's hidden in this browser. |
| A battery | It's hidden in this browser until the card sees it charge or rise above 20 %, and then run low again. |
| A shared row | Every entry in it is dismissed. |
| Anything else | It's hidden in this browser until it changes or happens again. A bin comes back for the next pickup, and a sensor with its next value. |
| An alarm panel or an info | It can't be dismissed. |

Every card and tab in one browser shares these dismissals. Another browser or the app keeps its own.

## Weather

With a weather entity under `weather`, the card warns before the weather changes. It needs an hourly or twice daily forecast to warn ahead. With a daily one, it warns only while it's raining and a window is open.

| Entry | When it shows |
| --- | --- |
| Rain, snow, hail or thunderstorms | While it's dry, up to 6 hours ahead, with the chance of rain. An hour counts as wet with a wet condition, a chance of 60 % or more, or at least 0.2 mm or 0.01 in. Snow is a snowy hour, or a wet one at 1 °C or 34 °F and below. |
| Frost | While it's above freezing, up to 18 hours before the first hour below 0 °C or 32 °F. It names the lowest temperature of those 18 hours. |
| Open windows | Rain ahead shows in orange and counts the open windows. While it's raining or snowing, the card says so as long as a window is open. |

The card watches every binary sensor and cover with the window device class, listed or not.

## Infos

Entities under `infos` take turns after the entries. Each shows while its entity is available and its conditions hold. It keeps the card from folding away.

```yaml
infos:
  - entity: weather.home
    forecast_type: hourly
    forecast_slots: 3
  - entity: person.anna
    show_entity_picture: true
    show_battery: true
  - entity: sun.sun
    name: Sunrise
    state_content: next_rising
```

| Entity | What the info shows |
| --- | --- |
| Weather | The current weather, titled Now. With `forecast_type`, it then shows as many hours or days as `forecast_slots` says, each titled with its time. |
| Calendar | The next event, and when it starts. |
| Person or device tracker | The zone on a badge. With `show_battery`, the battery of the phone that tracks them. |
| Zone | The people in it, or that no one is there. |
| Thermostat or humidifier | What it's doing, on a badge as on a tile. |
| Anything else | Its state, or what `state_content` asks for. |

With a `name`, the name leads and the rest moves to the second line.

With `hide_when_empty: false`, the `weather` entity follows the entries as an info. It adds what comes next, like this evening or tomorrow. The next event of each calendar under `entities` or with the `label` follows too, unless it shows as an entry.

## Who sees what

With `only`, just the people listed see a source. With `except`, everyone else does.

```yaml
audience:
  system:
    only: [person.anna]
  sensor.berlin_current_warning_level:
    except: [person.ben]
```

| Key | Covers |
| --- | --- |
| `system` | Home Assistant's notifications |
| `updates` | All updates |
| `repairs` | Repairs, which only admins see anyway |
| `batteries` | All batteries |
| An entity ID | That entity. The ID of the `weather` entity covers its rain and frost. |

The card knows people by the user linked to them under [People](https://my.home-assistant.io/redirect/people/). A user with no linked person sees no source that has `only`. The rules change this card, not what people see elsewhere in Home Assistant.

The rules leave the entities under `infos` alone. A `user` condition under `visibility` hides those. The infos that `hide_when_empty: false` adds follow the rules.

## Options

### Card

| Option | Default | Description |
| --- | --- | --- |
| `entities` | | The entities to watch, see [Entities](#entities) |
| `label` | | Also watches every entity with this label. In YAML, it takes the label's ID, like `notify`. These entities take options only when they're listed under `entities` too. |
| `weather` | | A weather entity that warns ahead, see [Weather](#weather) |
| `infos` | | Entities that show after the entries, see [Infos](#infos) |
| `updates` | `true` | Shows every available update. `false` shows only the updates under `entities` or with the `label`. |
| `repairs` | `true` | Shows repairs to admins. `false` hides them. |
| `batteries` | `false` | `true` shows every low battery in the house. Otherwise only the batteries under `entities` or with the `label` show. |
| `hide_when_empty` | `true` | Folds the card away when there is nothing to show. `false` keeps it, with the weather and the next events. |
| `vertical` | `false` | `true` puts the icon above the text, as on a tile card. In a sections view, the card can then shrink to 3 columns instead of 6. |
| `rotate` | `8` | The seconds the card shows each entry. At `0`, it turns only by hand. |
| `slide` | `up` | Whether the text slides `up` or to the `side` when the card turns. A swipe always slides it sideways. |
| `audience` | | Who sees which entries, see [Who sees what](#who-sees-what) |
| `css` | | Custom styles, see [Styling](#styling) |

### Entity

An entry under `entities` is an entity ID, or a map with `entity` and these options. An entity listed twice counts once.

| Option | Description |
| --- | --- |
| `type` | The kind, see [Entities](#entities). Without it, the card works it out. |
| `attribute` | The attribute to show, like `next_due` or `book.title`. A plain value becomes the title. |
| `name` | A name in place of the entity's name. A calendar still leads with its event, and a warning with its headline. |
| `icon` | An icon in place of the entity's icon |
| `color` | A theme color like `green`, as on a tile, or any CSS color |
| `image` | A picture from an attribute, or a URL, in place of the entity's own |
| `background` | `true` shows the picture blurred behind the card while this entry shows. |
| `before`, `after` | How long ahead the entry shows, and how long it stays, see [Before and after](#before-and-after) |
| `tap_action` | What a tap on the entry does. By default, it opens the entity, and `action: none` turns it off. |
| `visibility` | Conditions that must all hold, see [Conditions](#conditions) |
| `actions` | Extra buttons, each with a `label` and a `tap_action`. Only in YAML. |

```yaml
entities:
  - entity: sensor.dinner
    background: true
    actions:
      - label: Open recipe
        tap_action:
          action: url
          url_path: https://example.com/margherita
```

### Info

An entry under `infos` is an entity ID, or a map with `entity` and these options.

| Option | Description |
| --- | --- |
| `name`, `icon`, `color`, `show_entity_picture` | As on a tile card |
| `show_battery` | `true` adds the battery of the entity's device to the second line, in the color of its level. |
| `state_content`, `time_format` | What the second line shows, like `[temperature, state]` or `next_rising`. `time_format` affects only the closed card. |
| `forecast_type` | `daily`, `hourly` or `twice_daily` adds a weather entity's forecast. |
| `forecast_slots` | How many hours, days or half days of the forecast show. The default is 1. |
| `show_current`, `show_forecast` | As on Home Assistant's weather forecast card. Both are on unless set to `false`. |
| `tap_action`, `hold_action`, `double_tap_action` | A tap opens the entity by default, from the list, or from the card while the info is alone. A hold and a double tap work on the closed card. |
| `visibility` | Conditions that must all hold for the info to show |

## Styling

Styles in `css` come after the card's own. They reach the dialog too. A rule as specific as the card's own wins, like `.row .title`.

```yaml
css: |
  :host {
    --origami-pad: 16px;
    --origami-max-height: 60vh;
  }
  .row[data-kind="update"] { opacity: 0.6; }
```

| Variable | Default | Description |
| --- | --- | --- |
| `--origami-pad`, `--origami-gap` | `10px`, `10px` | The side padding of the card and its list, and the space between icon and text |
| `--origami-tile`, `--origami-icon` | `36px`, `24px` | The size of the icon area on the card, and of every icon |
| `--origami-row-tile` | `40px` | The size of the icon area in the list |
| `--origami-radius` | theme, `8px` | The corner radius of the rows |
| `--origami-card-bg`, `--origami-row-bg` | theme, none | The card's and the rows' background |
| `--origami-hover`, `--origami-focus` | light tint, theme | The hover tint and the keyboard focus ring in the list. The closed card takes both from the entry's color. |
| `--origami-pulse-opacity` | `0.3` | How strongly the card pulses while an entry is critical |
| `--origami-max-height` | none, `25dvh` in the footer, `70vh` in the dialog | The tallest the card and its dialog get, set on `:host`. A longer list scrolls inside. |
| `--origami-bg-opacity`, `--origami-bg-blur` | `0.22` (`0.32` dark), `24px` | The opacity and blur of the background picture. Reduced transparency or more contrast in the system hides the picture. |
| `--state-person-*-color` | theme | The color of a zone on a person's badge, with the zone's name in lower case and underscores, like `--state-person-gym-color`. Without it, home is green, another zone blue and away grey, as on a tile. A device tracker reads `--state-device_tracker-*-color`. |
| `--ha-tile-*` | theme | The closed card's text follows the theme's tile variables. Every icon and its ring take their shape from `--ha-tile-icon-border-radius`. |
| `--ha-button-height`, `--ha-button-border-radius`, `--ha-button-box-shadow` | theme | The buttons on the rows follow these, as Home Assistant's buttons do. |
| `--ha-dialog-surface-background` | theme | Home Assistant's own variable for the background of its dialogs. In a theme, it colors all of them. |

A theme can set `--origami-pulse-opacity`, `--origami-max-height`, `--origami-bg-opacity` and `--origami-bg-blur`. The other `--origami-*` variables only work in `css`.

| Part | Classes |
| --- | --- |
| Card | `.head` with `.icon`, `.cycle` for the ring, `.badge` for the count, `.tile-badge`, `.title`, `.secondary` and `.chevron` |
| List | `.bar` with `.count`, the `.list` of `.row` elements, and the `.foot-wrap`, whose `.foot` holds a divider line and **Dismiss all** in `.clear` |
| Row | `.icon` with its `.tile-badge`, `.title`, `.time`, `.dismiss`, `.message` with the `.battery`, and the `.actions` with `.action` buttons. The dialog uses the same classes. |
| Dialog | `.heading` for the title at the top |
| Row state | `.warn` or `.crit`, `.link` on a row that opens something, `.open` on an unfolded one, and the kind in `data-kind`, like `update`, `weather`, `group` or `info` |
| Background picture | `.backdrop` |

## Good to know

**The card doesn't appear.** It folds away while there is nothing to show, but never in edit mode. `hide_when_empty: false` keeps it, see [The card](#the-card).

**Rain and frost never appear.** The weather entity goes under `weather`, not `entities`. It needs an hourly or twice daily forecast. Frost shows only while it's still above freezing. See [Weather](#weather).

**An entity with the label doesn't show.** The label must sit on the entity itself, not on its device or area.

**An entity from the label ignores its options.** Options need the entity under `entities` too, see [Card](#card).

**A to-do list shows only a number.** It needs `type: todo` to show its items, see [Entities](#entities).

**A rule under `audience` does nothing.** Rules don't apply in edit mode. They also leave the entities under `infos` alone. See [Who sees what](#who-sees-what).

**A dismissed entry still shows on another device.** Only notifications, repairs and an admin's updates are dismissed everywhere. Everything else stays dismissed in one browser, see [Dismissing](#dismissing).

**A style in `css` changes nothing.** The card's own rule is more specific. Write `.row .title` rather than `.title`, or set a variable from [Styling](#styling).

**The card is in English.** It speaks English and German. Other languages get Home Assistant's own words where it has them, and English for the rest.
