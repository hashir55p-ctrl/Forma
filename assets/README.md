# Forma scenes

Add one `.forma` scene file per asset in this folder.

For example:
- `security-door.forma`
- `industrial-generator.forma`
- `maintenance-lift.forma`

Every pushed scene is evaluated by the GitHub Actions workflow. Successful outputs are uploaded as a downloadable `forma-assets` artifact containing GLB, PNG, and SVG files.

Use Forma's supported Forma-Pipe syntax. The build is strict and will stop on invalid geometry.
