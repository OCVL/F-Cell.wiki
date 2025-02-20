# Quick Start:

## The configuration file:
At present, all user-facing functionality of F(Cell) depends on a json-based configuration file.

The base format of the configuration json has the following structure:

```json
{
  "version": "0.2",
  "description": "An example configuration JSON for F(Cell).",
  "raw": { }
  "processed": { }
  "pipelined": { }
}
```

This corresponds to the following key/value pairs, where options for each are in parenthesis with the default in bold, e.g:
`your_mom: (**"is lovely"**, "wears combat boots")`: 

- `version: "string"`:  The version of the configuration file used. The current newest version is 0.2
- `description: "string"`: The description of the configuration. Useful if multiple configurations are used for your particular analysis, if you have multiple devices, or if you want to test multiple pipeline/analysis combinations.
- `raw: {}`: Parameters relating to handling of raw data. **Currently unused.**
- `processed: {}`: Parameters relating to handling of data that has been registered, or **processed**. Used for the pre-processing pipeline.
- `pipelined: {}`: Parameters relating to handling of data that has gone through F-Cell's pre-processing pipeline. Used for iORG analysis


## Preparing your data for iORG analysis: Pipeline
To facilitate iORG analyses, we **highly recommend** running your dataset through our pre-analysis pipeline. The pipeline is designed to co-register all of your prior, separately registered video to a common reference, so that they can be easily analyzed in multiple dimensions. It also serves to automatically group videos based on their filename properties, for easier analysis and consideration of multiple groups. Basic configuration keys/values for this section are as follows:


#### `processed` keys/values:

- `video_format: "format string"`: The filename format of the **video** (e.g. avi, mp4, etc) associated with a single acquisition. Uses tag formatting to extract file-specific metadata.
- `mask_format: "format string"`: The filename format of the **video of masks** associated with the video. Consists of a video of binary masks that describes the valid region in the video. Uses tag formatting to extract file-specific metadata.
- `image_format: "format string"`: The filename format of the averaged image associated with a single acquisition. Uses tag formatting to extract file-specific metadata.
- `recursive_search: (**true**/false)`: Whether or not to analyze the folder structure recursively from the user-selected folder.
- `metadata: {}`: Parmaeters pertaining to a datasets' metadata.
  - `type: ("text_file", "mat_file", "database")`: The source of non-filename based metadata.
  - `metadata_format: "format string"`: The filename format, or database path of the metadata associated with a single acquisition. Uses tag formatting to extract file-specific metadata.
  - `fields_to_load: {}`: The fields to load from the metadata source. If not specified, will load all metadata from the file.
    Currently internally handled fields are:
    - `framestamps: "string"`: The original frame indices, or "framestamps" of the processed video data. Included to track which frames were dropped from the original video.
    - `stimulus_sequence: "string"`: The stimulus status (on/off), per frame, of the video. Length must match framestamps, and be a column of true/false values.

