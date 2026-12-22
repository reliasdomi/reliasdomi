<img src="assets/banner.jpg" alt="Rubén Elías. Irrigation, drones and field software. Background: a mango orchard next to an irrigation canal, photographed from a drone.">

I study Irrigation Engineering at **Universidad Autónoma Chapingo**, Mexico, and I build software for farms: apps that keep working without signal, and tools that turn drone flights into maps.

[Portfolio](https://reliasdomi.com) · [RanchUP](https://ranchup.tech) · [relias@reliasdomi.com](mailto:relias@reliasdomi.com) · [Leer en español](README.es.md)

## From flight to map

<img src="assets/flight-to-canopy.webp" alt="Three views: a mango orchard from the air, tree canopies outlined by the detector, and a canopy height map from LiDAR.">

A tree count to support irrigation design in mango orchards: about **52,500 trees** (90% CI 51,700–53,000) and 150 blocks mapped over 285 ha. Each tree gets a position and a canopy outline. The code is private; the course below covers related techniques.

## Open source

| Project | What it does | Built with |
| :-- | :-- | :-- |
| [**drones-ia-agro-es**](https://github.com/reliasdomi/drones-ia-agro-es) | Hands-on course in Spanish on drones and AI for precision agriculture. The notebooks come already executed, using public data. | Python, YOLO, QGIS |
| [**RCSimBridge**](https://github.com/reliasdomi/RCSimBridge) | Turns a DJI RC-N1 remote into a joystick for FPV simulators on macOS. Early stage: no signed download yet. | Swift, CoreHID |
| [**garmin-mcp**](https://github.com/reliasdomi/garmin-mcp) | Local MCP server that lets Claude query your Garmin Connect data from a SQLite file on your machine. | Python, MCP |
| [**riego-calc**](https://github.com/reliasdomi/riego-calc) | Crop water calculator for Mexico using FAO-56 Penman-Monteith. [Try it](https://reliasdomi.com/riego-calc/). Archived. | JavaScript |

## Products

- **[RanchUP](https://ranchup.tech)**: farm management that works offline, covering field work, inventory, weather and costs per crop cycle. On the App Store for iPhone in Mexico; Android is in closed testing. Flutter, PowerSync, Supabase.
- **Vega**: the assistant inside RanchUP. It answers from the farm's own records and asks for confirmation before saving anything. Python.
- **Nova**: draw your field, choose the dose and request drone spraying. iOS and Android, private repo.

## Also online

- [3D point cloud](https://reliasdomi.com/nube-puntos-CARmorelia/) and [tree inventory](https://reliasdomi.com/CARmorelia-arboles-georreferenciados/) from a total station and differential GPS survey.
- [FX Lab](https://reliasdomi.com/casio-fx991ex/), a statistics guide for the Casio fx-991EX (in Spanish).
