# module_hdc1080

Опциональный модуль датчика температуры и влажности HDC1080 (I2C) для [EspModular-Core](https://github.com/Arcanum753/EspModular-Core).
/ Optional HDC1080 temperature and humidity sensor module (I2C) for EspModular-Core.

## Features

- I2C address `0x40`; manufacturer ID `0x5449`, device ID family `0x10xx` (`0x1000`, clone `0x1050`).
- Separate temperature and humidity measurements (14-bit), heater off.
- Publishes availability and readings to the `core_state` resource bus; web page and terminal are read-only.
- Also provides t/RH compensation data for `module_ccs811`.
- Hot-plug: re-detected on the next poll after a failure.
- Web page `hdc1080.html` with 1-second refresh; terminal command `hdc`.
- Default I2C pins: ESP32 SDA=21/SCL=22, ESP8266 SDA=4/SCL=5.
- Platforms: ESP8266 and ESP32 (ESP32 tested); no config file.

## Resources (`core_state`)

| Resource | Type | Description |
|---|---|---|
| `hdc1080.available` | BOOL, ro | Sensor found and measurement successful |
| `hdc1080.temperature` | F32, ro | Temperature, °C |
| `hdc1080.humidity` | F32, ro | Relative humidity, %RH |

## Configuration

No config file.

## Web & Terminal

Web page: `hdc1080.html` (`web/_menu.html`), readings refresh every second.

HTTP endpoints:

- `GET /hdc1080/info` — state, address, IDs and readings (CVT);
- `GET /hdc1080/read` — readings only (polled every second);
- `GET /hdc1080/ver` — module version.

Terminal command `hdc` (`hdc help`): `hdc show` — state, address, ID, temperature and humidity.

## Installation

1. Clone this repository into `src/module_hdc1080` (or run `python python/fetch_modules.py --env esp32-i2c-mapper`).
2. Add `+<module_hdc1080/>` to the target env `src_filter`.
3. Add `src/module_hdc1080/module_hdc1080.ini` to `extra_configs` in `platformio.ini`.
4. Build the env; the module is registered via `[registry]`.

## Macro example

```lua
every("0 * * * * *", function()
    print("HDC1080", hdc1080.available, hdc1080.temperature, hdc1080.humidity)
end)
```

Ready-to-use cron examples: `module_macros/web/macros/sensors_15s.lua`,
`sensors_30s.lua`, `sensors_1m.lua`, `sensors_5m.lua`.

## Tested

2026-11-19, ESP32, env `esp32-i2c-mapper`, firmware `0.117.20261119_1754.2104`:

- Address `0x40`, manufacturer `0x5449`, device id `0x1050` (compatible clone).
- Readings: `29.1 °C`, `73.0 %RH`.
- Separate T/RH reads: the clone's sequential mode returned `0xFFFF` for humidity.
- Compensation source for CCS811 confirmed in the log.
- Web pages/endpoints and terminal commands verified.

## Documentation

See [`AGENTS.md`](AGENTS.md) for architecture, requirements and limitations.

## License / Лицензия

[MIT License](LICENSE) — распространяется в виде **«как есть» (as-is)** без гарантий и ответственности автора. При использовании в производных проектах приветствуется ссылка на репозиторий и автора: **Фарсиев Ш. А. (псевдоним — Самуил Германович Арканум, [Arcanum753](https://github.com/Arcanum753))**.
