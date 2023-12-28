# QKeyPie Configuration Documentation

This guide provides detailed insights into configuring the Xencelabs QuickKeys device using QKeyPie, allowing for extensive customization tailored to a wide range of user needs.

## Server-Level Configuration

- **`[server]` Section**: Typically contains global settings and actions for the device.
  - *Example*: `on_enter = [{ Macro = "clean_buttons" }]`

## Macros

- **`[macros]` Section**: Define sequences of commands as macros for efficiency.
  - *Example*: `clean_buttons = [{ SetButtonText = ["Button0", ""] }]`

## Wheels

- **`[wheels]` Subsections**: Customize the wheel's behavior for various actions.
  - *Example*: `[wheels.zoom] on_clockwise = [{ Key = [{ Unicode = "+" }, "Click"] }]`

## Buttons

- **`[buttons]` Section**: Configure actions for individual buttons.
  - *Example*: `[buttons.say_hi] on_press = [{ Text = "Hi!" }]`

## Button Sets

- **`[buttonsets]` Section**: Group buttons into layouts for different contexts.
  - *Example*: `[buttonsets.mouse] button0 = "mouse_horizontal"`

## Profiles

- **`[profiles]` Section**: Define profiles comprising specific button sets and wheel configurations.
  - *Example*: `[profiles.shell] on_enter = [{ ShowBanner = [2, "-- SHELL --"] }]`

## Command Inventory

Commands define actions taken for specific events, like button presses or profile changes.

### Macro Commands
- `Macro`: Triggers a macro.
  - *Example*: `{ Macro = "clean_buttons" }`

### Screen and Orientation Commands
- `SetScreenOrientation`: Adjusts screen orientation.
  - *Example*: `{ SetScreenOrientation = "Rotate180" }`
- `SetScreenBrightness`: Controls brightness levels.
  - *Example*: `{ SetScreenBrightness = "Medium" }`
- `SetSleepTimeout`: Sets sleep mode timeout.
  - *Example*: `{ SetSleepTimeout = 60 }`

### Wheel Commands
- `SetWheelSpeed`: Configures wheel speed.
  - *Example*: `{ SetWheelSpeed = "Normal" }`
- `SetWheelColor`: Changes wheel color.
  - *Example*: `{ SetWheelColor = [255, 0, 0] }`
- `ChangeWheel`: Switches wheel configurations.
  - *Example*: `{ ChangeWheel = "Next" }`

### Button Commands
- `SetButtonText`: Assigns text to a button.
  - *Example*: `{ SetButtonText = ["Button1", "Play"] }`
- `ChangeButtonSet`: Changes button set.
  - *Example*: `{ ChangeButtonSet = "Next" }`
- `ChangeProfile`: Switches profiles.
  - *Example*: `{ ChangeProfile = ["Next", "First", "First"] }`

### Key Commands
- `Key`: Simulates key actions.
  - *Example*: `{ Key = ["Control", "Press"] }`

### Mouse Commands
- `MoveMouse`: Controls mouse movement.
  - *Example*: `{ MoveMouse = [10, 0, "Rel"] }`
- `Button`: Simulates mouse button actions.
  - *Example*: `{ Button = ["Left", "Press"] }`

### Text and Banner Commands
- `Text`: Outputs text.
  - *Example*: `{ Text = "Hello World" }`
- `ShowBanner`: Displays a banner message.
  - *Example*: `{ ShowBanner = [2, "Welcome"] }`

### Sleep Command
- `Sleep`: Pauses execution.
  - *Example*: `{ Sleep = 500 }`

### Run Command
- `Run`: Executes an external command.
  - *Example*: `{ Run = ["pulsemixer", "--change-volume", "+5"] }`

### Debug Commands
- `Debug`: Used for debugging and logging.
  - *Example*: `{ Debug = "on_press" }`

The above commands and sections provide a framework for tailoring the Xencelabs QuickKeys device to a diverse range of applications, enhancing user experience and productivity.
