<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/TheFes/ha-blueprints/blob/main/images/TheFesCasa_logo_bp_dark.png?raw=true">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/TheFes/ha-blueprints/blob/main/images/TheFesCasa_logo_bp_light.png?raw=true">
  <img alt="thefes.casa blueprints logo" src="https://github.com/TheFes/ha-blueprints/blob/main/images/TheFesCasa_logo_bp_light.png?raw=true">
</picture>

# Weather Forecasts - Local

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FTheFes%2Fha-blueprints%2Fblob%2Fmain%2Fweather%2F1_voice_weather_forecast_local.yaml)

Using this blueprint you can create an automation to request the weather forecast. The automation runs totally local, no LLM is required to use this automation.

## Requirements

* Home Assistant 2024.10 or newer

## Limitations of this automation

* The sentences used to trigger the automation are rather strict
* For full days you can only ask forecasts up to one week ahead and for a period of one full day, or for the weekend. For partial days only `night`, `morning`, `afternoon` and `evening` are possible (optionally combined with a day, like `tomorrow morning` or `saturday evening`), no other (subset of) hours.
* The response is predefined, and therefore will follow the same format every time you request the weather. 
* In case you want to use it in another language as English, you need to provide translations for a large number of settings. You can also find translations in the `translations` folder in this directory.

## How to use the blueprint

1. Import the blueprint using the button above
2. Create an automation using the blueprint
3. Provide a weather entity which will be used for the forecasts
4. (optionally) change or add the triggers provided in the blueprint settings
5. (optionally) change the phrases used to refer to the days and day parts
6. (optionally) change the response given by Assist

## Detailed instructions for blueprint settings

### Weather entity

|Setting|Type|Description|
|---|---|---|
|Weather Entity|Entity|The weather entity which will be used to get the forecasts from. This best functionality it should be able to provide `hourly` and `daily` forecasts, and the `daily` forecast should include the current day (otherwise you won't be able to ask for today's weather).|

### Trigger settings

|Setting|Type|Description|
|---|---|---|
|Trigger for weather forecast|Text|The sentences which will trigger the automation. `{phrase}` refers to the moment from which you want the forecast, e.g. `Tomorrow` or `afternoon`|

#### Trigger sentence syntax

||Description|Example
|---|---|---|
|`[` `]`|An optional part, the sentence will trigger with, or without it|`what is the [current] weather`|
|`\|`|Indicates `or`. Can also be used in an optional part|`what is the weather [currently\|right now]`|
|`(` `)`|Can be used in combination with the `\|` to indicate at least one of the options is required|`(what's\|what is) the weather`|

Capitalization is ignored when checking a (voice) command with a trigger sentence. Double spaces (due to optional parts) are trimmed.

### Settings for the daily forecast / Settings for the forecast of a part of a day

These settings can be use to set which terms can be used to request a forecast. Multiple terms can be entered for a single parameter.

#### Note on the terms for the weekend

With the terms set for `Weekend` you can request the forecast for Saturday and Sunday in one go, for example `What's the weather like this weekend`. This needs a weather entity with a daily or twice-daily forecast.

- From Monday to Friday you get the forecast for the upcoming Saturday and Sunday
- On Saturday you get the forecast for today and tomorrow
- On Sunday you only get the forecast for today

The names of the days in the response are taken from the first term set for `Saturday` and `Sunday`.

#### Note on the terms for part of a day

When checking for the terms which are part of the day, they will also be checked against the values set for `Tomorrow`. If there is a match for one of the terms for `Tomorrow`, a day will be added.
So `What is the weather for this morning` will give the weather for the morning of today, and `What is the weather for tomorrow morning` will give the forecast for the morning of the next day.

A term for a part of the day can also be combined with any of the terms for a day. `saturday afternoon` will give the forecast for the afternoon of next Saturday, and `day after tomorrow evening` for the evening of the day after tomorrow. This needs a weather entity with an hourly forecast which goes far enough ahead.

When you ask for a part of the day which has already passed (for example `morning` in the afternoon), the forecast for that part of the next day is given.

### Settings for the responses

First part of this section set how the state of the weather entity will be used in the response. So for example the state `windy-cloudy` will be `windy and cloudy`.

#### `response_current` vs `response_forecast` vs `response_weekend`

