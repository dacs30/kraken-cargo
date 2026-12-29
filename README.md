# Kraken Cargo

An online word-signal party game for two crews. It is one static page, `index.html`, with no server and no build step.

Players sync through two public MQTT relays (EMQX and HiveMQ). Messages are encrypted with a key made from the room code. To use other relays, edit `RELAYS` in `index.html`.

The full board is sent to every player's browser and hidden on screen for non-captains, so it is built for friends, not for strangers.
