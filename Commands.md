All options with `--` follow the main command. (prefix: `!`)

All commands can be issued through the menus.

# GM Commands

## `!mwcal`
Opens the Calendar Menu.

<details>
<summary>Calendar related Commands</summary>

### `--world --{World}`
Switches the Calendar to the selected world.
Valid Options: `Eberron`, `Faerun`, `Greyhawk`, `Modern`, `Tal'Dorei`

### `--setday --{Number}`
Sets the current day to the number you insert.

### `--setmonth --{Number}`
Sets the current month to the number you insert.

### `--setyear --{Number}`
Sets the current year to the number you insert.

### `--settime --hour --{Number} --minute --{Number}`
Sets the current time to the numbers you insert. (24 hour)

### `--advance --{Number} --{Type}`
Advances the time by the number and type you insert.

Valid Types: `Short Rest`, `Long Rest`, `Minute`, `Hour`, `Day`, `Week`, `Month`, `Year`

### `--show`
Displays current Calendar to the Players.

### `--reset`
Resets the Calendar to the default values.
</details>

<details>
<summary>Weather related Commands</summary>

### `--weather`
Randomizes the Weather.

#### `--toggle`
Toggles the Weather Display.
</details>

<details>
<summary>Moon related Commands</summary>

### `--moon`
Resets the Moon Phase.

#### `--phase --{Name}`
Sets the Moon Phase to the name you insert. (Add `--phase2 --{Name}` for Eberron)

Valid Phases: `Full Moon`, `Waning Gibbous`, `Last Quarter`, `Waning Crescent`, `New Moon`, `Waxing Crescent`, `First Quarter`, `Waxing Gibbous`

#### `--toggle`
Toggles the Moon Display.
</details>

## `!month --{Name/Number} --{Name}`
Renames a Month of the selected World to the Name you insert.

Valid Names:
| Faerûn | Eberron | Greyhawk | Modern | Tal'Dorei |
|:------:|:-------:|:--------:|:------:|:---------:|
| Hammer | Zarantyr | Needfest | January | Horisal |
| Alturiak | Olarune | Fireseek | February | Misuthar |
| Ches | Therendor | Readying | March | Dualahei |
| Tarsakh | Eyre | Coldeven | April | Thunsheer |
| Mirtul | Dravago | Growfest | May | Unndilar |
| Kythorn | Nymm | Planting | June | Brussendar |
| Flamerule | Lharvion | Flocktime | July | Sydenstar |
| Eleasis | Barrakas | Wealsun | August | Fessuran |
| Eleint | Rhaan | Richfest | September | Quen'pillar |
| Marpenoth | Sypheros | Reaping | October | Cuersaar |
| Uktar | Aryth | November | Goodmonth | Duscar |
| Nightal | Vult | Harvester | December | |
| | | Brewfest | |
| | | Pathwall | |
| | | Ready'reat | |
| | | Sunsebb | |

## `!alarm`
Opens the Alarm Menu.

### `--{Number}`
Opens the Menu for the Alarm you insert.

<details>
<summary>Existing Alarm Commands</summary>

#### `--settitle --{Title}`
Sets the Title of the Alarm.

#### `--setdate --{Date}`
Sets the Date of the Alarm. (Format: `DD.MM.YYYY`)

#### `--settime --{Time}`
Sets the Time of the Alarm. (Format: `HH:MM` [24h])

#### `--setmessage --{Message}`
Sets the Message of the Alarm.
</details>

### `--new`
Opens the Alarm Creator Menu.

<details>
<summary>New Alarm Commands</summary>

#### `--title --{Text}`
Sets the Title of the Alarm to the Text you insert.

#### `--date --{Date}`
Sets the Date of the Alarm to the Date you insert. (Format: `DD.MM.YYYY`)

#### `--time --{Time}`
Sets the Time of the Alarm using the Time you insert. (Format: `HH:MM` [24h])

#### `--message --{Text}`
Sets the Message of the Alarm to the Text you insert.
</details>

### `--delete --{Number}`
Deletes the Alarm you insert.

### `--reset`
Resets the Alarms to the default values.

# Player Commands

### `!mwcal`
Displays the current Calendar.