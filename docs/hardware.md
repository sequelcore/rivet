# Hardware Setup

Rivet's verified camera target is the Canon EOS Rebel T100 / EOS 4000D.

## Camera State

Use this camera state for Live View capture:

1. Shooting mode: `P`.
2. Live View shooting: enabled.
3. Wi-Fi function: smartphone connection.
4. Connection method: Canon Easy Connection.
5. Camera screen: waiting for the Canon smartphone application.

The camera creates an `EOST100 -*_Canon0A` Wi-Fi network. Connect Windows to
that SSID from the Windows Wi-Fi panel.

## Network Values

Canon Easy Connection normally assigns:

```text
Camera IPv4: 192.168.1.2
PTP/IP port: 15740
```

Find the PC Wi-Fi IPv4 address with:

```bash
bun run dev -- --interfaces
```

Pass the Wi-Fi IPv4 address through `--local-address`:

```bat
scripts\run-bridge.cmd --camera-ip 192.168.1.2 --local-address <pc-wifi-ip>
```

## Keep Internet Access on a Second Adapter

The camera network has no internet access. To keep internet access while Rivet
runs, give the PC a second network path and use Wi-Fi only for the camera:

- Wired Ethernet to the home router.
- A second Wi-Fi adapter, such as a USB adapter.
- USB tethering from a phone.

Windows does not automatically join a Wi-Fi network while Ethernet is
connected. Select the Canon SSID manually from the Windows Wi-Fi panel. The
Wi-Fi connection then stays up beside Ethernet, and internet traffic continues
to use the adapter that has a working gateway.

The home network can use the same `192.168.1.x` range as the camera network.
`--local-address` binds Rivet's sockets to the Wi-Fi address, so camera traffic
leaves through the Wi-Fi adapter. This setup is verified with the home router
on `192.168.1.0/24` over Ethernet and the camera on `192.168.1.0/24` over Wi-Fi.

To confirm that the camera is reachable through Wi-Fi before streaming, run:

```bash
bun run dev -- --camera-ip 192.168.1.2 --local-address <pc-wifi-ip> --probe-only
```

The probe prints `"reachable": true` when the camera accepts the connection.

## Pairing Prompt

The camera prompts for confirmation when a new smartphone connection profile is
registered. Press **OK** on the camera. If nobody confirms, the camera closes
its Wi-Fi network and Windows disconnects. Saved connection profiles reconnect
without showing the confirmation prompt.

## Camera Screen During Streaming

The camera screen turns black and the camera beeps when Live View starts. Live
View frames go to Rivet instead of the camera screen. This behavior is
expected.

## OBS Target

Use this URL as an OBS Browser Source:

```text
http://127.0.0.1:8787/live.mjpg
```

Open the dashboard during setup:

```text
http://127.0.0.1:8787/
```
