# Intro

The logger system is designed to provide a reasonably simple logging system.

# Design Requirements

1. Stream based (not printf-style).
1. Each log stream can be routed to multiple destinations (I believe some loggers call these "sinks").
1. Stream can be routed to debug window.
1. Log prints start with the file and line number.
1. Log lines automatically add terminator. It is acceptable for the terminator to be added at the start of the print, instead.
1. Support some logging levels, each of which can be custom-routed to different destinations.
1. Logging levels must be able to be turned on and off, though it is acceptable for this to be done one time at program initialization.
1. Accessible from libraries, not just the app.

# Design Details

* `i3::core::MultiLogger` class which can reroute to multiple output streams.
  * The multiple streams are stored in a public internal `std::vector<std::ostream*>`.
* `i3::core::Logger` which contains a `MultiLogger` (*not* derived from).
  * When this class receives a stream, it first prepends a carriage return (except maybe not the very first time), the filename plus line number. It forwards those to the `MultiLogger` as well as the received stream. However, instead of returning `*this`, it returns a reference to the contained `MultiLogger`.
    * This trick detects the start of the line so that the filename and line number can be printed only at the start, as expected.
* `i3::core::DebugLogger` stream which 
