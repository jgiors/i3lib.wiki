# Intro

The logger system is designed to provide a reasonably simple logging system.

# Design Requirements

1. Stream based (not printf-style).
1. Each log stream can be routed to multiple destinations (I believe some loggers call these "sinks").
1. Stream can be routed to debug window.
1. Log prints start with the file and line number, followed by a log level string.
1. Log lines automatically add terminator. It is acceptable for the terminator to be added at the start of the print, instead.
1. Support some logging levels, each of which can be custom-routed to different destinations.
1. Logging levels must be able to be turned on and off, though it is acceptable for this to be done one time at program initialization.
1. Accessible from libraries, not just the app.
1. Macro to completely remove debug logs that need to be eliminated from debug builds.

# Design Details

* `i3::core::MultiLogger` class which can reroute to multiple output streams.
  * The multiple streams are stored in a public internal `std::vector<std::ostream*>`.
  * Note that the stream function is templated (as it also is for the `Logger`, described next).
* `i3::core::Logger` which contains a `MultiLogger` (*not* derived from).
  * When this class receives a stream, it forwards to the `MultiLogger`:
    * Prepends a newline (except it skips the very first execution)
    * Prints filename plus line number.
    * Prints the log level.
    * Prints the item that was passed to it.
    * However, instead of returning `*this`, it returns a reference to the contained `MultiLogger`.
      * This trick detects the start of the line so that the filename and line number can be printed as expected (as well as taking care of newline).
* `i3::core::DebugLogger` stream which writes to the debug output window.
  * For Windows, this is accomplished by writing to a `std::ostringstream` then passing the result to `OutputDebugString)`.
* Create instances of `i3::core::Logger` for the various log levels:
  * `i3::core::Log` - The default informational logger (mid-level).
  * `i3::core::LogWarning` - Log a warning condition (mid-high level).
  * `i3::core::LogError` - Log an error condition (high-level).
  * `i3::core::LogDebug` - Log a debug-level message (lowest-level).
* Define a `DEBUG_ONLY()` macro which can be used to wrap logs that should be compiled out of release builds.
* The remainder of the features are handled by the app:
  * Attach streams to the log instances as your app requires.
    * Reminder: The `DebugLogger` is one of the streams that can be instantiated and will write to the debug output window.
  * To "disable" a stream, do not attach any streams to it.
  * For really intense "verbose" logging, create your own wrapper macro for the file that needs verbose logging, so it can be removed from normal builds.