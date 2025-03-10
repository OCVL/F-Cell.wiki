# Quick Start:

## The configuration file:
At present, all user-facing functionality of F(Cell) depends on a json-based configuration file.

The base format of the configuration json has the following structure:

```json
{
  "version": "0.2",
  "description": "An example configuration JSON for F(Cell).",
  "preprocessing": { }
  "analyses": { }
}
```

This corresponds to the following key/value pairs, where options for each are in parenthesis with the default in bold, e.g:
`your_mom: (**"is lovely"**, "wears combat boots")`: 

- `"version": "string"`:  The version of the configuration file used. The current newest version is 0.2
- `"description": "string"`: The description of the configuration. Useful if multiple configurations are used for your particular analysis, if you have multiple devices, or if you want to test multiple pipeline/analysis combinations.
- `"raw": {}`: Parameters relating to handling of raw data. **Currently unused.**
- `"processed": {}`: Parameters relating to handling of data that has been registered, or **processed**. Used for the pre-processing pipeline.
- `"pipelined": {}`: Parameters relating to handling of data that has gone through F-Cell's pre-processing pipeline. Used for iORG analysis


## Preparing your data for iORG analysis: Pre-Processing Pipeline
To facilitate iORG analyses, we **highly recommend** running your dataset through our pre-analysis pipeline. The pipeline is designed to co-register all of your prior, separately registered video to a common reference, so that they can be easily analyzed in multiple dimensions. It also serves to automatically group videos based on their filename properties, for easier analysis and consideration of multiple groups. Basic configuration keys/values for this section are as follows:


#### Basic `preprocessing` keys/values:

| Key | Value | Options | Description |
| :---: | :---: | :--------: | :---: |
| `"video_format"` | `"string"` | "parse-augmented string" | The filename format of the **video** (e.g. avi, mp4, etc) associated with a single acquisition. Uses tag formatting to extract file-specific metadata. |
| `"mask_format"` | `"string"` | "parse-augmented string" | The filename format of the **video of masks** associated with the video. Consists of a video of binary masks that describes the valid region in the video. Uses tag formatting to extract file-specific metadata. |

For advanced keys and their corresponding values, please see the [advanced section on the pre-processing pipeline](https://github.com/OCVL/F-Cell/wiki/Advanced:-Pre‐Processing-Pipeline).

## Time for Analysis:
There are numerous parameters that can be used in iORG analysis, many of them may be unique to your particular model system (human/macaque/tree shrew/squirrel), but most of them are fairly well conserved across species. The default values we use for analyses are published in Gaffney et. al; or, if you prefer to sift through it yourself, the [meao_before_2024.json](https://github.com/OCVL/F-Cell/blob/master/config_files/meao_before_2024.json) configuration file.

A basic analysis json section will contain a few json "objects" that looks like the following:

```json
"analysis": {
  "metadata": {
  }   
  "analysis_params": {
    "display_params": {
    }
  }
}
```


##### Base key/values (within `analysis` braces):

| Key | Value | Options | Description |
| :---: | :---: | :--------: | :---: |
| `"video_format"` | `"string"` | "parse-augmented string" | The filename format of the **video** (e.g. avi, mp4, etc) associated with a single acquisition. Uses tag formatting to extract file-specific metadata. |
| `"mask_format"` | `"string"` | "parse-augmented string" | The filename format of the **video of masks** associated with the video. Consists of a video of binary masks that describes the valid region in the video. Uses tag formatting to extract file-specific metadata. |
| `"mask_format"` | `"string"` | "parse-augmented string" | The filename format of the averaged image associated with a single acquisition. Uses tag formatting to extract file-specific metadata. |

##### Metadata key/values (within `metadata` braces):

| Key | Value | Options | Description |
| :---: | :---: | :--------: | :---: |

- `"metadata": {}`: Parameters pertaining to a datasets' metadata.
  - `metadata_format: "format string"`: The filename format, or database path of the metadata associated with a single acquisition. Uses tag formatting to extract file-specific metadata.
  - `stimulus_sequence: [integer list]`: The number of frames corresponding to the stimulus delivery pattern, in off/on sequence, that total to the total number of frames in the video. So, for a 150 frame video with a stimulus delivered at the 50th frame for 3 frames, this value would be [50, 3, 97].
  - `fields_to_load: {}`: The column headers to load from the metadata source. If not specified, will load all columns from the file.
    - `framestamps: "header string"`: The frame indices, or "framestamps" of the processed video data. Included to track which frames were dropped from the original video; if the data has been pre-processed using F(Cell)'s pipeline, then this value should be **"FrameStamps"**.
- `"analysis_params": {}`: Parameters determining how the provided video data is analyzed by F(Cell).
  - `"display_params": {}`: Parameters relating to the display and saving of results.
    - `"pop_summary_overlap":{}`: F(Cell) performs a cross query point summary of all iORG signals, or a "population summary", showing all videos in the analysis location overlapping. This section controls how the population summarized iORG signals from each video are displayed. 
      - `"stimulus": (**true**/false)`: Displays all the iORG summary signals associated with a stimulus delivery
      - `"control": (**true**/false)`: Displays all the iORG summary signals associated with a **no** stimulus delivery
      - `"relative": (**true**/false)`: Displays all the iORG summary signals with the control summary subtracted from the stimulus.
    - `"indiv_summary": {}`: If possible, F(Cell) performs a summary of the iORG signals from each query point, "individual summary", displaying the results in various ways, This section controls how the individual iORG summaries across *all* videos are displayed.
      - `"histogram": (**true**/false)`: Displays the individual iORG summaries for each metric in a histogram.
      - `"cumulative_histogram": (**true**/false)`: Displays the individual iORG summaries for each metric in a cumulative histogram.
      - `"map_overlay": (**true**/false)`: Displays the individual iORG summaries for each metric as a color-coded overlay on the average image.
    - `"saveas": ["list","of","extensions"]`: If defined, saves the figures as extensions provided. Default: ["png","svg"]
    - `"pause_per_folder": (**true**/false)`: Pauses the script after each folder.


Again, for advanced keys and their corresponding values, please see the [advanced section on analysis](https://github.com/OCVL/F-Cell/wiki/Advanced:-Analysis).

