# Keeping the `dreame_vacuum` (Tasshack) integration on the local server

The add-on publishes its own MQTT discovery entities, and that is enough to
drive a robot from Home Assistant. It is not enough for Tasshack's dashboard
cards: those are registered by the integration's frontend and read the
integration's entities and attributes. If you already run the integration and
want to keep its entities, cards, history and automations while the robot is
served locally, run the integration against this add-on instead of the cloud.

This is what the add-on's `integration_api` option is for: it answers the
vendor HTTP API the integration expects, and the integration then connects its
own MQTT client to this add-on's broker (`bindDomain` in the device record).

## 1. Add-on options

- `vendor`, `region`, `device_model`, `device_name`: as for the robot itself.
- `broker_port`: `19973` for Dreame robots, `19974` for MOVA.
- `integration_api: true`: answers the HTTP API on `api_port` (13267) and lets
  the integration's MQTT client into the broker.
- `discovery_set: extras`: publish only what the integration lacks
  (antiscalant sensor and reset). The add-on also refuses its own `all` set
  while another entity holds `sensor.<name>_state`, so this is belt and braces.
- `dns: off` is fine; the names below are answered by your router or resolver.

## 2. DNS

Point these exact names at the Home Assistant host in your local resolver:

| Name | Purpose | Port |
| --- | --- | --- |
| `<SHARD>.mt.<REGION>.<api domain>` (e.g. `10000.mt.us.iot.dreame.tech`) | the robot's MQTT broker | broker_port |
| `<REGION>.<api domain>` (e.g. `us.iot.dreame.tech`) | the integration's HTTP API | 13267 |

Keep the robot's ordinary DNS working: it checks that it is online against
well-known sites, and stopping DNS for those can make some firmware turn its
Wi-Fi off.

## 3. Patch the integration

Stock Tasshack verifies its HTTP API certificate against the public CA store
and the hostname. The local server presents the vendor chain, which has no
subjectAltName, so login fails with `leaf server certificate has no
subjectAltName`.

`patches/tasshack-v2.0.3-local-api.patch` changes one line: the API client's
TLS socket gets `private_ca=True`, i.e. the same trust mode the integration
already uses for MQTT (the vendor root is baked into `protocol.py` as
`DREAME_CLIENT_ROOT_CA`).

```
cd /config/custom_components/dreame_vacuum
patch -p1 < <this repo>/docs/patches/tasshack-v2.0.3-local-api.patch
```

Then restart Home Assistant Core (a custom component change is not reloadable).

The patch is lost on every integration update. Re-apply it after updating, or
pin the version. Check the context line before applying: the patch is written
against v2.0.3.

## 4. Re-add the integration

Delete the old (cloud) entry first: the integration keys devices by MAC, so a
new entry for the same robot is refused while the old one exists.

Add the integration, choose your vendor account type, your region, and any
username and password (the local server accepts every login). The device list
is answered by the add-on, so the robot appears at once; the entity IDs come
back as before because the unique ID is the MAC.

If the entry lands in `setup_retry` ("device offline"), the robot was not
connected to the add-on at that moment. Let it reconnect, then reload the
config entry (Settings → Devices & services → the integration → ⋮ → Reload).

## Notes

- The add-on's API has no authentication: it answers every login. Keep port
  13267 on the LAN, never forwarded.
- The integration downloads its dashboard card bundle from the internet
  (`api.tasshack.com`, keyed by integration version). Cards are blank if that
  fetch fails.
- With the robot served locally, its commands and properties take the local
  path; the integration's own MQTT client is the second subscriber on the
  add-on's broker.
