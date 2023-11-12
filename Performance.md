### Performance

The response and performance checking was done on the example in profile mode with the maximum possible number of countries, names, and languages and with a very fast scrolling through the list of countries. Profiling was performed on 11.11.2023 in the Flutter stable channel (3.13.9) on physical, unmodified, mid-range devices:

* iPhone 12 (iOS 16.6.1)
* Motorola Moto G Pro (Android 12)
* In browser (no WASM), in Chrome (120.0.6099.5) on macOS (Ventura 13.4.1) on MacBook Pro (13-inch, M1, 2020).

> Performance on desktops was not documented, because it is quite obvious that these platforms have no problem with rendering a list with a single emoji and two lines of text per tile, even in debug mode.

The little bottleneck was a full-scale country picker (due to colored font renderings on the leading position), but even that passed the rendering limit of 16ms per frame. The average rendering time per frame was 12ms for the country picker (with the native state name in the subtitle) and 10ms for the simple picker (with only the translated state name) on Android device, and analogously 10ms and 8ms on iPhone, web succeeded with an average of 14ms and 16ms.

#### iOS
https://github.com/tsinis/sealed_world/assets/52065414/6a94d970-2219-43fd-8cc0-d37a508d2b9c


#### Android
https://github.com/tsinis/sealed_world/assets/52065414/ef17446f-afe1-489c-ba6d-9e2c16730d50

#### Web
[Trace-20231111T220857.json.zip](https://github.com/tsinis/sealed_world/files/13328868/Trace-20231111T220857.json.zip)

---

### References

[Flutter performance profiling](https://docs.flutter.dev/perf/ui-performance)