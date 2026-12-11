# Troubleshooting

## Dashboard Shows `starting`

Rivet has started its HTTP server and is waiting for the Canon connection or
the first Live View frame.

Check:

- Windows is connected to the Canon `EOST100 -*_Canon0A` SSID.
- The camera is in smartphone connection mode.
- The camera screen is waiting for the Canon smartphone application.
- `--local-address` matches the PC Wi-Fi IPv4 address.

## Wi-Fi Disconnects During the First Connection

The camera shows a confirmation prompt the first time a PC connects. If nobody
confirms it, the camera closes its Wi-Fi network.

1. Return the camera to smartphone connection mode.
2. Select the Canon SSID again from the Windows Wi-Fi panel.
3. Press **OK** on the camera when the confirmation prompt appears.

Rivet keeps retrying, so it does not need a restart.

## Camera Is Unreachable While Ethernet Is Connected

The probe reports `"reachable": false`, or the dashboard stays at `starting`,
while Ethernet and the Canon Wi-Fi are both connected.

Check:

- `--local-address` is the Wi-Fi IPv4 address, not the Ethernet address. Run
  `bun run dev -- --interfaces` to list both.
- Windows still shows the Canon SSID as connected.

If the camera stays unreachable, disconnect Ethernet and probe again. If the
probe then succeeds, the home network conflicts with the camera network. Move
the home router to a different range, such as `192.168.50.x`.

## Dashboard Shows `stalled`

Rivet has a previous frame, but no fresh frame arrived within the stall window.

Check:

- Camera battery level.
- Camera sleep settings.
- Wi-Fi signal strength.
- Whether the camera returned to a menu or pairing screen.

## Snapshot Returns 503

`/snapshot.jpg` returns `503` until Rivet has received its first valid frame.
The dashboard and OBS URL remain available while camera connection retries
continue.

## OBS Shows a Blank Source

Open the dashboard first. If the dashboard is `streaming`, remove and re-add the
OBS Browser Source with:

```text
http://127.0.0.1:8787/live.mjpg
```

Use source dimensions:

```text
Width: 480
Height: 320
```

## Windows Stops Listing Wi-Fi Networks

Do not reset Wi-Fi adapters from scripts or command-line diagnostics. Select
the Canon SSID from the Windows Wi-Fi panel. If Windows stops listing networks,
restart Windows and reconnect from the Wi-Fi panel.

## Local Address Is Not Available

Run:

```bash
bun run dev -- --interfaces
```

Use the IPv4 address assigned to the active Wi-Fi interface as
`--local-address`.
