# ⏱ StreamElements Timer Widget – Chat Commands

This document explains how to control the Timer Widget using chat commands.

The widget supports multiple modes such as Pomodoro and Countdown, and can be controlled directly from chat.

The commands are designed to be simple and moderator-friendly.

## ⚙️ Command Prefix

Every command must start with a prefix.

### Default prefix:
```
!
```
### Example command:
```
!start
```
### If you change the prefix to something else (for example $):
```
$start
```
## ⏱ Time Control Commands

**settime**

###Default command name:
```
settime
```
Sets the time of the current session.

### This command works only with:

| mode #1 | mode #2 |
|--|--|
| Countdown (no date) | Pomodoro |

The widget automatically detects the active mode.

### Countdown Mode

Provide one number (minutes).
```
!settime 30
```
Sets the timer to 30 minutes.

### Pomodoro Mode

### Provide two numbers:
```
!settime 30 10
```
### Meaning:

30 = focus time
10 = break time

**add**

### Default command name:
```
add
```
Adds time to the current session.

### Example:
```
!add 10
```
Adds 10 minutes to the timer.

## ▶️ Session Control Commands
**start**

### Default command:
```
start
```
Starts or restarts the timer using the default widget settings.

### Example:
```
!start
```
**pause**

### Default command:
```
pause
```
Pauses the timer.

## Example:
```
!pause
```
The timer can be resumed later.

**resume**

### Default command:
```
resume
```
Resumes the timer after a pause.

### Example:
```
!resume
```
**stop**

### Default command:
```
stop
```
Completely stops the session.

### Example:
```
!stop
```
After using stop, the timer cannot be resumed.

### To start again you must use:
```
!start
```
or
```
!mode
```
## 🎨 Style Commands
**preset**

### Default command:
```
preset
```
Changes the widget style preset.

Next preset
```
!preset
```
Switches to the next style in the list.

### Select specific preset
```
!preset 2
```
### Available presets:
```
1
2
3
4
```
## 🔄 Mode Command
**mode**

### Default command:
```
mode
```
Changes the timer mode.

Pomodoro (default settings)
```
!mode pomodoro
```
Loads Pomodoro using widget default settings.

Pomodoro (custom time)
```
!mode pomodoro 30 10
```
Meaning:

30 = focus time
10 = break time

**Countdown**
```
!mode countdown 15
```
Starts a 15 minute countdown.

## Other modes

Other modes do not support custom settings.

### Example:
```
!mode <mode_alias>
```
## 📝 Text Commands
**title**

Sets the main title of the widget.

### Example:
```
!title Study Session
```
**stitle**

Sets the subtitle of the widget.

### Example:
```
!stitle Focus Time
```
### 💡 Example Workflow

Example Pomodoro session:
```
!mode pomodoro 30 10
!title Coding Stream
!stitle Deep Focus
```
Example Countdown session:
```
!mode countdown 60
```