- `response_current`: Used when the question is about the current weather. The variables below will contain data about today. Can be used together with the *Current state variables* to e.g. show current temperature **and** min/max for today.
- `response_forecast`: Used when the question is about future weather. The variables below will contain data about the requested `{{ phrase }}`.
- `response_weekend`: Used when the question is about the weekend. The forecast is in the `weekend_forecasts` variable, the other forecast variables below are not available. The *Current state variables* and the thresholds can be used.

#### Variables

These variables can be used in the response. For all numeric values, the `Value round` setting in the blueprint is used (defaults to 0 digits).

Not every weather provider provides all values. In the forecast for a full day, values which are not provided are `none`, so make sure your own response template can handle that (for example by using `uv_index | float(-1) > 3` instead of `uv_index > 3`, or `rain_expected` instead of comparing `precipitation_probability`). Otherwise the response will fail with an error.

| Variable | Type | Description |
| :--- | :--- | :--- |
| `apparent_temperature` | number | The (highest) apparent temperature |
| `condition` | text | The (most frequent occurring) weather condition |
| `condition_translated` | text | The translated condition using the blueprint settings |
| `cloud_coverage` | number | The (highest or average) percentage of cloud coverage |
| `dew_point` | number | The (highest) dew point |
| `humidity` | number | The (highest) humidity |
| `pressure` | number | The (highest) pressure |
| `temperature` | number | The (highest) temperature |
| `templow` | number | The low temperature for the day forecast. For a part of a day, this is the lowest temperature in that part |
| `precipitation` | number | The (total) precipitation |
| `precipitation_probability` | number | The (highest) probability for rain |
| `rain_expected` | boolean | `true` when the precipitation probability is above the `Rain warning threshold`. When the weather provider doesn't provide a precipitation probability, `true` when any precipitation is expected |
| `rain_warning_threshold` | number | Set in the blueprint settings, can be used to not respond about rain when the probability is low |
| `wind_speed` | number | The (highest) wind speed |
| `wind_direction` | text | The cardinal wind direction |
| `wind_phrase` | text | Term to describe the wind as set in the blueprint settings |
| `wind_gust_speed` | number | The (highest) wind gust speed |
| `wind_threshold` | number | Set in the blueprint settings, can be used to not respond about wind when the speed is low |
| `wind_joke_threshold` | number | Set in the blueprint, it is used in the default response template to issue a small joke about the wind |
| `wind_warning_threshold` | number | Set in the blueprint, can be used to issue a warning about the wind |
| `uv_index` | number | The (highest) UV index |

#### Weekend variable

`weekend_forecasts` is only available in `response_weekend`. It is a list with an item for each day of the weekend (only Sunday when you ask on Sunday), and each item contains:

| Key | Type | Description |
| :--- | :--- | :--- |
| `name` | text | The name of the day, the first term set for `Saturday` or `Sunday` |
| `forecast` | dictionary | The forecast for that day as provided by the weather entity, for example `temperature`, `templow`, `condition` and `precipitation_probability`. Empty when there is no forecast for that day. The values are not rounded, and the condition is not translated |

#### Current state variables

These variables always provide the real-time state directly from the weather entity's state attributes at the time of execution.

| Variable | Type | Description |
| :--- | :--- | :--- |
| `current_condition` | text | The current weather condition |
| `current_condition_translated` | text | The translated current condition based on blueprint settings |
| `current_temperature` | number | The current temperature |
| `current_humidity` | number | The current humidity percentage |
| `current_dew_point` | number | The current dew point |
| `current_cloud_coverage` | number | The current percentage of cloud coverage |
| `current_uv_index` | number | The current UV index |
| `current_pressure` | number | The current air pressure |
| `current_apparent_temperature` | number | The current "feels like" temperature |
| `current_wind_gust_speed` | number | The current wind gust speed |
| `current_visibility` | number | The current visibility distance |
| `current_precipitation` | none | Deprecated, always `none`. Home Assistant weather entities don't provide a current precipitation amount. Use `precipitation` from the forecast instead |
| `current_wind_bearing` | number | The current wind bearing in degrees |
| `current_wind_direction` | text | The current wind direction cardinal |
| `current_wind_speed` | number | The current wind speed |
| `current_wind_phrase` | text | Term to describe the current wind as set in the blueprint settings |