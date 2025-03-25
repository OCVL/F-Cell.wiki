There are numerous analysis parameters for F(Cell); broken into sections (JSON objects) based on their function. The list of keys for this section are as follows:
| Key | Parent Key | Type | Options | Description |
| :---: | :---: | :---: | :--------: | :--- |
| `"modalities"` | `"analysis_params"` | `["string list"]` | `**null**` | A list of modalities that will be analyzed. These are parsed from the filename or metadata, and if undefined, all detected modalities will be analyzed. |
| `"gaus_blur"` | `"analysis_params"` | `float` | `0.0` | The amount of Gaussian blur to apply to each frame of a video before analysis. Adding blur can help with signal robustness in datasets that consist of multi-modal photoreceptors or other complex structures. |
| `"mask_roi"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object holding the row, column, width, and height of the ROI used for analysis. |
| `"r"` | `"mask_roi"` | `integer` | `(**0**)` | The starting row of the ROI crop. |
| `"c"` | `"mask_roi"` | `integer` | `(**0**)` | The starting column of the ROI crop. |
| `"width"` | `"mask_roi"` | `integer` | `(**-1**)` | The width of the ROI crop. -1 specifies the remaining width of the image. |
| `"height"` | `"mask_roi"` | `integer` | `(**-1**)` | The height of the ROI crop. -1 specifies the remaining height of the image. |
| `"output_folder"` | `"analysis_params"` | `"string"` | `(**Results**, any)` | The folder that all results of the pipeline are placed in. |
| `"normalization"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object that describes the ORG normalization rules for analysis. See the [data normalization](#data-normalization) section below for detailed descriptions of accepted keys and values. |
| `"standardization"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object covering how ORG signals are standardized before analysis. See the [signal standardization](#signal-standardization) section below for detailed descriptions of accepted keys and values. |
| `"segmentation"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object the defines how query points are segmented for analysis. See the [query point segmentation](#query-point-segmentation) section below for detailed descriptions of accepted keys and values. |
| `"exclusion_criteria"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object that defines the exclusion rules for ORG signals. See the [exclusion criteria](#exclusion-criteria) section below for detailed descriptions of accepted keys and values. |
| `"summary"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object that defines how the ORG signals are summarized. See the [ORG summary](#org-summary) section below for detailed descriptions of accepted keys and values. |

## Data Normalization

## Signal Standardization

## Query Point Segmentation

## Exclusion Criteria

## ORG Summary
