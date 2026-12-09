# VideoSpace

VideoSpace is a standalone, browser-based tool for arranging and playing multiple videos in a shared visual space. It is designed for live audiovisual composition, experimentation and installations.

## Getting started

Download [index.html](index.html) and open it in a modern desktop browser on Windows, macOS or Linux. No installation, server, build process or external dependencies are required. Drag and drop one or more local video files onto the canvas.

Videos are processed locally in your browser. Supported video and audio codecs depend on the browser and operating system.

## Keyboard and mouse controls

| Action | Control |
| --- | --- |
| Add videos | Drag and drop / A |
| Select / move | Click / drag |
| Rotate | Shift + drag / Q or E |
| Zoom | Mouse wheel / + or - |
| Fine positioning | Alt + arrow keys (Shift: 10 px) |
| Seek backward / forward | Left / Right (1 s; Shift: 10 s) |
| Beginning / end | Home / End |
| Play / pause | Space (Shift: all videos) |
| Volume | Up / Down (5% increments) |
| Opacity (alpha) | Shift + Up / Down (5% increments) |
| Toggle audio | M |
| Toggle looping | L |
| Reverse playback / return to forward | B |
| Mirror (ping-pong) playback / return to forward | P |
| Set loop in / out | J / K |
| Reset loop | X |
| Move layer backward / forward | [ / ] or Page Down / Page Up (Shift: send to back / bring to front) |
| Cycle through layers | Tab / Shift + Tab |
| Remove selected video | Delete |
| Reset transformation | R |
| Save session | S |
| Open session | O |
| Toggle fullscreen | F |
| Exit fullscreen | Esc |
| Toggle interface | U |
| Toggle mouse cursor | I |
| Settings | C |
| Help | H |

Most controls apply to the selected video. Volume and opacity can also be adjusted using the bottom interface. Videos start with looping and audio enabled; browsers may require a click or Space before playback with sound is allowed.

## Sessions

Press S to download a JSON session and O to restore it. Sessions store file references, layer order, position, dimensions, scale, rotation, playback position and state, volume, mute state, opacity, playback rate, loop points, playback mode and direction. Video files are not embedded in the JSON.

When restoring a session, you may need to select the original video files or their containing folder to grant the browser access.

## Custom loops

Pause or seek to the desired start and press J. Seek to the desired end and press K. The end must be later than the start. Press L to enable or disable looping without losing the markers, or X to restore full-length looping. Loop timing is subject to browser decoding and seeking precision.

## Playback modes

Use B to switch the selected video between forward and reverse playback. Use P to switch between forward and Mirror (ping-pong) playback, alternating forward and backward at the loop boundaries. With looping disabled, reverse stops at the beginning and Mirror stops after one forward-and-back pass. The Reverse and Mirror buttons in the bottom controls also select these modes. Each video has its own mode.

Forward playback uses the native media element and retains audio. Reverse playback uses timed seeks (up to 30 updates per second), so the backward leg is silent and may be less smooth or more CPU-intensive, depending on the video encoding and browser. Modes are saved in sessions; older sessions default to forward playback.

## Configuration

Press C to change settings or import/export a configuration file. Example:

```json
{
  "width": 1920,
  "height": 1080,
  "fixedCanvas": true,
  "fullscreen": true,
  "background": "#000000",
  "defaultSession": "session.json"
}
```

A fixed canvas is scaled to fit the browser viewport. To load a configuration and default session together, use the project-folder option in the settings dialog. Place config.json, the session JSON and the media files in the project folder. Browser security restrictions prevent automatic access to adjacent local files and require user interaction for fullscreen.

## Hosting

The application can be hosted on any static web server, including GitHub Pages. Publish the main branch from the repository root in Settings > Pages. No GitHub Actions build is needed for branch-based deployment.

## Technology

Plain HTML, CSS and JavaScript with native HTML5 video elements and CSS transformations. No frameworks or runtime dependencies.

## Status

Experimental software. Codec support, playback performance and precise loop timing vary across browsers and hardware.
