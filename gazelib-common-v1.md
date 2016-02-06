This data structure stores a time series of eye-tracker data. It is designed to be a format to where data from all eye trackers can be normalised. Therefore for example, due to possible single-eye installations and overall simplicity, the x and y coordinates represents the most probable target of attention, not individual eyes.

Example in JSON: 

    {
      "format_id": "gazelib/common/v1/",
      "tracked_display_size": {
        "physical_mm": {
          "width": 400.0,
          "height": 300.0
        },
        "resolution_px": {
          "width": 1280,
          "height": 1024
        }
      },
      "global_posix_timestamp": 1452616692.123456,
      "gaze": {
        "elapsed_seconds": [0.002, 0.004, 0.006, ...],   // or "time_relative" ?
        "x_relative": [0.234, 0.245, 0.255, ...],
        "y_relative": [0.504, 0.4456, 0.53, ...],
        "pupil_mm": [2.45, 2.65, 2.46, ...],
        "confidence": [0.5, 1.0, 1.0, ...]
      },
      "events": [
        {
          "tags": ["icl/trial"],
          "range": [0.0, 11.0]  // in seconds relative to the global timestamp
          "extra": {
            "icl/trial-number": 1
          }
        },
        {
          "tags": ["icl/stimuli", "icl/face/happy"],
          "range": [4.5450, 6.9034]
        }
      ]
    }
