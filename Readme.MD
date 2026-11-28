# Cooling Tower Detection — USA

A pretrained ArcGIS instance-segmentation model for detecting cooling towers in aerial imagery. The model returns polygon features with a `cooling_tower` and or airvents class label and confidence score.

## Model Summary

- **Task:** Instance segmentation
- **Architecture:** Mask R-CNN
- **Backbone:** ResNet-50
- **Framework:** PyTorch through ArcGIS `arcgis.learn`
- **Input:** Three-band RGB raster imagery
- **Input chip size:** 400 × 400 pixels
- **Output:** Polygon geometries
- **Class:** `cooling_tower`
- **ArcGIS Learn version:** 2.3.0
- **Model format:** NCHW

## Repository Contents

| File | Description |
|---|---|
| `CoolingTowerDetection_USA.emd` | ArcGIS model definition containing configuration, class, and training metadata |
| `CoolingTowerDetection_USA.pth` | Serialized trained PyTorch Mask R-CNN model weights |
| `ArcGISInstanceDetector.py` | ArcGIS raster-function implementation used for tiled inference and polygon output |
| `model_metrics.html` | Training and validation metrics with embedded sample and loss graphs |
| `ModelCharacteristics/loss_graph.png` | Training and validation loss plot |
| `ModelCharacteristics/show_results.png` | Example ground-truth and predicted-result comparison |

## Performance

The monitored validation loss is approximately **0.569**. The average precision score for the `cooling_tower` class is approximately **0.723**.

![Training and validation loss](ModelCharacteristics/loss_graph.png)

![Example model results](ModelCharacteristics/show_results.png)

These metrics describe the training dataset and are not a guarantee of performance for every location or imagery source.

## Requirements

Use an ArcGIS environment that provides:

- ArcGIS Pro or ArcGIS Enterprise with Deep Learning support
- ArcGIS `arcgis.learn` 2.3.0 or a compatible release
- PyTorch
- NumPy
- ArcPy
- GPU support is optional; CPU inference is supported
- `GPUtil` is optional for automatic GPU-selection logic

## Using the Model

1. Open ArcGIS Pro and load an RGB aerial image or orthophoto raster.
2. Keep the `.emd`, `.pth`, and Python raster-function files together in the model directory.
3. Add the model through the **Detect Objects Using Deep Learning** geoprocessing tool, or the instance-segmentation workflow used in your ArcGIS environment.
4. Select `CoolingTowerDetection_USA.emd` as the model definition.
5. Choose a processor type:
   - `-2` or the corresponding raster-function device setting for automatic GPU selection
   - A GPU ID to use a specific GPU
   - A negative device ID other than `-2` to use CPU processing
6. Run inference and inspect the returned polygon features.

The generated features contain:

- `FID`: Feature identifier
- `Class`: Object class (`cooling_tower`)
- `Confidence`: Model confidence score
- `Shape`: Polygon geometry

## How the Raster Function Works

`ArcGISInstanceDetector.py` loads the model configuration in `CoolingTowerDetection_USA.emd`, initializes the appropriate ArcGIS Learn Mask R-CNN inferencing implementation, masks invalid pixels, and converts predicted instance masks into ArcGIS polygon features.

Detection centroids are checked against the tiled raster grid and filtered by a center-padding rule to reduce duplicate predictions near tile boundaries. The remaining masks are shifted into the correct raster coordinates and returned as JSON vector features.

## Spatial and Imagery Notes

- The model definition expects imagery with three bands: RGB.
- The recommended base input chip size is 400 × 400 pixels.
- The emd specifies minimum and maximum cell sizes of 0.15 × 0.15 in Web Mercator (`EPSG:3857`).
- Variable tile sizes are supported, but results may vary with spatial resolution and sensor characteristics.
- For best results, use imagery similar to the resolution and appearance of the training imagery.

## Recommended Workflow

Before using the model for operational analysis:

1. Run inference on representative imagery in the target region.
2. Compare detected polygons against high-resolution reference data.
3. Adjust confidence thresholds or other inference settings as appropriate.
4. Review detections manually for false positives and omissions.
5. Consider retraining or fine-tuning when applying the model to substantially different environments.