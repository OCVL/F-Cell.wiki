There are numerous analysis parameters for F(Cell); broken into sections (JSON objects) based on their function. The list of keys for this section are as follows:
| Key | Parent Key | Type | Options | Description |
| :---: | :---: | :---: | :--------: | :--- |
| `"modalities"` | `"analysis_params"` | `["string list"]` | `**null**` | A list of modality names parsed from the filename or metadata. If undefined, all detected modalities will be analyzed. |
| `"gaus_blur"` | `"analysis_params"` | `float` | `0.0` | The amount of Gaussian blur to apply to each frame of a video before analysis. Adding blur can help with signal robustness in datasets that consist of multi-modal photoreceptors or other complex structures. |
| `"mask_roi"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object holding the row, column, width, and height of the ROI used for analysis. |
| `"r"` | `"mask_roi"` | `integer` | `(**0**)` | The starting row of the ROI crop. |
| `"c"` | `"mask_roi"` | `integer` | `(**0**)` | The starting column of the ROI crop. |
| `"width"` | `"mask_roi"` | `integer` | `(**-1**)` | The width of the ROI crop. -1 specifies the remaining width of the image. |
| `"height"` | `"mask_roi"` | `integer` | `(**-1**)` | The height of the ROI crop. -1 specifies the remaining height of the image. |
| `"output_folder"` | `"analysis_params"` | `"string"` | `(**Results**, any)` | The folder that all results of the pipeline are placed in. |
| `"normalization"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object . |
| `"segmentation"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object . |
| `"exclusion_criteria"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object . |
| `"standardization"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object . |
| `"summary"` | `"analysis_params"` | `JSON Object` | `none` | A JSON object . |
