
# Automated Bird Call Identification with BirdNET

## Overview

This R script automates the detection and identification of bird species from audio recordings stored in Google Drive using the **BirdNET** machine learning framework. The workflow downloads `.WAV` files, analyses them for bird vocalisations, extracts recording metadata, generates annotated sonograms, and uploads both results and visualisations back to Google Drive.

## Features

- Connects directly to Google Drive for audio file management.
- Identifies bird species from `.WAV` recordings using BirdNET.
- Builds a location-specific species list based on geographical coordinates.
- Extracts metadata from audio files (date, time, temperature, sample rate, etc.).
- Generates annotated waveform and spectrogram visualisations (very simple ones, to be improved).
- Exports detection results as CSV files.
- Automatically uploads reports and figures to Google Drive.

## Workflow

1. Authenticate with Google Drive.
2. Retrieve all WAV recordings from a specified Drive folder.
3. Initialise the BirdNET model and regional species filter.
4. Analyse each recording for bird vocalisations.
5. Extract and combine audio metadata with detection results.
6. Create sonograms for high-confidence detections.
7. Upload figures and summary tables to Google Drive.
8. Generate a consolidated CSV report containing all detections.

## Dependencies

The script requires the following R packages:

- `birdnetR`
- `googledrive`
- `googlesheets4`
- `data.table`
- `dplyr`
- `sf`
- `zip`
- `exiftoolr`
- `exifr`
- `tuneR`
- `seewave`

## Output

### Detection Results
A CSV file containing:

- Species identification
- Confidence score
- Detection timestamps
- Recording metadata
- Environmental information extracted from the recorder sensors

### Visual Outputs
For recordings containing mid-confidence detections (> 0.5), the script generates:

- Annotated audio waveforms
- Spectrograms (sonograms)
- Species-specific detection overlays (simple polygons overlay)

## Applications

This workflow is designed for:

- Passive acoustic monitoring
- Biodiversity assessments
- Bird community surveys
- Long-term ecological monitoring projects
- Conservation and environmental impact studies

## Author

Developed for automated processing of bioacoustic recordings within the **BestLife2030 / DEFCON TLG** monitoring workflow using BirdNET.
