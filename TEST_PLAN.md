# Proposed first AR placement test

This plan is for a future model build. No test results are recorded here.

## Start with a known size

Prepare a 10 cm cube with a distinct front face and an origin at the centre of its bottom face. Use a printed 10 cm square as a physical reference. Run the cube through the same export process as the intended asset.

1. Place the printed square on a textured, evenly lit table.
2. Start a fresh AR session. Place the cube over the square without using pinch gestures.
3. Compare the footprint from above. Then lower the camera to check whether the base meets the table.
4. Walk halfway around the table, return to the starting point and record any movement relative to the paper.
5. Repeat with the intended asset and a reference matching its expected footprint.

If both objects have the same scale error, check the export units. If only the production model floats, inspect its origin and any geometry below its visible base. If both objects drift, repeat under different lighting before changing the assets.

## Record one observation per run

| Field | What to record |
| --- | --- |
| Build | Filename and revision |
| Device | Model, OS and viewer |
| Size | Expected and observed width in cm |
| Placement | Gap or penetration at the surface |
| Tracking | Displacement after returning to the start |
| Evidence | Top and side screenshots without private surroundings |
