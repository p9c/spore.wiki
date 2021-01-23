# Specification

In fact, we will skip the plugin building shennanigans, since it's only useful on one platform. Also, why not have everything build from source?

## CLI launcher

First step is to create a CLI launcher that creates an OS specific build environment (ie downloads and unpacks the Go distribution), sets relevant environment for such, and can then build, and afterwards, run the binaries.

For this, we need a map of where the data will be stored, the locations to cache fetched packages, and a folder where the binaries are cached.

This will then lead to an app that you call, specifying a command's URL (package location) and then space separated parameters. There also therefore needs to be optional specification of branch and commit.

Further, a standard format for parameters, basically key/value strings. Typing will be handled by the helpers in the runtime.

The baseline functionality for an application is the logging output interface and the ability to request shutdown. To enable extensibility, a further freeform string field is available, and from this the rest of the functionality is implemented.

The 'logging interface' really stands in the same place as the concept of the stderr pipe, which prints information not meant to be read by users but by programmers. It outputs to there also, as stdin and stdout are monopolised by the interprocess communication pipes.

This about sums up the first base, tty-only part of the implementation.