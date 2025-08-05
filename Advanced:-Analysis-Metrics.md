
𝑓(Cell) provides numerous built-in metrics to analyze the summarized iORG data. These metrics can be extracted from individual query locations, or all query locations (referred to as the "population" summary).
| Key | Parent Key | Type | Values| Description |
| :---: | :---: | :---: | :--------: | :--- |
| `"type"` | `"metrics"` | `["string list"]` | `**null**` | A list of metrics that will be extracted. This can be amplitude ("amp"), log amplitude ("logamp"),  area under the response ("aur"), amplitude-based implicit time ("amp_imp_time"), and half-amplitude-based implicit time ("halfamp_imp_time"). Each of these are described in detail below. |
| `"measured"` | `"metrics"` | `"string"` | `(**stim-relative**, absolute)` | How the metric extraction window is determined. By default, we use `stim-relative`, which makes all values in the following sections calculated relative to when the stimuli are delivered. Otherwise, `absolute` determines the window from the beginning of the dataset, in frame indexes. |
| `"prestim"` | `"metrics"` | `[float, float]` | `**[-1, 0]**` | The pre-stimulus window used for all metric calculations. The two values must monotonically _decrease_. |
| `"poststim"` | `"metrics"` | `[float, float]` | `**[0, 1]**` | The post-stimulus window used for all metric calculations. The two values must monotonically _increase_. |
| `"units"` | `"metrics"` | `"string"` | `(**time**, frames)` | What units the above start and stop values are in. Defaults to time in seconds. |

## Metric Derivations

Amplitude is defined simply as the average of the pre-stimulus summarized iORG values subtracted from the average of the post-stimulus summarized iORG values.

### Examples of Metrics extraction
<img width="512" height="512" alt="00-04710_(-4,0)_760nm_pooled_pop_iORG_rms_20250804_2159" src="https://github.com/user-attachments/assets/876c8c80-1a97-42fb-b738-09e0a41e2e41" />

