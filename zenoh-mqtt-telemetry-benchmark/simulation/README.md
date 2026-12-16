# Simulation (planned)

The simulator of the patch-dock-server testbed will live here.

Status: **not implemented yet.** It is the first task of the experiment phase.

Planned scope:

- Synthetic multimodal telemetry at 50 messages per second (see `../proto/telemetry.proto`).
- Two links (patch to dock, dock to server) with one-way delay, jitter and packet loss.
- Retransmission, a FIFO relay queue on the dock, disconnection detection and reconnection for both middleware.
- Per-message logging of sequence number, send time and receive time, written to `../data/` as CSV.
- Fixed random seeds so that every run can be replayed.
