# sky.net

Live aircraft on a 3D globe, as a face for [omalauncher](https://github.com/SimonSchubert/omalauncher).

Zoom from the whole planet down to your city and tilt toward the horizon. Planes fly at their altitude with trails, over real shores, highways, cities and airports. Tap a plane for its route and flight data.

![preview](faces/erickwendel/sky-net/preview.png)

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
