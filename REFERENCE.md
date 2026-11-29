# Origami Notifications reference

Everything the card shows, when it shows it, and every option. The visual editor covers all options except `actions`, and its code editor shows the YAML of any card.

[What shows up](#what-shows-up) · [The card](#the-card) · [The list](#the-list) · [Weather](#weather) · [Infos](#infos) · [Who sees what](#who-sees-what) · [Options](#options) · [Styling](#styling)

## What shows up

The card gathers its entries from four places.

| Source | What it adds |
| --- | --- |
| Home Assistant | Notifications, updates, and repairs for admins, without any setup. Low batteries with `batteries: true`. |
| `entities` and `label` | Each entity, while it matters. |
| `weather` | Rain, snow, hail, thunderstorms and frost before they start. |
| `infos` | Entities that always show, after everything else. |

### Notifications, updates and repairs

| Entry | What the card shows |
| --- | --- |
| Notification | The title and the message as plain text, and the message's first picture as the icon. A tap follows the message's first link. |
| Update | The new version. Admins get an **Install** button where the update supports it, and the progress while it installs. With `updates: false`, only updates under `entities` or with the `label` show. |
| Repair | Only for admins, with Home Assistant's own title for it. A repair that breaks something in a coming version says when. Critical repairs pulse red, the rest turn orange. A tap opens the repairs page. |

### Entities

The card works out what each entity is, as the first fitting kind in this table. `type` picks the kind by hand.

| Kind | Fits | When it shows |
| --- | --- | --- |
| `warning` | Weather warnings from DWD, NINA, Meteoalarm and other integrations with numbered or alerting attributes | Each warning as its own row until it ends. A warning for later shows right away and says when it starts. Level 3 and above, or a severe or extreme one, pulses red. The rest turn orange. |
| `waste` | Bins from Waste Collection Schedule, as a sensor or a calendar | From noon the day before until the end of the pickup day, named after the bins. |
| `calendar` | Calendars | While an event runs. With `before`, also that long before the next one starts. |
| `update` | Updates | While an update is available, as above. |
| `alarm` | Alarm panels | While triggered, which pulses red, or while pending or arming, which turns orange. |
| `alert` | Alerts | While on, in orange. |
| `timer` | Timers | While it runs, counting down by the second with **Pause** and **Cancel**. While paused, with the time left, **Resume** and **Cancel**. |
| `attribute` | Entities with an attribute that holds a `name` or `title` with a `description`, `summary` or picture, like a recipe | Whatever the entity's state. The name leads, the description follows, and the picture becomes the icon. |
| `event` | Events | For a day after it fires, or as long as `after` says. A camera or image of the same device lends its picture. |
| `presence` | People, device trackers and zones | For an hour after an arrival or a departure, or as long as `after` says. A zone shows everyone who comes or goes. |
| `device` | Locks, covers, valves, vacuums, lawn mowers and sirens | While Home Assistant counts it as active, like an unlocked lock or an open cover. A button locks it, closes it after asking, docks it or turns it off. |
| `next_alarm` | The next alarm of the Android app | In the 12 hours before it rings. |
| `countdown` | Sensors with a time | Until the time comes, rounded to the minute. With `before`, only that long before. A sensor with a duration counts down with `type: countdown`. |
| `todo` | Only with `type: todo` | Each item on its due day or once it's overdue, with a **Done** button. With `before`, also that long before it's due. Items without a due date never show. |
| `picture` | Only with `type: picture` | Whatever the state. The state becomes the title and the entity's picture the icon. |
| `battery` | Battery sensors and binary sensors | At 20 % or less, or while the binary sensor says low, as in Home Assistant's maintenance view. Not while the device is charging. In orange. |
| `generic` | Everything else | While it's on or active, or while its value is above 0. With `type: generic`, in any state except off, idle, none, 0, unknown and unavailable. |

A binary sensor for smoke, gas, carbon monoxide, moisture, heat or safety pulses red while it's on. One for a problem, tamper, battery or sound turns orange. So does a jammed lock, and a vacuum or mower with an error. A siren that's on pulses red.

A lock that asks for a code gets no button, since the card can't ask for one.

### Before and after

`before` sets how long ahead an entry shows, for calendars, bins, the next alarm, countdowns and to-do lists. `after` sets how long it stays, for events, people, device trackers and zones. Both take minutes, a duration in quotes like `"1:30:00"`, or parts like `hours: 1`.

```yaml
entities:
  - entity: calendar.family
    before: 120
  - entity: event.doorbell
    after:
      minutes: 10
```

### Conditions

With `visibility`, an entity shows only while its conditions hold. These are the conditions of Home Assistant's visibility tab, and a condition without an entity checks the row's own entity. Other conditions from automations, like `sun` or `template`, are checked by Home Assistant.

A plain entity with conditions shows whenever they hold, whatever its state. So a temperature can show above a mark.

```yaml
entities:
  - entity: sensor.attic_temperature
    name: Attic is hot
    visibility:
      - condition: numeric_state
        above: 28
```

### Groups

When two or more binary sensors of one type are on, they share one row. "3 windows open" names the rooms they are in. Doors, motion sensors, leaks, low batteries and the rest work the same way. An entity with its own picture, `tap_action` or `actions` keeps its own row. People who arrive at the same place share a row that names them.

### Arrivals and departures

People and device trackers show where they arrived, or that they left, with their zone on a badge. The moves come from Home Assistant's history, so a restart is no move.

## The card

The closed card shows one entry at a time. The ring around the icon fills until the next turn, and the badge counts the entries, up to 9+.

| Detail | What happens |
| --- | --- |
| Turning | Every 8 seconds, the text slides up and blurs away as the next one springs in. `rotate` sets the seconds, and `rotate: 0` turns only by hand. With `slide: side`, the text slides sideways. |
| Order | Critical entries come first. The rest follow by time, closest to now first, and infos come last in their order. |
| Something new | A new entry from the last 2 minutes, like a door that just opened, takes over the card at once. Screen readers read it out. |
| Critical entries | They make the card pulse red. While one is on, the closed card only turns through critical entries, but the list and the badge still count everything. |
| Many changes at once | The card waits until the entry on show has had 2 seconds, then shows the latest change. So a burst, like when the dashboard opens, shows as one. |
| Long text | A line that doesn't fit scrolls sideways after a short pause, and the turn waits for it, up to 10 seconds. |
| Pauses | The card doesn't turn while a finger rests on it, while the list is open, or while the card or its browser tab is out of sight. |
| Reduced motion | With reduced motion turned on in the system, the card changes without sliding, long lines don't scroll, and a critical card stays red without pulsing. |
| Nothing to show | The card folds away, and comes back with the next entry. It always shows while the dashboard is edited. `hide_when_empty: false` keeps it, see [Infos](#infos). |

| Gesture | What happens |
| --- | --- |
| Tap | The list opens. With only one entry and nothing else, the tap opens that entry instead. |
| Swipe sideways | The card turns to the next or the previous entry. A short flick is enough. |
| Arrow keys | They turn the focused card. Enter or Space opens it, and Escape closes the list. |
| Hold or double tap | On an info, these run its `hold_action` and `double_tap_action`. |

## The list

A tap shows every entry with its time, its message and its buttons. A card narrower than 300 pixels opens the list in a dialog, which slides up from the bottom on a phone.

| Tap | What happens |
| --- | --- |
| An entry | Its entity opens. A notification follows its first link instead, a repair opens the repairs page, and a to-do item opens its list. The entity's `tap_action` takes the place of all this. |
| An entry whose text is cut off | All of the text shows. A tap on the icon still opens the entry. |
| A button | It does what it says. Buttons from `actions` run their own `tap_action`. |
| The cross | The entry is dismissed. |
| **Dismiss all** | Every entry that can be dismissed goes. It shows at the foot of the list with two or more entries, and as an icon at the top of the dialog. |

### Dismissing

| Entry | What dismissing does |
| --- | --- |
| A notification | It's removed for everyone. |
| A repair | It's ignored in Home Assistant. |
| An update | For an admin, the version is skipped in Home Assistant. For everyone else, and for updates that install themselves, it's hidden in this browser. |
| A battery | It's hidden in this browser until the card has seen it charged and it runs low again. |
| A group | Every entry in it is dismissed. |
| Anything else | It's hidden in this browser until it changes or happens again. A bin comes back for the next pickup. |
| An alarm panel or an info | It can't be dismissed. |

Every card in the same browser shares its dismissals, and the browser keeps the last 64.

## Weather

With a weather entity under `weather`, the card warns ahead. The weather entity needs an hourly or twice daily forecast.

| Entry | When it shows |
| --- | --- |
| Rain, snow, hail or thunderstorms | While it's dry, up to 6 hours ahead, with the chance of rain. An hour counts as wet with a chance of 60 % or more, or 0.2 mm of rain. Snow is rain at 1 °C or less. |
| Frost | While it's above freezing, up to 18 hours before the first hour below 0 °C or 32 °F. It names the lowest temperature of those 18 hours. |
| Rain with a window open | The rain entry turns orange and counts the open windows. It then also shows once the rain has started. |

The card finds every window sensor in the house by itself, as a binary sensor or a cover with the window device class.

## Infos

Entities under `infos` show after the entries, like a tile card that takes turns. While an info shows, the card doesn't hide.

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
| Weather | The time as the title, like Now or Tomorrow, and the weather below. With `forecast_type`, it turns through as many days or hours as `forecast_slots` says. |
| Calendar | The next event as the title and when it starts. |
| Person or device tracker | The zone on a badge on the picture. `show_battery` adds the battery of the phone that tracks them. |
| Zone | The names of the people in it. |
| Thermostat or humidifier | What it's doing on a badge, as on a tile. |
| Anything else | Its state, or what `state_content` asks for. |

With `hide_when_empty: false`, the card stays when all is quiet. It then shows the weather from `weather` with what comes next, like this evening or tomorrow, and the next event of each calendar under `entities`.

## Who sees what

`audience` decides who sees which entries. With `only`, just the people listed see them. With `except`, everyone else does.

```yaml
audience:
  system:
    only: [person.anna]
  sensor.weather_warnings:
    except: [person.ben]
```

| Key | Covers |
| --- | --- |
| `system` | Home Assistant's notifications |
| `updates` | All updates |
| `repairs` | Repairs, which only admins see anyway |
| `batteries` | All batteries |
| An entity ID | That entity. The ID of the `weather` entity covers its rain and frost. |

The card knows people by the user linked to them under [People](https://my.home-assistant.io/redirect/people/). The rules only change this card, not what people see elsewhere in Home Assistant.

## Options

### Card

| Option | Default | Description |
| --- | --- | --- |
| `entities` | | The entities to watch, see [Entities](#entities) |
| `label` | | Also watches every entity with this label. In YAML, it takes the label's ID. |
| `weather` | | A weather entity for rain, snow and frost ahead, see [Weather](#weather) |
| `infos` | | Entities that show after the entries, see [Infos](#infos) |
| `updates` | `true` | Shows every available update. `false` shows only the updates under `entities` or with the `label`. |
| `repairs` | `true` | Shows repairs to admins. `false` hides them. |
| `batteries` | `false` | `true` shows every low battery of the house. Otherwise only the batteries under `entities` or with the `label` show. |
| `hide_when_empty` | `true` | Hides the card when there is nothing to show. `false` keeps it, with the weather and the next events. |
| `vertical` | `false` | `true` puts the icon above the text, as on a tile card. In a sections view, the card can then be 3 columns wide instead of 6. |
| `rotate` | `8` | The seconds the card shows each entry. At `0`, it turns only by hand. |
| `slide` | `up` | Whether the text slides `up` or to the `side` when the card turns. A swipe always slides it sideways. |
| `audience` | | Who sees which entries, see [Who sees what](#who-sees-what) |
| `css` | | Styles of one's own, see [Styling](#styling) |

### Entity

An entry under `entities` is an entity ID, or a map with `entity` and these options.

| Option | Description |
| --- | --- |
| `type` | The kind, from the table under [Entities](#entities). Without it, the card works it out. |
| `attribute` | The attribute to show, like `next_due` or `book.title`. A plain value becomes the title. |
| `name` | A name in place of the entity's name |
| `icon` | An icon in place of the entity's icon |
| `color` | A theme color like `green`, as on a tile, or any CSS color. Critical entries stay red, and warnings stay orange. |
| `image` | A picture from an attribute, or a URL, in place of the entity's own |
| `background` | `true` shows the picture blurred behind the card while this entry is on show. |
| `before` | How long ahead the entry shows, see [Before and after](#before-and-after) |
| `after` | How long the entry stays, see [Before and after](#before-and-after) |
| `tap_action` | What a tap on the entry does. By default, it opens the entity. |
| `visibility` | Conditions that must all hold, see [Conditions](#conditions) |
| `actions` | Buttons of one's own, each with a `label` and a `tap_action`. Only in YAML. |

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
| `name`, `icon`, `color`, `show_entity_picture` | As on a tile card. Without a name, a calendar leads with its event and a weather entity with the time. |
| `show_battery` | `true` adds the battery of the entity's device, in the color of its level. |
| `state_content`, `time_format` | What the second line shows, like `[temperature, state]` or `next_rising`. |
| `forecast_type` | `daily`, `hourly` or `twice_daily` adds a weather entity's forecast. |
| `forecast_slots` | How many days or hours of the forecast show. The default is 1. |
| `show_current`, `show_forecast` | As on Home Assistant's weather forecast card. Both are on unless set to `false`. |
| `tap_action`, `hold_action`, `double_tap_action` | By default, a tap opens the entity. A hold and a double tap work only on the closed card. |
| `visibility` | Conditions that must all hold for the info to show |

## Styling

Styles in `css` come after the card's own, so they win. They also reach the dialog.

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
| `--origami-pad`, `--origami-gap` | `10px`, `10px` | The padding, and the space between icon and text |
| `--origami-tile`, `--origami-icon` | `36px`, `24px` | The size of the icon area on the card, and of the icon |
| `--origami-row-tile` | `40px` | The size of the icon area in the list |
| `--origami-radius` | `8px` | The corner radius of the rows |
| `--origami-card-bg`, `--origami-row-bg` | theme, none | The card's and the rows' background |
| `--origami-hover`, `--origami-focus` | light tint, theme | The hover tint and the keyboard focus ring |
| `--origami-pulse-opacity` | `0.3` | How strongly the card pulses while an entry is critical. This also works in a theme. |
| `--origami-max-height` | none | The tallest the card and its dialog get. A longer list scrolls inside. It's `25dvh` in the footer and `70vh` in the dialog. This also works in a theme. |
| `--origami-bg-opacity`, `--origami-bg-blur` | `0.22` (`0.32` dark), `24px` | The opacity and blur of the background picture. These also work in a theme. |
| `--state-person-*-color` | theme | The color of a zone on a person's badge, like `--state-person-gym-color`. Without it, home is green, another zone blue and away grey. |
| `--ha-tile-*` | theme | The card follows the theme's tile variables. The icon and its ring take their shape from `--ha-tile-icon-border-radius`. |
| `--ha-button-*` | theme | The buttons in the list follow the theme's button variables, like `--ha-button-border-radius`. |
| `--ha-dialog-surface-background` | theme | The background of the dialog. In a theme, it colors every dialog of Home Assistant. |

| Part | Classes |
| --- | --- |
| Card | `.head` with `.icon`, `.cycle` for the ring, `.badge` for the count, `.tile-badge`, `.title` and `.secondary` |
| List | `.bar` with `.count`, the `.list` of `.row` elements and the `.foot` with `.clear` |
| Row | `.icon` with its `.tile-badge`, `.title`, `.time`, `.dismiss`, `.message` with the `.battery`, and the `.actions` with `.action` buttons. The dialog uses the same classes. |
| Dialog | `.heading` for the title at the top |
| Row state | `.warn` or `.crit`, and the kind in `data-kind`, like `update`, `weather` or `group` |
| Background picture | `.backdrop` |

The card speaks English and German. In other languages, it takes Home Assistant's own words where there are some.
