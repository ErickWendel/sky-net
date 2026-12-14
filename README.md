# sky.net

Live aircraft on a 3D globe, as a face for [omalauncher](https://github.com/SimonSchubert/omalauncher).

Zoom from the whole planet down to your city and tilt toward the horizon. Planes fly at their altitude with trails, over real shores, highways, cities and airports. Tap a plane for its route and flight data, or search for a flight by its number and follow it.

- **Works offline.** Planes already downloaded keep flying to their destinations (their known route, or the likeliest airport ahead), and the maps are cut into tiles once and kept on the phone. Without a connection the globe still opens, with every saved plane where it should be by now.
- **Light on battery.** It only draws while its page is on screen, and nothing runs in the background. Downloads are small and spaced out: the whole world once every 15 minutes, a close-up area once a minute.

<p>
  <img src="screenshot.jpg" width="300" alt="sky.net on a phone: planes around Toronto, with JetBlue 388 from Los Angeles to Boston selected">
  <img src="faces/erickwendel/sky-net/preview.png" width="300" alt="sky.net preview: planes around Toronto, with the lock button at the bottom">
</p>

The face follows the Omarchy theme: `faces/erickwendel/sky-net/previews/` has it in all 23.

## Install

Copy `faces/erickwendel/sky-net/face.owl` to `~/.config/omalauncher/widgets/sky-3d.owl` on the phone. It needs `curl` and `jq` (`pacman -S curl jq`).

The layout follows the [omarchy-widgets](https://github.com/SimonSchubert/omarchy-widgets) store (`faces/<github-username>/<name>/face.owl`), so it can be sent there as a pull request as it is.

## Data

- Aircraft: [OpenSky Network](https://opensky-network.org), [adsb.lol](https://adsb.lol)
- Routes and aircraft: [adsbdb.com](https://www.adsbdb.com)
- Maps: [Natural Earth](https://www.naturalearthdata.com)
- World coastlines and globe style: weather net by boogercheeseonrye (MIT)

## License

MIT, see [LICENSE](LICENSE).
