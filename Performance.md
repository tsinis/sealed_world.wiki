### Performance

The response and performance checking were done on the example in profile mode with the maximum possible number of countries, names, and languages and with a very fast scrolling through the list of countries. Profiling was performed on 14.04.2023 in the Flutter version 3.22.0-10.0.pre.13 on physical, unmodified, mid-range devices:

* iPhone 12 (iOS 17.4.1)
* Motorola Moto G Pro (Android 12)
* In browser (no WASM), in Chrome (123.0.6312.122) on macOS (Sonoma 14.4.1) on MacBook Pro (14-inch, M3 Max).

> Performance on desktops was not documented, because it is quite obvious that these platforms have no problem with rendering a list with a single emoji and two lines of text per tile, even in debug mode.

The little bottleneck was a full-scale country picker (due to colored font renderings on the leading position), but even that passed the rendering limit of 12ms per frame. The average rendering time per frame was 7-12ms for the country picker (with the native state name in the subtitle) and 10ms for the simple picker (with only the translated state name) on Android devices, and analogously 3ms and 2ms on iPhone, web succeeded with an average of 11ms and 12ms.

#### iOS
https://github.com/tsinis/sealed_world/assets/52065414/84d1d5b2-23d3-48de-b260-734abad78172

#### Android
https://github.com/tsinis/sealed_world/assets/52065414/d440ddf2-546f-4a9e-8192-b0b8d437878f

#### Web
[Trace-20240414T203603.json](https://github.com/tsinis/sealed_world/files/14971736/Trace-20240414T203603.json)

---

### References

[Flutter performance profiling](https://docs.flutter.dev/perf/ui-performance)