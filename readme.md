# TriGISTools (TriOpenWebMaps)

**TriGISTools** is a productivity Add-in for **ArcGIS Pro** that unifies Web Maps navigation, multiple basemaps (including Custom URLs), Geocoding, spatial data conversion, geotagged photo & 360° panorama documentation, and a comprehensive **Data Reviewer QC & Spatial Analytics** suite directly inside the ArcGIS Pro ribbon.

---

## ✨ Key Features

### 1. Jump To Open Web Maps
* **Street View (Embedded):** Click and drag on the Map Canvas to set the camera heading and open Google Street View directly inside an ArcGIS Pro dockpane.
* **External Web Maps:** Quickly jump to the active map location in **Google Maps**, **Bhumi ATR/BPN**, **Bing Maps**, **HERE WeGo**, and **OpenStreetMap (OSM)**.
* **Zoom Coordinate:** Navigate directly to coordinates with support for **DD, DDM, DMS, and UTM** formats.

### 2. Add Base Map
* **Google:** Google Maps, Satellite, Hybrid, Terrain, Traffic, Labels, and Street View Coverage.
* **Bing:** Bing Maps and Bing Virtual Earth Imagery.
* **Custom Basemap URL:** Add and save your own basemap URLs (XYZ Tiles `{z}/{x}/{y}`, ArcGIS REST MapServer/VectorTile, WMS/WMTS).

### 3. Geocoding & Routing
* **Click Geocode (Reverse Geocoding):** Click a point on the map to retrieve address information from OSM, Google Maps, HERE, Bing, Mapbox, and more.
* **Place Search (Forward Geocoding):** Search for places, buildings, POIs, or addresses to navigate and drop a location pin.
* **Batch & API:** Batch-populate address fields in a point feature class and manage provider API keys.
* **Quick Route:** Calculate and draw road routes between points (driving, motorcycle, cycling, and walking).

### 4. Data Tools & Data Reviewer QC
* **Export Table:** Export attribute layers or standalone tables to Excel (`.xlsx`) or CSV (`.csv`) with optional field aliases as column headers.
* **Table to Point:** Convert Excel, CSV, or `.gdb` tables into a point layer (DD, DDM, DMS, UTM).
* **Convert Feature:** Two-way conversion between ArcGIS Features, Shapefile (`.shp`), KML/KMZ, GeoJSON, GeoPackage (`.gpkg`), GPX, and MapInfo (`.tab`).
* **Data Reviewer (Categorized Dropdown):**
  * **Database Checks:** *Attribute & Shape Comparison* and *Attribute Integrity Check* (NULL/placeholder checks, compound AND/OR rules, Batch JSON Profiles).
  * **Polygon Checks:** *Polygon Geometry Checks* (Sliver, Cutbacks, True Hole) and *Cross-Layer & Polygon Topology* (Overlaps, reference boundary containment, Point-in-Polygon).
  * **Polyline Checks:** *Polyline Geometry Checks* (Orphan & Cutbacks).
  * **Spatial Analytics:** *Spatial Analytics & Parcel Reconciliation* (polygon change detection: *Unchanged, Attr_Changed, Geom_Modified, Split, Merge, Restructured, New, Deleted*, plus *Largest Overlap Spatial Join*).
* **Error Inspector:** Interactive panel to review, zoom/flash, and update QC finding statuses (`Open`, `Fixed`, `Exception`).

### 5. Photos & 360°
* **Photo to Point:** Import a folder of geotagged photos (JPG/JPEG/TIFF) into a point layer with optional attachments and camera direction symbology (EXIF Bearing).
* **Photo Viewer:** Preview photo attachments, compass heading, and capture timestamp directly inside a dockpane.
* **Export KMZ + Photos:** Export a layer with active symbology, labels, and compressed photo attachments into a single lightweight `.kmz` field package.
* **Import 360° Photos & 360° Viewer:** Import and view offline 360° panorama photos with camera direction synchronized to the Map Canvas.

---

## 💻 System Requirements
* **ArcGIS Pro** 3.x (tested on `3.7.1901`)
* **Operating System:** Windows 10 / 11 (64-bit)
* **Microsoft Edge WebView2 Runtime** (required for Embedded Street View)

---

## 📥 Installation & Updates
1. Open the **[Releases](https://github.com/USERNAME/TriGISTools-Releases/releases)** page on this repository.
2. Download the latest **`TriOpenWebMaps.esriAddinX`** file.
3. Close **ArcGIS Pro** if it is currently running.
4. Double-click `TriOpenWebMaps.esriAddinX`, then click **Install Add-In**.
5. Reopen ArcGIS Pro — the **`TriGISTools`** tab will appear on the ribbon.

*(For future updates, simply repeat these steps or use the **Check for Updates** button inside the Add-in).*

---

## 📝 Changelog

### v2.0 (2026-12-16)
* Split the **Data Reviewer** menu into a categorized dropdown (*Database Checks, Polygon Checks, Polyline Checks, Spatial Analytics*).
* Added **Single-Module Mode** and automatic output feature class naming.
* Added **Spatial Analytics & Parcel Reconciliation** (*Polygon Change Detection* and *Largest Overlap Spatial Join*).
* Improved 2D geometry normalization (stripping Z/M values) and automatic attribute length truncation to prevent `Row contains bad value` errors.

---

## 👤 Author
* **Tri Wahyudi** — GIS & .NET Developer