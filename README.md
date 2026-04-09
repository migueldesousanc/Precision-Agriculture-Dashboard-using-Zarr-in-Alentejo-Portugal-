# Precision Agriculture Dashboard using Zarr in Alentejo, Portugal
### *Cloud-Native Geospatial Intelligence & Environmental Modeling*

## Project Overview
This project is a professional-grade analytical engine designed for the Alentejo region. By leveraging the **Zarr** data format and the **Sentinel-2** satellite constellation, it performs **Geospatial Data Fusion**—combining optical plant health, infrared moisture detection, and 3D radar topography into one actionable management dashboard.

The goal is to provide a "Digital Twin" of the field that increases crop yields while minimizing environmental impact through targeted fertilizer and water application.

---

## Key Technical Features

* **Advanced Chlorophyll Mapping (NDRE):** Utilizes the Sentinel-2 "Red Edge" bands to penetrate deep into the crop canopy for a precise nitrogen reading.
* **Leaf-Level Moisture Detection (NDMI):** Uses Short-Wave Infrared (SWIR) sensors to identify internal plant water stress invisible to the human eye.
* **3D Runoff Prevention:** Integrates a **Copernicus Digital Elevation Model (DEM)** to calculate terrain slope, automatically reducing chemical application on steep inclines to protect local watersheds.
* **Double-Stress Detection:** Employs Boolean masking to isolate "Critical Attention Areas"—pixels where crops are simultaneously dehydrated and nutrient-starved.

---

## Project Gallery
*The code engine generates a 4-panel intelligence suite:*

### **1. Management Dashboard**
The final output correlating terrain, moisture, and nitrogen levels.
<img width="926" height="345" alt="Captura de ecrã 2026-04-09 172511" src="https://github.com/user-attachments/assets/e7f37dba-cb70-4002-af67-4a86e2e62a2c" />

### **2. 3D Topographical Analysis**
A visualization of the 3D elevation model used for environmental slope-correction.
<img width="907" height="752" alt="Captura de ecrã 2026-04-09 172501" src="https://github.com/user-attachments/assets/92733f6c-0248-46c2-be06-1b0f701557e9" />

### **3. Crop Health & Moisture Stress**
Side-by-side comparison of nitrogen requirements vs. irrigation needs.
<img width="732" height="852" alt="Captura de ecrã 2026-04-09 172451" src="https://github.com/user-attachments/assets/3a828798-80f8-4037-8ed2-87bd15349e41" />

### **4. True Color Visual Validation**
High-resolution RGB composite used for quality control and cloud-cover verification.
<img width="912" height="723" alt="Captura de ecrã 2026-04-09 172408" src="https://github.com/user-attachments/assets/1b4102b6-b831-4180-b3ec-2fec1b81ace0" />


---

## The Tech Stack
Built on a **Cloud-Native** architecture to stream data without local downloads:

* **Format:** [Zarr](https://zarr.readthedocs.io/) (Cloud-optimized chunked arrays)
* **Imagery:** [Sentinel-2 L2A](https://sentinel.esa.int/web/sentinel/missions/sentinel-2) via AWS Earth Search
* **Elevation:** [Copernicus GLO-30](https://spacedata.copernicus.eu/collections/copernicus-dem) DEM
* **Processing:** [Stackstac](https://stackstac.readthedocs.io/), [Xarray](https://docs.xarray.dev/), and [Dask](https://www.dask.org/)
* **GIS Tools:** Geopandas, Rasterio, and RioXarray

---

## How to Run

1.  **Clone the Repository:** ```bash
    git clone [[https://github.com/your-username/Precision-Ag-Zarr-Alentejo.git](https://github.com/your-username/Precision-Ag-Zarr-Alentejo.git)](https://github.com/migueldesousanc/Precision-Agriculture-Dashboard-using-Zarr-in-Alentejo-Portugal-/blob/main/Project5.ipynb]
    ```
2.  **Install Dependencies:**
    ```bash
    pip install xarray rioxarray stackstac geopandas pystac-client matplotlib
    ```
3.  **Define Your Field:**
    Edit the `AOI_BBOX` coordinates in the Jupyter Notebook to analyze any field in the world.
4.  **Execute:**
    Run the notebook cells to automatically fetch data and render the dashboard.

---

## Author
**Miguel Correia** *Geospatial Data Scientist | Precision Agronomy*
