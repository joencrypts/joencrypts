![Shanjo J Benadict · Software Engineering, Cybersecurity and AI/ML](./header.svg)

I’m a software engineer in **Chennai, India**, working on **cybersecurity and applied machine learning**. I build AI tools that let people choose what leaves their devices.

[Email me](mailto:shanjocjb@gmail.com) · [Browse my merged pull requests](https://github.com/search?q=author%3Ajoencrypts+is%3Apr+is%3Amerged+-user%3Ajoencrypts&type=pullrequests)

## [Stark Vision](https://github.com/joencrypts/stark-vision) · AI for smart glasses

I built Stark Vision to let people read signs and translate menus through smart glasses. The live preview stays on your phone. You choose **one frame to send** and **which model receives it**.

The companion apps connect directly to your model provider. They store your API key in iOS Keychain or an encrypted profile protected by Android Keystore. You can also import a photo from your glasses into the web app.

[Web app](https://joencrypts.github.io/stark-vision/) · [Architecture](https://github.com/joencrypts/stark-vision/blob/main/ARCHITECTURE.md) · [Builds](https://github.com/joencrypts/stark-vision/releases/tag/v0.1.0-glasses-preview.1)

<sub>Development preview · Testing on physical Ray-Ban Meta glasses is still pending.</sub>

## Open source

**53 merged pull requests across 45 repositories** · January 2, 2027

| Project | What changed |
| :--- | :--- |
| **[GoFrame](https://github.com/gogf/gf/pull/5181)**<br><sub>★ 13,350</sub> | Added a warning when the HTTP server ignores `serverName`, without logging its value. |
| **[VueTorrent](https://github.com/VueTorrent/VueTorrent/pull/3179)**<br><sub>★ 7,107</sub> | Added a pin option that keeps torrent names visible while users scroll sideways. |
| **[Stylus](https://github.com/openstyles/stylus/pull/2323)**<br><sub>★ 7,105</sub> | Built a JSON editor for CodeMirror settings. Users can turn overrides off without losing them. |
| **[Faraday](https://github.com/lostisland/faraday/pull/1838)**<br><sub>★ 5,956</sub> | Documented parallel HTTP requests in Ruby with a shared queue and separate timeouts. |
| **[WPGraphQL](https://github.com/wp-graphql/wp-graphql/pull/4902)**<br><sub>★ 3,801</sub> | Added tests for two settings filters. The tests caught all six simulated regressions. |
| **[OpenTV](https://github.com/nexu-io/opentv/pull/1294)**<br><sub>★ 3,051</sub> | Reduced accidental clip overwrites from **32 to 0** across 48 simulated download failures. |

<details>
<summary>More merges in AI, numerical computing and developer tools</summary>

- **[multimodal.cpp](https://github.com/KittenML/multimodal.cpp/pull/1123)** · Added an endpoint that lets Open WebUI discover enabled speech models. It returned the correct 21 models from a 48-model test catalog.
- **[NetworKit](https://github.com/networkit/networkit/pull/1986)** · Made a conjugate gradient solver stop before dividing by zero, preserving its last valid result.
- **[exchange-core](https://github.com/exchange-core/exchange-core/pull/295)** · Indexed orders by market and ID so Java reports can distinguish orders that share an ID across markets.
- **[ttt](https://github.com/eugenioenko/ttt/pull/2325)** · Added a sidebar style picker to the terminal editor’s appearance menu and command palette.
- **[co-op](https://github.com/LeoBernazzoli/co-op/pull/768)** · Added a Node.js version check and cleaned up temporary files and processes when demo startup fails.

</details>

## Security and machine learning

**[Vehicle network simulation](https://github.com/joencrypts/VANET-Secure-Routing-Simulation)** · I built a Python simulation to study how vehicles verify incoming messages and detect changes in transit.

**[Student performance classification](https://github.com/joencrypts/Student-Performance-Prediction-Model)** · I excluded grades from the inputs and compared three scikit-learn classifiers. Their confusion matrices show which performance groups each model mixed up.
