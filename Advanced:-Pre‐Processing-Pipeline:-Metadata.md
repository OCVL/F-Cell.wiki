# Pre-Processing Metadata


- `metadata: {}`: Parameters pertaining to a datasets' metadata.
  - `type: (**"config"**,"text_file", "mat_file", "database")`: The source of non-filename based metadata.
  - `metadata_format: "format string"`: The filename format, or database path of the metadata associated with a single acquisition. Uses tag formatting to extract file-specific metadata.
  - `fields_to_load: {}`: The column headers to load from the metadata source. If not specified, will load all columns from the file.
  - `framestamps: "header string"`: The original frame indices, or "framestamps" of the processed video data. Included to track which frames were dropped from the original video.
  - `stimulus_sequence: "header string"`: The stimulus status (on/off), per frame, of the video. Maximum must match framestamps, and be a column of true/false values.