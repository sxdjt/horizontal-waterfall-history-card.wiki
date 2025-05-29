# Horizontal Waterfall History Card

A **horizontal waterfall history card** for Home Assistant that visualises a sensor's historical data, with "now" on the right side and previous data flowing off to the left.

<img width="513" alt="Example of card usage" src="https://github.com/user-attachments/assets/587e0135-f93e-43b9-81d2-04c64a1cd0b5" />


**Contributions are welcome!** See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

---

## Features

* **Horizontal timeline**: Columns represent equal time intervals over a specified number of hours.
* **Customisable layout**: Configure hours, intervals, columns, height, and more.
* **Compact & gradient modes**: Toggle compact styling and gradient backgrounds.
* **Threshold-based colouring**: Define value thresholds with custom colors.
* **Current value & labels**: Optionally display the current reading, time labels, and min/max values.

---

## Installation

### HACS (coming soon)

*HACS integration has been approved!*. More details coming soon...

### Manual Installation

1. Copy `horizontal-waterfall-history-card.js` into your Home Assistant `www` folder, for example:

   ```bash
   git clone https://github.com/sxdjt/horizontal-waterfall-history-card/ /config/www/horizontal-waterfall-history-card/
   ```
2. In Home Assistant, go to **Settings > Dashboards > ⋮ Resources** and add:

   * **URL**: `/local/horizontal-waterfall-history-card/horizontal-waterfall-history-card.js`
   * **Type**: JavaScript Module

---

## Usage

### Basic Configuration

```yaml
type: custom:horizontal-waterfall-history-card
entity: sensor.living_room_temperature
```

### Full Configuration Example

```yaml
type: custom:horizontal-waterfall-history-card
entity: sensor.living_room_temperature
title: "Temperature History"
hours: 24
intervals: 48
columns: 12
compact: false
gradient: false
height: 60
min_value: 60
max_value: 85
show_current: true
show_labels: true
show_min_max: false
unit: "°F"
thresholds:
  - value: 60
    color: "#4FC3F7"
  - value: 70
    color: "#81C784"
  - value: 80
    color: "#FFB74D"
  - value: 100
    color: "#FF8A65"
```

---

## Configuration Options

| Option         | Type    | Default      | Description                                                    |
| -------------- | ------- | ------------ | -------------------------------------------------------------- |
| `entity`       | string  | *required*   | The sensor entity ID to display history for.                   |
| `title`        | string  | `"History"`  | Custom title for the card.                                     |
| `hours`        | number  | `24`         | Total hours of history to display.                             |
| `intervals`    | number  | `48`         | Number of historical data points (columns).                    |
| `columns`      | number  | `12`         | Number of visible columns across the card width.               |
| `compact`      | boolean | `false`      | Use compact styling (minimize padding).                        |
| `gradient`     | boolean | `false`      | Enable gradient background instead of solid colors.            |
| `height`       | number  | `60`         | Height in pixels for each column.                              |
| `min_value`    | number  | *auto*       | Minimum scale value (auto-calculated if omitted).              |
| `max_value`    | number  | *auto*       | Maximum scale value (auto-calculated if omitted).              |
| `show_current` | boolean | `true`       | Display the current sensor value on the right edge.            |
| `show_labels`  | boolean | `true`       | Show time labels below each column.                            |
| `show_min_max` | boolean | `false`      | Display the min and max sensor values in the footer.           |
| `unit`         | string  | *auto*       | Override unit of measurement (auto-detected if not set).       |
| `thresholds`   | array   | See defaults | Array of threshold objects `{ value: number, color: string }`. |

#### Default Thresholds

| Value | Color     |
| ----- | --------- |
| 60    | `#4FC3F7` |
| 70    | `#81C784` |
| 80    | `#FFB74D` |
| 100   | `#FF8A65` |


---

## Styling

Leverage [card-mod](https://github.com/thomasloven/lovelace-card-mod) for custom CSS tweaks:

```yaml
type: custom:horizontal-waterfall-history-card
entity: sensor.temperature
card_mod:
  style: |
    :host {
      --card-background-color: rgba(0, 0, 0, 0.1);
      border: 2px solid var(--primary-color);
    }
```

---

## Changelog

For detailed release notes, check the [Releases](https://github.com/sxdjt/horizontal-waterfall-history-card/releases) page.

---

## License

This project is licensed under the MIT License. 