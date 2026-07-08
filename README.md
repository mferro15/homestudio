# HomeStudio — free home design & renovation planner

One file. No accounts, no subscriptions, no installs. Everything runs in your browser and your data stays on your device.

## Your app is live

**→ https://mferro15.github.io/homestudio/ ←**

Open that link on your phone and use **Share → Add to Home Screen** — it then behaves like an app, with camera, GPS, and voice input.

To update the app later: replace `index.html` in this repository (Add file → Upload files) — the site refreshes automatically in about a minute.

> Your projects are stored in the browser you use, per device. Use **⚙ → Export project** to back up or move a project between phone and laptop (it packs plans, photos, and renders into one `.homestudio` file you re-import on the other device).

## Trying it on your two projects

**Vineyard house (exterior — fence, deck, patio):**
1. **Map tab** → tap 📡 to use your current location (or type the address and 🔎).
2. Zoom in close on satellite view, then tap **🛰→📐**. Your yard is captured as a site plan that's **automatically to scale** (it uses the map's known ground resolution).
3. On the **Plan tab**, drop 📍 pins on the yard, deck, patio. Attach photos of each area (📷 straight from the phone camera).
4. Draw the proposed fence line with the Wall tool — real lengths appear as you drag, so you'll know exactly how many feet of fencing to price.

**Friend's bathroom (from MagicPlan):**
1. In MagicPlan, export the plan as **PDF or JPG** (both are on the free tier).
2. Plan tab → **📄 Import plan** → pick the file.
3. Tap **🎯 Calibrate**, drag along a wall with a known dimension (MagicPlan prints them on the plan), type the real length. The plan is now true to scale.
4. Trace the walls, pin the vanity/tub/toilet areas, attach photos and the walkthrough video, and add renovation options to each pin.

## What each tab does

- **Plan** — draw walls/rooms with live dimensions, import existing plans (image or PDF) and calibrate them, drop pins, add dimension lines and labels, export as PNG — or **📋 Contractor PDF**: a proper drawing set (floor plan at a standard architectural scale with a title block, plus dimensioned N/S/E/W elevations) you can hand to a contractor.
- **3D** — your plan extruded to walls (set wall height), orbit/pinch to explore, plus flat **N/S/E/W elevations** and top view. 📷 saves any view to Photos. **📦 Import scan** brings in walk-through scans (GLB/GLTF/OBJ) from MagicPlan, Scaniverse, Polycam, or 3D Scanner App — they appear to scale next to your plan.
- **Map** — address search (OpenStreetMap), current location, satellite imagery (Esri), and one-tap capture of a **to-scale site plan**.
- **Photos** — camera capture and uploads (photos + videos). Open any photo, set one reference length (a door is 80" tall), then measure anything else in the shot.
- **Ideas** — describe a renovation by typing or **talking (🎤)**, pick a style, and generate realistic AI renderings (free, no signup — pollinations.ai/FLUX). Mention materials from your photos ("weathered cedar shingles", "white subway tile") so options match the existing house. Save the keepers and attach them to pins.
- **Products** — search retailers for finishes/fixtures, save products with real dimensions, and drop a **to-scale footprint** on your plan (it shows in 3D too) to check fit.

## Honest limitations (and the free workarounds)

- **Walk-through scanning lives in a scanner app, not the browser.** Apple locks LiDAR/AR room scanning to native apps, so the free workflow is: scan by walking through with **Scaniverse** (free, unlimited exports) or MagicPlan / 3D Scanner App / Polycam → export **GLB** → import into HomeStudio's 3D tab. Your scan shows up at true scale alongside your drawn plan.
- **Camera scanning isn't LiDAR.** A browser can't do MagicPlan/Polycam-style 3D room scanning. The free workflow: photo measuring (reference-length method, surprisingly accurate) + tracing imported plans + the auto-scaled satellite capture for exteriors. For full 3D scans, keep using MagicPlan's free tier and import the exports here.
- **AI renderings are concepts, not construction documents.** They're for visualizing options and making decisions, not for contractors' dimensions — that's what your calibrated plan is for.
- **Videos** are stored for reference/playback (60 MB max each). Open-source photogrammetry (COLMAP/Meshroom) can turn videos into 3D models but needs a beefy computer — ask Claude to set that up if you want to go deeper.
- Product search opens retailer sites in a new tab (their sites block embedding); copy the name + dimensions back in.

## Free services this relies on

OpenStreetMap tiles + Nominatim geocoding, Esri World Imagery (satellite), pollinations.ai (AI images), cdnjs (Leaflet, Three.js, PDF.js libraries). No keys, no accounts. Plan editing, measuring, 3D, photos all work offline once loaded.
