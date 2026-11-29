# Origami Notifications reference

This page explains what the card shows and when, and lists every option. Everything except `actions` can also be set in the visual editor, which only shows the fields that apply.

[What it shows](#what-it-shows) · [The closed card](#the-closed-card) · [The list](#the-list) · [Weather](#weather) · [Infos](#infos) · [Who sees what](#who-sees-what) · [Options](#options) · [Styling](#styling) · [Troubleshooting](#troubleshooting)

## What it shows

| Source | What it adds |
| --- | --- |
| Home Assistant | Notifications and updates for everyone, and repairs for admins. With `batteries: true`, also every low battery. See [below](#notifications-updates-and-repairs). |
| `entities` and `label` | Each entity, but only while it matters. See [Entities](#entities). A label only counts when it's set on the entity itself, not on its device or area. |
| `weather` | Rain, snow, hail, thunderstorms and frost before they start. See [Weather](#weather). |
| `infos` | Entities shown after the entries, a bit like tile cards. See [Infos](#infos). |

### Notifications, updates and repairs

| Entry | What the card shows |
| --- | --- |
| Notification | The title and message as plain text, with the message's first picture as the icon. A tap opens its first Markdown link, either a web page or a page in Home Assistant. |
| Update | The new version, and the progress while it installs. Admins also get an **Install** button if the update supports it. |
| Repair | The title Home Assistant gives it. Below that is the version where it will break, or else the integration's name. A tap opens the repairs page. |

### Entities

The card goes through this table from the top and uses the first row that fits an entity. `type` picks a row directly, and `attribute` without a `type` always uses the attribute row.

| Entity and its `type` | When it shows |
| --- | --- |
| Weather warnings from DWD, NINA, Meteoalarm and similar, `warning` | Each warning gets its own row until it ends. A warning for later shows up right away, with the time it starts. |
| Waste Collection Schedule, as a sensor or a calendar, `waste` | From noon the day before until the end of collection day, named after the bins. |
| Calendar, `calendar` | While an event is on. With `before`, also that long before the next event. |
| Update, `update` | While an update is available. |
| Alarm panel, `alarm` | While it's triggered, pending or arming. |
| Alert, `alert` | While it's on. |
| Timer, `timer` | While it's running, counting down to the second, and while it's paused. Buttons pause, resume and cancel it. |
| Entity with an attribute that has a `name` or `title` plus a `description`, `summary` or picture, `attribute` | In any state, for things like a recipe of the day. Once dismissed, it comes back when its text changes. |
| Event, `event` | For a day after it fires. The event's picture, or one from a camera or image entity on the same device, becomes the icon. |
| Person or device tracker, `presence` | For an hour after they arrive somewhere or leave, with their picture and the zone on a badge. The card checks Home Assistant's history, so a restart doesn't count as a move. |
| Zone, `presence` | For an hour after someone arrives or leaves. Only people count, not device trackers. |
| Lock, cover, valve, vacuum, lawn mower or siren, `device` | While Home Assistant considers it active, like an unlocked lock. If the device supports it, a button locks, closes, docks or switches it off. Home Assistant asks for confirmation before closing a cover or valve. |
| Next alarm from the Android app, `next_alarm` | In the 12 hours before the alarm goes off. The app's Next alarm sensor has to be turned on in the app first. |
| Sensor with a date and time, `countdown` | Until that time comes, rounded to the minute. A sensor with a duration needs `type: countdown`. |
| To-do list, only with `type: todo` | Each item on its due date or once it's overdue, with a **Done** button if the list allows it. Items without a due date never show. |
| Any entity, only with `type: picture` | The state as the title and the entity picture as the icon. |
| Battery, as a sensor or a binary sensor, `battery` | At 20 % or less, as in Home Assistant's maintenance view, unless the device's charging sensor is on. A binary sensor shows while it reports low. |
| Anything else, `generic` | While it's on or active, or above 0. With `type: generic` or `type: picture`, in any state except off, idle, none, 0, unknown and unavailable. |

A to-do list without `type: todo` only shows the number of open items. A lock that needs a code gets no button, because the card can't ask for one. By default, the Waste Collection Schedule sensor switches to the next collection at 10:00 on the day, but its calendar keeps it all day.

### Colors

Critical entries pulse red and always come first. Warnings are orange. Everything else uses the entity's own color, as on a tile card, or the one set with `color`.

| Level | Entries |
| --- | --- |
| Critical | A binary sensor for smoke, gas, carbon monoxide, moisture, heat or safety while it's on. A triggered alarm panel, a siren that's on, and repairs marked critical or error. A DWD warning from level 3, and a severe or extreme warning from NINA, Meteoalarm and similar. |
| Warning | A binary sensor for a problem, tamper, battery or sound. A pending or arming alarm panel, an alert, a jammed lock, and a vacuum or mower with an error. A low battery and other repairs. DWD warnings below level 3, and moderate warnings from NINA, Meteoalarm and similar. Rain while a window is open. |

### Before and after

`before` sets how long ahead an entry shows, for calendars, bins, the next alarm, countdowns and to-do lists. `after` sets how long it stays, for events, people, device trackers and zones. Both take minutes, or a duration in quotes like `"1:30"` or `"1:30:00"` for an hour and a half. They also take a map with `days`, `hours`, `minutes` and `seconds`.

```yaml
entities:
  - entity: calendar.family
    before: 120
  - entity: event.doorbell
    after:
      minutes: 10
```

### Conditions

With `visibility`, an entity only shows while all of its conditions are met. These are the same conditions as in the dashboard's visibility tab, like `state`, `numeric_state`, `screen`, `user` or `time`. A condition without its own entity checks the entity it's listed under. Automation conditions like `sun` or `template` work too, and Home Assistant checks them. A `time` condition takes `weekdays`, as dashboard conditions do.

A `generic` entity or a battery with conditions shows whenever they're met, as long as it isn't unknown or unavailable.

```yaml
entities:
  - entity: sensor.attic_temperature
    name: Attic is hot
    visibility:
      - condition: numeric_state
        above: 28
```

### Grouped rows

When two or more binary sensors of the same device class are on, they share one row, like "3 windows open". The row names up to four areas, or the sensors themselves if they have no area, followed by a count like "+2". Low batteries are grouped the same way. A sensor or battery with its own picture, `tap_action` or `actions` keeps a row of its own.

People who arrive at the same place are always grouped, and so are people who leave. The row is titled with the place, or Away, and names them. The badge counts a group as one entry.

## The closed card

The closed card shows one entry or info at a time. The ring around the icon fills up until it moves on, and the badge counts the entries, from 2 up to 9+. Infos aren't counted.

| Detail | What happens |
| --- | --- |
| Rotation | Every 8 seconds, the text slides up and fades as the next entry comes in. `rotate` sets the seconds, and `slide: side` makes the text slide sideways. With `rotate: 0` there's no ring and the card only moves by swipe or arrow keys, but it still jumps to a new entry at the top. |
| Order | Critical entries come first, then the rest by time, closest to now first. Infos come last, in the order they're listed. |
| New entries | A new entry within 2 minutes of now, like a door that just opened, shows right away and is read out by screen readers. Entities that are already on when the page loads don't count as new, but a notification from the last 2 minutes does. |
| Critical entries | The card pulses red and only rotates between critical entries. Infos are left out of the rotation, but the list still shows every entry and the badge still counts them. |
| Many changes at once | Each entry stays for at least 2 seconds before the card moves to the latest change, so a burst of updates shows as one. |
| Long text | Text that doesn't fit scrolls sideways after a short pause. The card waits until it has scrolled, for up to 10 seconds. |
| Pauses | Rotation pauses while the card is pressed, while the list is open, and while the card or its browser tab is out of view. Hovering doesn't pause it. |
| Reduced motion | With reduced motion turned on in the system, the text changes without sliding, long lines don't scroll and a critical card stays red without pulsing. |
| Nothing to show | The card hides until there's something new. Infos or `hide_when_empty: false` keep it visible. In edit mode it's always visible, changes without sliding and ignores `audience`. |

| Gesture | What happens |
| --- | --- |
| Tap | Opens the list. If there's only one entry or info and it opens something, the tap opens that instead. |
| Swipe sideways | Moves to the next or previous entry, and the text follows the finger. A short flick is enough, and the rotation carries on from there. |
| Arrow keys | Move between entries while the card has focus. Enter or Space works like a tap, and Escape closes the list. |
| Hold or double tap | On an info, these run its `hold_action` and `double_tap_action`. With a double tap action set, a single tap takes a moment to respond. |

## The list

A tap opens the list with every entry, its time, message and buttons, followed by the infos. Cards narrower than 300 pixels open the list in a dialog instead, which slides up from the bottom on small screens. When the card is in the view's footer, has a fixed height or has `--origami-max-height` set, a long list scrolls inside it.

| Tap on | What happens |
| --- | --- |
| An entry | Opens the entity. A notification opens its link instead, a repair opens the repairs page and a to-do item opens its list. `tap_action` replaces all of this, and `action: none` turns taps off. |
| An entry with cut-off text | Shows the whole text, and the next tap collapses it again. Tapping the icon still opens the entry. On an entry that opens nothing, a long title expands too. |
| A grouped row, or a notification without a link | Nothing opens. |
| A button | Does what it says. Buttons from `actions` run their own `tap_action`. |
| The cross | Dismisses the entry. |
| **Dismiss all** | Dismisses every entry that can be dismissed. For an admin, this also skips updates that don't install automatically and ignores every repair. It appears with two or more entries, at the bottom of the list or as an icon at the top of the dialog. |

### Dismissing

| Entry | What dismissing does |
| --- | --- |
| A notification | It's removed for everyone. |
| A repair | It's ignored in Home Assistant. |
| An update | An admin skips that version in Home Assistant. For everyone else, and for updates that install automatically, it's hidden in this browser. |
| A battery | It's hidden in this browser until it runs low again after the card has seen it charging or above 20 %. |
| A grouped row | Every entry in it is dismissed. |
| Anything else | It's hidden in this browser until it changes or happens again. The bins come back for the next collection, and a sensor with its next value. |
| An alarm panel or an info | It can't be dismissed. |

Dismissals are shared by all cards and tabs in the same browser. Other browsers and the companion app keep their own.

## Weather

With a weather entity under `weather`, the card warns before the weather changes. This needs an hourly or twice daily forecast. With only a daily forecast, the card just warns while it's raining and a window is open.

| Entry | When it shows |
| --- | --- |
| Rain, snow, hail or thunderstorms | While it's dry, up to 6 hours ahead, with the chance of rain. An hour is wet if it's forecast as rain, snow, hail or thunder, has a 60 % chance or more, or brings at least 0.2 mm or 0.01 in. It's snow if the hour is snowy, or wet at 1 °C or 34 °F and below. |
| Frost | While it's above freezing, up to 18 hours before the first hour below 0 °C or 32 °F. It shows the lowest temperature of those 18 hours. |
| Open windows | Rain ahead turns orange and says how many windows are open. If it's already raining or snowing, the card says so as long as a window is open. |

Every binary sensor and cover with the window device class counts, whether it's listed or not.

## Infos

Entities under `infos` show after the entries. Each one shows while its entity is available and its conditions are met. As long as one shows, the card doesn't hide.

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
| Calendar | The next event and when it starts. |
| Person or device tracker | The zone on a badge. With `show_battery`, the battery of the phone that tracks them. |
| Zone | The people in it, or that nobody is there. |
| Thermostat or humidifier | What it's doing right now, on a badge like a tile card. |
| Anything else | Its state, or whatever `state_content` is set to. |

With a `name`, the name becomes the title and everything else moves to the second line.

With `hide_when_empty: false`, the `weather` entity also shows after the entries, with what's coming next, like this evening or tomorrow. So does the next event of each calendar under `entities` or with the label, unless that calendar already shows as an entry.

## Who sees what

`audience` decides who sees which entries. With `only`, just the listed people see those entries. With `except`, everyone else does.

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

The rules check the person linked to the logged-in user under [People](https://my.home-assistant.io/redirect/people/). A user without a linked person doesn't see anything that has an `only` rule. The rules only affect this card, not the rest of Home Assistant.

The rules don't cover entities under `infos`, which can be hidden per person with a `user` condition under `visibility`. The infos added by `hide_when_empty: false` do follow the rules.

## Options

### Card

| Option | Default | Description |
| --- | --- | --- |
| `entities` | | The entities to watch, see [Entities](#entities) |
| `label` | | Also watches every entity with this label. In YAML, this is the label's ID, like `notify`. These entities can only have options if they're also listed under `entities`. |
| `weather` | | A weather entity for rain, snow and frost warnings, see [Weather](#weather) |
| `infos` | | Entities that show after the entries, see [Infos](#infos) |
| `updates` | `true` | Shows every available update. With `false`, only the updates under `entities` or with the label show. |
| `repairs` | `true` | Shows repairs to admins. `false` hides them. |
| `batteries` | `false` | `true` shows every low battery in the house. Otherwise, only the batteries under `entities` or with the label show. |
| `hide_when_empty` | `true` | Hides the card when there's nothing to show. With `false` it stays, with the weather and upcoming events. |
| `vertical` | `false` | Puts the icon above the text, like a tile card. In a sections view, the card can then shrink to 3 columns instead of 6. |
| `rotate` | `8` | Seconds per entry. With `0`, the card only moves by swipe or arrow keys. |
| `slide` | `up` | Whether the text slides `up` or to the `side`. A swipe always slides it sideways. |
| `audience` | | Who sees which entries, see [Who sees what](#who-sees-what) |
| `css` | | Custom styles, see [Styling](#styling) |

### Entity

An entry under `entities` is an entity ID, or a map with `entity` and these options. If an entity is listed twice, only the first one counts.

| Option | Description |
| --- | --- |
| `type` | The kind of entity, see [Entities](#entities). Without it, the card works it out. |
| `attribute` | The attribute to show, like `next_due` or `book.title`. A plain value becomes the title. |
| `name` | A different name for the entity. A calendar still shows its event, and a warning its headline. |
| `icon` | A different icon |
| `color` | A theme color like `green`, as on a tile card, or any CSS color |
| `image` | A picture from an attribute, or a URL, instead of the entity's own |
| `background` | `true` shows the picture blurred behind the card while this entry is showing. |
| `before`, `after` | How early the entry shows, and how long it stays, see [Before and after](#before-and-after) |
| `tap_action` | What a tap on the entry does. By default it opens the entity, and `action: none` turns taps off. |
| `visibility` | Conditions that all have to be met, see [Conditions](#conditions) |
| `actions` | Extra buttons, each with a `label` and a `tap_action`. These can only be set in YAML. |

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
| `show_battery` | `true` adds the battery of the entity's device to the second line, colored by its level. |
| `state_content`, `time_format` | What the second line shows, like `[temperature, state]` or `next_rising`. `time_format` only applies to the closed card. |
| `forecast_type` | `daily`, `hourly` or `twice_daily` adds a weather entity's forecast. |
| `forecast_slots` | How many hours, days or half days of the forecast to show. The default is 1. |
| `show_current`, `show_forecast` | As on Home Assistant's weather forecast card. Both are on unless set to `false`. |
| `tap_action`, `hold_action`, `double_tap_action` | By default, a tap opens the entity. This works from the list, or from the closed card when the info is the only thing to show. A hold and a double tap work on the closed card. |
| `visibility` | Conditions that all have to be met for the info to show |

## Styling

Styles in `css` are added after the card's own and also apply to the dialog. A rule wins when it's at least as specific as the card's own, so `.row .title` works where `.title` doesn't.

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
| `--origami-pad`, `--origami-gap` | `10px`, `10px` | The padding at the sides of the card and its list, and the space between icon and text |
| `--origami-tile`, `--origami-icon` | `36px`, `24px` | The size of the icon area on the closed card, and of every icon |
| `--origami-row-tile` | `40px` | The size of the icon area in the list |
| `--origami-radius` | theme, `8px` | The corner radius of the rows |
| `--origami-card-bg`, `--origami-row-bg` | theme, none | The background of the card and of the rows |
| `--origami-hover`, `--origami-focus` | light tint, theme | The hover tint and the keyboard focus ring in the list. The closed card uses the entry's color for both. |
| `--origami-pulse-opacity` | `0.3` | How strongly the card pulses while an entry is critical |
| `--origami-max-height` | none, `25dvh` in the footer, `70vh` in the dialog | The maximum height of the card and its dialog, set on `:host`. A longer list scrolls inside. |
| `--origami-bg-opacity`, `--origami-bg-blur` | `0.22` (`0.32` dark), `24px` | The opacity and blur of the background picture. The picture is hidden when the system is set to reduce transparency or increase contrast. |
| `--state-person-*-color` | theme | The color of a zone on a person's badge, with the zone's name in lower case and with underscores, like `--state-person-gym-color`. Without it, home is green, other zones are blue and away is grey, as on a tile card. A device tracker uses `--state-device_tracker-*-color`. |
| `--ha-tile-*` | theme | The text on the closed card follows the theme's tile variables. Every icon and its ring take their shape from `--ha-tile-icon-border-radius`. |
| `--ha-button-height`, `--ha-button-border-radius`, `--ha-button-box-shadow` | theme | The buttons in the list follow these, like Home Assistant's own buttons. |
| `--ha-dialog-surface-background` | theme | Home Assistant's variable for the background of its dialogs. Set in a theme, it changes all of them. |

`--origami-pulse-opacity`, `--origami-max-height`, `--origami-bg-opacity` and `--origami-bg-blur` can also be set in a theme. The other `--origami-*` variables only work in `css`.

| Part | Classes |
| --- | --- |
| Card | `.head` with `.icon`, `.cycle` for the ring, `.badge` for the count, `.tile-badge`, `.title`, `.secondary` and `.chevron` |
| List | `.bar` with `.count`, the `.list` of `.row` elements, and `.foot-wrap`, whose `.foot` holds a divider line and **Dismiss all** in `.clear` |
| Row | `.icon` with its `.tile-badge`, `.title`, `.time`, `.dismiss`, `.message` with the `.battery`, and `.actions` with the `.action` buttons. The dialog uses the same classes. |
| Dialog | `.heading` for the title at the top |
| Row state | `.warn` or `.crit`, `.link` on a row that opens something, `.open` on an expanded one, and the kind in `data-kind`, like `update`, `weather`, `group` or `info` |
| Background picture | `.backdrop` |

## Troubleshooting

**The card doesn't show up.** It hides when there's nothing to show, but never in edit mode. `hide_when_empty: false` keeps it visible.

**There are no rain or frost warnings.** The weather entity belongs under `weather`, not `entities`, and it needs an hourly or twice daily forecast. Frost only shows while it's still above freezing.

**An entity with the label doesn't show.** The label has to be set on the entity itself, not on its device or area.

**A labelled entity ignores its options.** Add it under `entities` as well.

**A to-do list only shows a number.** It needs `type: todo`.

**An `audience` rule does nothing.** The rules don't apply in edit mode, and they don't cover entities under `infos`.

**A dismissed entry still shows on another device.** Only notifications, repairs and updates skipped by an admin are dismissed everywhere. Everything else is only dismissed in that browser.

**A style in `css` has no effect.** The card's own rule is probably more specific. Use `.row .title` instead of `.title`, or set a variable.

**The card is in English.** It comes with English and German. Other languages use Home Assistant's own translations where they exist, and English for the rest.
