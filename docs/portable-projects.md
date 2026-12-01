# Portable current workspace snapshots

Fuse Bead Studio `1.0.9` implements the optional Workshop project snapshot protocol from SDK PR #3. Its SDK dependency is pinned to the reviewed source commit.

On a host project save, the module captures its live upload, calibration or editor state, including source bytes, working raster, crop and calibration draft, editor history, selected cell and tool, and the active colour library. This works before the next autosave. The existing autosave and recipe handoff remain separate owners.

Restore prepares and validates a detached workspace using the bead domain validators and undo/redo reducer. Commit cancels obsolete processing requests, adopts the workspace in React, then acknowledges the host. Modules advertise `projectSnapshots: { protocol: 1, schemas: ["bead-workspace/v1"] }`; hosts without the optional protocol can still run the normal module.

The snapshot tests cover capture before autosave and prepare, commit and recapture through the SDK MessagePort.
