# Taj Estraha — 3D Tour

A small web page that lets a customer walk around the Taj Estraha 3D model
in the browser: drag to look, pinch/scroll to zoom, double-tap a spot to
go there, plus Aerial / Entrance / Inside / Top preset views (Arabic + English).

## How it is set up (big file NOT in this repo)

- **This repo** holds only `index.html` (a few KB).
- **The model** (`taj_estraha.glb`, exported from the Blender file) lives on
  **Google Drive**, shared as *"Anyone with the link → Viewer"*.
- The page loads the model from Drive using the file ID set in
  `DRIVE_FILE_ID` at the top of the script in `index.html`.

## Publish on GitHub Pages

1. Create a **public** repository (e.g. `taj-3d-viewer`) and upload `index.html`.
2. Repo → **Settings → Pages** → Source: *Deploy from a branch* → `main` / `/ (root)` → Save.
3. After a minute the page is live at
   `https://<your-username>.github.io/taj-3d-viewer/`
   Send that link to the customer — nothing to install.

## Update the model later

1. Export a new `.glb` from Blender (File → Export → glTF 2.0, format: glTF Binary).
2. On Google Drive, right-click the old `taj_estraha.glb` → **Manage versions →
   Upload new version**. The file ID stays the same, so the page needs no change.
3. Keep the sharing as *"Anyone with the link → Viewer"* or the page cannot load it.

## Notes

- Anyone who has the page link can view the model, and a technical person
  could download the `.glb`. Do not put the original `.blend` on the page.
- Google Drive is fine for showing customers, but it has download quotas;
  if the link ever gets heavy traffic, move the `.glb` to a file host/CDN
  and change `DRIVE_FILE_ID` handling to that URL.
