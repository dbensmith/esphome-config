# esphome-config

Contains common configuration settings for ESPHome devices that reference it via the `!include` directive.

See [ESPHome -- Remote Git Packages](https://esphome.io/components/packages.html#remote-git-packages) for more information.

## Usage

in your device yaml in ESPHome:

```
packages:
  # Simplify configuration by reusing common settings across all devices
  # https://github.com/dbensmith/esphome-config
  dbensmith.esphome-config:
    url: https://github.com/dbensmith/esphome-config
    files: [ common.yaml, uptime_sensor.yaml ]
    ref: main
    refresh: 0s
```

Select the files you want to include in the `files` property. In most cases, `common.yaml` is sufficient.

## WiFi SSID selection

`common.yaml` connects to `wifi_ssid` when it is defined, and otherwise falls
back to `wifi_ssid_default`. ESPHome substitutions cannot see the device's
board or variant, so there is no automatic capability detection: the fallback
is the 2.4 GHz SSID (`!secret wifi_ssid_2.4ghz`), which is what every current
device needs. The WiFi password is the same either way.

Because `common.yaml` never defines `wifi_ssid` itself, a file that defines
it wins regardless of package file order. Devices therefore need no changes
to their package lists, e.g. an Athom plug can keep
`files: [ athom-smart-plug-v2.yaml, common.yaml, common_web_server.yaml ]`,
and a Bermuda Bluetooth proxy can keep
`files: [ common.yaml, common_web_server.yaml ]` — with no hardware overlay
it simply uses the 2.4 GHz fallback.

For a new device: if its chip cannot use 5/6 GHz, including only
`common.yaml` is enough (the fallback applies). If it **can** use 5/6 GHz,
opt into the main SSID by defining `wifi_ssid: !secret wifi_ssid` in the
device's own substitutions; until then it safely uses the 2.4 GHz SSID.
