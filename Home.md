# GPSD to JavaScript relay

Welcome to the documentation of this project.

You can find resources that explain the usage and technical aspects of the program.

Do not hesitate to post [a new issue](https://github.com/EstevanTH/gpsd_javascript_relay/issues) if you wish something to be explained.

## Interface

The interface is not meant to support instant settings refresh. This means that a few settings will be reloaded immediately while others require the modified GPSD server or the HTTP server to be restarted (by pressing the *Start* button).

The program provides better CPU performance when it is minimized in tray. You can minimize it in tray with the close button or with the `--minimized` command-line argument.

For future development: the GUI configuration acts as a master. It cannot be modified by objects that it sets up.

## Known bugs

* **Proxy server:** On Windows, you shall not enable a proxy server in the *Internet Options* (even when configured to exclude *localhost* and *127.0.0.1*). Doing so prevents GPSD clients from starting.