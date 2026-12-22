PLANNER OID 0.2
Replace index.html, manifest.json, sw.js and icon.svg in the ROOT of your existing GitHub repository.
Keep the same GitHub Pages URL and do not delete the repository.
The app retains localStorage key planneroid-projects-v1, so existing local projects should remain. Export backups first as a precaution.

Changes:
- Isometric and Hierarchy tabs.
- Tap object/edge in isometric view to open object properties.
- Hierarchy edit opens full editor with name and shape type.
- Dimensions: box/slope width-depth-height; cylinder/cone radius-height; sphere radius only.
- XYZ position, XYZ rotation, subtraction-role checkbox.
- Origin marker (0,0,0).
- Per-edge segmentation and projected-triangle depth testing for hidden portions.
- Projection sheet retained as secondary view.

Limitations:
- Boolean subtraction is not implemented yet; subtraction is currently an object role flag.
- Curved objects are polygon mesh approximations.
- Internal-line classification is a first-pass rule requiring validation against your reference exercises.
- This is not yet a full CAD/CSG engine.
