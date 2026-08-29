# AmbientCG Texture Dataset Collector

## About the Project

This project was developed as part of my **2025 internship work at iHub-Drishti Foundation, IIT Jodhpur**.

The main purpose of this project was to **automatically collect texture images from AmbientCG** for dataset creation.

Instead of downloading each texture manually, I developed a Python script that uses the **AmbientCG API** to find and download texture files automatically.

## What Does This Project Do?

The Python script:

* Connects to the AmbientCG API.
* Fetches material and texture information.
* Processes the available assets.
* Selects **2K-JPG** texture files.
* Downloads the selected textures automatically.
* Creates the output folder if it does not exist.
* Skips files that are already downloaded.
* Handles download errors.
* Saves the downloaded textures in a local output folder.

## Technologies Used

* Python
* Requests Library
* REST API
* JSON
* File Handling

## How It Works

The basic workflow of the project is:

```text
AmbientCG API
      ↓
Fetch Material Assets
      ↓
Read Download Information
      ↓
Find 2K-JPG Files
      ↓
Download Textures
      ↓
Save Textures Locally
```

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/manalisompura/ambientcg-texture-dataset-collector.git
```

### 2. Open the Project Folder

```bash
cd ambientcg-texture-dataset-collector
```

### 3. Install the Required Library

```bash
pip install -r requirements.txt
```

### 4. Run the Python Script

```bash
python ambientcg_scraper.py
```

The downloaded textures will be saved in:

```text
ambientcg_2k/
```

## My Contribution

During my internship, I worked on automating the texture dataset collection process.

My contribution included:

* Developing the Python data collection script.
* Working with the AmbientCG API.
* Extracting download information from API responses.
* Filtering the required **2K-JPG textures**.
* Automating the download process.
* Checking for already downloaded files.
* Handling download failures.
* Organizing the collected data into a local folder.

This helped reduce the need for manual texture downloading and made the dataset collection process more efficient.

## Internship Context

**Organization:** iHub-Drishti Foundation, IIT Jodhpur  
**Duration:** June 2025 – July 2025

This texture collection work was part of a larger workflow involving **texture dataset preparation for machine learning experiments**.

## Important Note

The texture files are obtained from **AmbientCG**.

This GitHub repository contains the **Python automation code**, not the complete downloaded texture dataset.

Please follow the licensing and usage terms of the original texture source when using the downloaded assets.

## What I Learned

Through this project, I gained practical experience in:

* Python programming
* API usage
* REST APIs
* JSON data handling
* Automated data collection
* File and folder management
* Error handling
* Dataset preparation
* Basic automation for machine learning workflows
