# MediaGate

**Give an agent a way to look again.**

MediaGate lets a client search a recording or live session, inspect a bounded interval, and return to the same evidence later. A three-hour broadcast can stay on the source machine while the model receives six frames from a corner, two seconds of audio, or just the timestamps worth investigating.

**Status — Architecture draft v0.1.** This repository contains a proposed contract. There is no runnable server yet.

- [Architecture and ownership](docs/architecture.md)
- [MCP surface and worked example](docs/architecture.md#mcp-contract)
- [Standalone and LegiVellum deployment](docs/architecture.md#deployment-profiles)
- [Proposed MCP tool catalog with input schemas](contracts/mediagate.tools.v0.1.json)

## One question, two clocks

A viewer asks *“Did you see that?”* at playback time 01:17:42.600. The player keeps going. The client records the playhead when the viewer asks. Even if the agent responds eight seconds later, it can still inspect the two seconds ending at 01:17:42.600.

That observation carries the source version, actual sample times, transformations and any gaps. Another agent can request a wider view, examine adjacent frames, or tell the viewer exactly which evidence has expired.

## Integration

Run the proposed MCP service on its own with local sources and storage, or deploy it as a specialized [LegiVellum](https://github.com/PStryder/LegiVellum) worker. Both profiles share the same media operations and evidence references. The governed profile adds admission, custody and artifact publication.

[Apache License 2.0](LICENSE)
