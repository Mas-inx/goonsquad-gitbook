# Venue & Media

## Getting around

The Rotunda opens into the Palm Room and its stage. Use the Rotunda stairs for the first-floor lounges or the Descent for the underground rooms and cinema. The lift serves **Underground**, **Ground Floor**, **First Floor** and **Rooftop**.

Target **Use lift** at a landing to choose your destination. When `ox_target` is unavailable, stand at the doors and press the displayed number key for your destination.

## DJ permissions

Grant the following ACE to the administrator group or your existing DJ principal.

```cfg
add_ace group.admin palmroyale.dj allow
```

The legacy ACE `palmroyale.screens` is also accepted. The DJ can use the stage panel or these commands.

| Command | Action |
|---|---|
| `/clubplay <https-url>` | Play video with stage audio. |
| `/clubmusic <https-url>` | Play audio while the screens keep their club visuals. |
| `/clubvolume <0–100>` | Change the club volume. |
| `/clubstop` | Stop playback and restore the club visuals. |
| `/clubscreen <https-url>` or `/clubscreen off` | Legacy video and stop controls. |

Use an HTTPS link to an embeddable video, a supported direct media file or a compatible audio stream. When the server provides its public `web_baseUrl`, the resource uses its HTTPS player page for YouTube playback. Individual links remain subject to the host’s embedding and playback settings.

## Guest controls

Use the target at an individual screen to play a video, adjust that screen’s volume or turn it off. Use the target at a window to open or close its curtains. These interactions need `ox_target` and players must stand near the screen or window they are controlling.

The CCTV display cycles through bundled views. Club audio and room TV audio fade with distance.
