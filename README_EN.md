# Universal Entity State Trigger Dual Notification Blueprint

Sends both persistent notification and notify.notify when any entity state changes. Supports time/weekday conditions and optional Global Conditions.

## Features

- **Multi-entity Support**: Select multiple entities; any state change triggers notification
- **Dual Notification**: Sends both Persistent Notification and notify.notify
- **Time Condition**: Set effective time range
- **Weekday Condition**: Specify which days of the week are active
- **Global Conditions**: Support any additional conditions (state, numeric comparison, etc.)
- **Custom Content**: Title and message support Jinja2 templates
- **Auto-generate**: When title/message is empty, automatically generates with area, state change info

## Installation

### Method 1: Import via URL

1. Go to Home Assistant
2. Settings → Automations & Scenes → Blueprints
3. Click "Import Blueprint" in the bottom right
4. Enter URL:
   ```
   https://github.com/woowtech/ha-blueprints/blob/main/automation/entity_state_trigger_notify.yaml
   ```

### Method 2: Manual Installation

1. Copy `entity_state_trigger_notify.yaml` to:
   ```
   /config/blueprints/automation/woowtech/
   ```
2. Go to Developer Tools → YAML → Reload Automations

## Usage

### Basic Configuration

1. **Trigger Entities**: Select entities to monitor (multi-select)
2. **Execution Time** (optional): Set start/end time and weekdays
3. **Global Conditions** (optional): Add additional conditions
4. **Notification Content** (optional): Customize title and message

### Available Variables (Jinja2)

When customizing notification content, you can use:

| Variable | Description |
|----------|-------------|
| `trigger.entity_id` | Triggered entity ID |
| `trigger.from_state.state` | Previous state |
| `trigger.to_state.state` | New state |
| `now()` | Current time |

### Default Notification Format

```
Title: State Change - {entity_name}
Message:
  Time: 2026-01-28 10:30:00
  Area: Living Room
  State: off ➜ on
```

## Examples

### Example 1: Door/Window Sensor Notification

Monitor all door/window sensors:

- Trigger Entities: Select all `binary_sensor.door_*` or `binary_sensor.window_*`
- Time Condition: All day (default)
- Notification Content: Leave empty (use default format)

### Example 2: Work Hours Equipment Monitoring

Monitor specific equipment during work hours only:

- Trigger Entities: `switch.office_equipment`
- Start Time: `09:00:00`
- End Time: `18:00:00`
- Weekdays: Monday to Friday

### Example 3: With Global Condition

Only send notification when someone is home:

- Trigger Entities: Any sensor
- Global Conditions:
  ```yaml
  - condition: state
    entity_id: binary_sensor.home_occupancy
    state: "on"
  ```

## Compatibility

- Home Assistant 2024.1+ (2026.x recommended)
- Uses new syntax: `triggers`, `conditions`, `actions`, `action`

## Author

**WOOW TECH CO., LTD.**
- Author: Matt
- GitHub: [woowtech/ha-blueprints](https://github.com/woowtech/ha-blueprints)

## License

MIT License
