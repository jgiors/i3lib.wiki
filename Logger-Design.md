# Intro

The logger system is designed to provide a reasonably simple logging system.

# Design Requirements

1. Stream based (not printf-style).
1. Each log stream can be routed to multiple destinations (some loggers call these "sinks").
1. Stream can be routed to debug window.
1. Log prints start with the file and line number, followed by a log level string, except the default informational level, which does not prefix a log level string. Notably, log lines are not timestamped -- if your app needs time information, consider logging a timestamp periodically, which may be enough for your situation.
1. Log lines automatically add new line (but do not flush). It is acceptable for the terminator to be added at the start of the print, instead.
1. Support some logging levels, each of which can be custom-routed to different destinations.
1. Logging levels can be turned on and off, though it is acceptable for this to be done one time at program initialization.
1. Accessible from libraries, not just the app.
1. Macro to completely remove debug logs that need to be eliminated from debug builds.

# Design Details

* `i3::core::Logger` class which encapsulates all logger features.
* `i3::core::Logger::StreamGroup` class which reroutes to multiple output streams.
  * The multiple streams are stored in a public internal `std::vector<std::ostream*>`.
  * Note that the stream function is templated (as it also is for the `Logger`, described next).
* `i3::core::Logger` which contains a `StreamGroup` (*not* derived from).
  * When this class receives a stream, it forwards to the `StreamGroup`:
    * Prepends a newline.
    * Prints filename plus line number.
    * Prints the log level.
    * Prints the item that was passed to it.
    * However, instead of returning `*this`, it returns a reference to the contained `StreamGroup`.
      * This trick detects the start of the line so that the filename and line number can be printed as expected (as well as taking care of newline).
* `i3::core::DebugLogger` stream which writes to the debug output window.
  * For Windows, this is accomplished by writing to a `std::ostringstream` then passing the result to `OutputDebugString)`.
* Create instances of `i3::core::Logger` for the various log levels:
  * `i3::core::Log_instance` - The default informational logger (mid-level).
  * `i3::core::LogWarn_instance` - Log a warning condition (mid-high level).
  * `i3::core::LogErr_instance` - Log an error condition (high-level).
  * `i3::core::LogDebug_instance` - Log a debug-level message (lowest-level).
* Define macros for each log level, which can be turned off:
  * `i3log`
  * `i3logWarn`
  * `i3logErr`
  * `i3logDebug`
* The remainder of the features are handled by the app:
  * Attach streams to the log instances as your app requires.
    * Reminder: `i3logDebug` is a streams that can be instantiated and will write to the debug output window.
  * To "disable" a stream, do not attach any streams to it.
  * For really intense "verbose" logging, create your own wrapper macro for the file that needs verbose logging, so it can be removed from normal builds.