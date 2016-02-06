This data structure stores a time series of eye-tracker data. It is designed to be a format to where data from all eye trackers can be normalised. Therefore for example, due to possible single-eye installations and overall simplicity, the x and y coordinates represents the most probable target of attention, not individual eyes.

## Example in JSON 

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

## Specification

### format_id

A string that identifies the used format. It is recommended to use an [URL](https://www.ietf.org/rfc/rfc1738.txt) i.e. a web address for uniqueness and semantic web compliancy although any UTF-8 string is allowed.

### tracked_display_size

The physical dimensions and resolution of the tracked area of the display. Usually this refers to the illuminated area of the display but for example with wall-sized displays only a portion of the screen can be tracked.

#### physical_mm

Physical width and height of the tracked area in millimeters.

#### resolution_px

Width and height in pixels.

### global_posix_timestamp

A large decimal number. Seconds since [UNIX epoch](https://en.wikipedia.org/wiki/Unix_time). Sets elapsed time of 0.0 to the global timeframe.

For easy time anonymisation, it is recommended to always represent other times as relative to this.

### gaze

Represents a sequence of sampled gaze metrics. 

#### elapsed_seconds

A list of signed decimal numbers. Each number is the sampling time of corresponding elements in other lists, represented as the time elapsed since the `global_posix_timestamp`.

#### x_relative

A list of signed decimal numbers. Each number represents the horizontal distance of gaze from the left edge of the tracked area, relative to the area width.

x < 0.0: gaze over from the left edge
x > 1.0: gaze over from the right edge

#### y_relative

A list of signed decimal numbers. Each number represents the vertical distance of gaze from the top edge of the tracked area, relative to the area height.

y < 0.0: gaze above the tracked area
y > 1.0: gaze below the tracked area

#### pupil_mm

A list of signed decimal numbers. Each number represents the pupil size, averaged over the eyes.

#### confidence

A list of unsigned decimal numbers inclusively between 0.0 and 1.0. Each number represents the reliability of the corresponding sample point. A sample point with confidence of 0.0 should not be trusted at all, where value 1.0 can be trusted perfectly.

Having confidence values can be used to increase robustness. For many algorithms, such as weighted K-means clustering, the confidence can be directly used as a weight vector.

### events

A list of event objects. The events annotate subsequences of the sample points.