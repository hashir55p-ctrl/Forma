# Forma

This repository is also configured as a cloud build workspace for Forma scenes.

## Cloud asset build

1. Put Forma scene files (`.forma`) in the `assets/` folder.
2. Commit and push the changes to `main`, or open **Actions → Build Forma assets → Run workflow**.
3. When the workflow completes, open its run and download the `forma-assets` artifact.
4. Each scene is built into a GLB model, PNG preview, and SVG drawing under `build/<scene-name>/`.

The workflow uses GitHub Actions and Node.js 20. It does not require Forma to be installed on your iPad.

### Important

- The workflow runs a strict Forma evaluation. Invalid or non-manifold scenes fail the build.
- The build artifact is temporary and retained by GitHub Actions for 14 days.
- This is a cloud build bridge, not a live ChatGPT MCP connection.
- The first workflow run will fail until at least one valid `.forma` scene exists under `assets/`.

## Local Forma package notes

```sh
npm pack forma-3d
tar -xzf forma-3d-*.tgz
git add package
git commit -m "Add forma-3d"
git push
```
