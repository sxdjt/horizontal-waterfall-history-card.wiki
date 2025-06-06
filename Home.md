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

## Configuration

### Basic 
```yaml
type: custom:waterfall-history-card
entity: sensor.living_room_temperature
```

### Full Configuration Example
```yaml
type: custom:waterfall-history-card
entity: sensor.living_room_temperature
title: "Temperature History"
hours: 24
intervals: 48
columns: 12
compact: false
gradient: false
height: 60
max_value: 85
min_value: 60
show_current: true
show_labels: true
show_min_max: false
unit: "°F"
digits: 1 
thresholds:
  - value: 60
    color: "#4FC3F7" # cold
  - value: 70
    color: "#81C784" # cool
  - value: 80
    color: "#FFB74D" # warm
  - value: 100
    color: "#FF8A65" # hot
```

#### Styling with Card-mod
You can use [card-mod](https://github.com/thomasloven/lovelace-card-mod) for additional styling:
```yaml
type: custom:horizontal-waterfall-history-card
entity: sensor.temperature
card_mod:
  style: |
    :host {
      --card-background-color: rgba(0,0,0,0.1);
      border: 2px solid var(--primary-color);
    }
```

## Configuration Options

| Option | Type | Description | Default Value | Required |
| ----- | ----- | ----- | ----- | ----- |
| `entity` | `string` | The Home Assistant entity | (None) | **Yes** |
| `columns` | `number` | A hint for Home Assistant's Lovelace grid layout, indicating the preferred width in columns. | `12` | No |
| `compact` | `boolean` | If `true`, the card will use a more compact visual style with smaller fonts and reduced margins. | `false` | No |
| `digits` | `number` | The number of decimal places to display for sensor values (current, min, max, and bar tooltips). | `1` | No |
| `gradient` | `boolean` | If `true`, colors will smoothly interpolate between defined `thresholds`. If `false`, colors will snap to the defined threshold color. | `false` | No |
| `height` | `number` | The height of the waterfall display area in pixels. | `60` | No |
| `hours` | `number` | The number of hours of historical data to display. | `24` | No |
| `intervals` | `number` | The number of vertical bars (segments) to divide the historical period into. More intervals mean more granular display. | `48` | No |
| `max_value` | `number` | The maximum value for the color scale. If `null`, the maximum value from the data will be used. | `null` | No |
| `min_value` | `number` | The minimum value for the color scale. If `null`, the minimum value from the data will be used. | `null` | No |
| `show_current` | `boolean` | If `true`, the current sensor value will be displayed in the header. | `true` | No |
| `show_labels` | `boolean` | If `true`, time labels ("Xh ago" and "Now") will be displayed below the waterfall. | `true` | No |
| `show_min_max` | `boolean` | If `true`, the minimum and maximum values observed in the displayed history will be shown. | `false` | No |
| `thresholds` | `array` | An array of objects, each with a `value` and `color` property. These define the points at which the bar colors change. | See detailed section | No |
| `title` | `string` | The title displayed at the top of the card. | `History` | No |
| `unit` | `string` or `null` | Overrides the unit of measurement retrieved from the entity's attributes. | `null` | No |


---

## Changelog

For detailed release notes, check the [Releases](https://github.com/sxdjt/horizontal-waterfall-history-card/releases) page.

---

## License

This project is licensed under the MIT License. 