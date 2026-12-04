# VoxelSynth Devpost submission

Live demo: [https://aariv.xyz/voxelsynth/](https://aariv.xyz/voxelsynth/)
Demo video: [https://youtu.be/RIDOEoOnkcU](https://youtu.be/RIDOEoOnkcU)

## Inspiration

A design tool should help someone understand the object they are making, not only show a finished render. Missing walls, closed bores, disconnected surfaces and export failures are difficult to see in a polished picture. VoxelSynth puts the cells, layers, topology and manufacturing evidence in one local workspace.

## What it does

VoxelSynth is a browser CAD studio for voxel and signed-distance models. It includes five editable parts: a desk organizer, card vault, cable comb, board fixture and blended SDF sensor dock. Sculpture mode adds four algorithmic pieces on the same editable lattice.

Users can apply box, cylinder and sphere booleans, mirror or shell geometry, inspect X, Y or Z slices, audit printability and export STL, OBJ, PLY, OpenSCAD, glTF, MagicaVoxel VOX and project JSON. A manufacturing lab compares six build orientations, profiles layers, estimates material use and produces SHA-256 stamped briefs that can be verified or tamper-tested.

## How we built it

The project uses dependency-free HTML, CSS, JavaScript and Canvas. Occupancy is stored in a flat `Uint8Array`, primitives sample physical cell centers and signed-distance fields compose with explicit boolean operations.

Surface extraction culls internal faces and merges coplanar regions. The topology checker counts directed edge incidences, inspects vertex-link cycles, separates surface components and computes Euler characteristic, genus, area and volume. Independent readers reparse manufacturing files before download. The manufacturing lab serializes one canonical payload so the page, JSON, CSV and Markdown briefs share one digest.

## Challenges

A mesh can pass a simple edge-pairing check and still fail as a manifold. Edge contacts, point contacts, separate components and closed cavities all needed explicit treatment. Component-aware Euler analysis and vertex-link validation made the certificate stronger.

Export correctness also required more than writing plausible files. Precision loss, collapsed binary facets, loose OpenSCAD structure and malformed project input all had to be detected. The interface needed the same care: clipping, DPI scaling, slice state, keyboard editing, clipboard denial and failed imports now have strict behavior.

## Accomplishments

- Five complete one-click parts and four editable mathematical sculptures.
- Counted edge, winding, vertex-link, component, genus, area and volume diagnostics.
- Six build orientations compared with deterministic support, mass, time and layer-profile estimates.
- Share links restore the part and laboratory settings through a strict `#vs=` codec.
- The documented verification run reports 569 tests passed, 0 failed and 0 skipped across five suites.
- The app runs locally with no runtime dependencies, accounts, uploads or build step.

## What we learned

Small geometric edge cases determine whether a file is manufacturable. Counting incidences and checking local vertex neighborhoods exposed failures that a simpler watertight flag would miss. The project also showed that verification has to be part of the user workflow, not only a development artifact.

## What's next

Next steps are pitch-aware fixture dimensions, direct SDF parameters in the workspace, conservative mesh simplification with the same topology checks and measured interoperability fixtures from external CAD tools. The current validation readers and recoverable edit pipeline provide a concrete base for that work.
