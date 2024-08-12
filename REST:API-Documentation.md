# API
The web interface communicates with a REST: API on the ESP32. You can use that API to set configurations not selectable 
via the web interface (e.g. baud rate). It also allows you to easily integrate DroneBridge for ESP32.


## Request settings
```http request
GET http://dronebridge.local/api/settings
```

## Request stats
```http request
GET http://dronebridge.local/api/system/stats
```

## Request ESP32 info
```http request
GET http://dronebridge.local/api/system/info
```

## Request IP and port of active UDP connections
```http request
GET http://dronebridge.local/api/system/clients
```

## Trigger a reboot
```http request
POST http://dronebridge.local/api/system/reboot
```

## Trigger a general settings change:
Send a valid JSON
```json
{
  "esp32_mode":	2,
  "wifi_ssid":	"DroneBridge",
  "wifi_pass":	"dronebridge",
  "ap_channel":	6,
  "trans_pack_size":	128,
  "tx_pin":	4,
  "rx_pin":	5,
  "cts_pin":	0,
  "rts_pin":	0,
  "rts_thresh":	64,
  "baud":	115200,
  "telem_proto":	4,
  "ltm_pp":	2,
  "ap_ip":	"192.168.2.1",
  "static_client_ip":	"",
  "static_netmask":	"",
  "static_gw_ip":	""
  }
```
to
```http request
POST http://dronebridge.local/api/settings
```

## Manually add a UDP connection target:
Send a valid JSON
```json
{
  "ip": "XXX.XXX.XXX.XXX",
  "port": 452
}
```
to
```http request
POST http://dronebridge.local/api/settings/clients/udp
```

## Assign a static IP to the ESP32 when in WiFi client mode:
Send a valid JSON to set static IP and send the same JSON but with empty strings (`"client_ip": ""`) to remove the static IP setting
```json
 {
  "client_ip": "XXX.XXX.XXX.XXX",
  "netmask": "XXX.XXX.XXX.XXX",
  "gw_ip": "XXX.XXX.XXX.XXX"
 }
```
to
```http request
POST http://dronebridge.local/api/settings/static-ip
```

# Testing
Check `/test` for scripts triggering the API.

 To test the frontend without the ESP32 run 

 ```sh
 npm install -g json-server
 json-server db.json --routes routes.json
 ```
Set `const ROOT_URL = "http://localhost:3000/"` inside `index.html` and the `<script>` block