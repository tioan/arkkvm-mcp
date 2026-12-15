# Changelog

## v0.2.0 – 2026-12-15

Connection fixes for more ArkKVM firmware setups, a password file option and a clean exit.

- Connects without ICE servers.
- Answers the device's SCTP INIT to open the RPC channel.
- Accepts the `authTokenHttp` session cookie.
- Reads the password from the file named by `ARKKVM_PASSWORD_FILE`.
- Exits cleanly on Ctrl+C and shows a hint when started in a terminal.
- Dependency updates for security fixes (pillow, certifi, dnspython, opentelemetry-api).

## v0.1.0 – 2026-10-16

First release: an MCP server for ArkKVM.

- Controls a computer through an ArkKVM IP-KVM: HDMI screenshots, USB keyboard and mouse, ATX power buttons, Wake-on-LAN and virtual media.
