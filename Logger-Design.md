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

