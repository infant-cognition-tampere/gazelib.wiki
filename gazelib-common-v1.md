This data structure stores numeric data streams, environment constants, and events. To ensure compatibility with tools, there is a list of field names to pick from, each with strictly defined semantics. It is designed to be an extendable format. It can for example be used as format where to data from all eye trackers can be normalised.

## Example in JSON 

    {
      "schema": "gazelib/common/v1",
      "environment": {
        "gaze/tracked_display_size": {
          "physical_mm": {
            "width": 400.0,
            "height": 300.0
          },
          "resolution_px": {
            "width": 1280,
            "height": 1024
          }
        },
      },
      "global_posix_time": 1452616692.123456,
      "timelines": {
        "eyetracker": [0.002, 0.004, 0.006, ...],
        "eeg": [0.0001, 0.00015, 0.0002, ...],
        "ecg": [0.01, 0.02, 0.03, ...]
      },
      "streams": {
        "gaze/left_eye_pupil_mm": {
          "timeline": "eyetracker",
          "values": [2.45, 2.65, 2.46, ...],
          "confidence": [0.5, 1.0, 1.0, ...],
        },
        "gaze/right_eye_pupil_mm": {
          "timeline": "eyetracker",
          ...
        },
        "gaze/left_eye_x_relative": {
          "timeline": "eyetracker",
          "values": [0.234, 0.245, 0.255, ...],
          "confidence": [0.8, 1.0, 0.5, ...]
        },
        "gaze/left_eye_y_relative": {
          "timeline": "eyetracker",
          "values": [0.504, 0.4456, 0.53, ...],
          ...
        },
        "ecg/voltage": {
          "timeline": "ecg",
          "values": [],
          "confidence": ...
        }
      },
      "events": [
        {
          "tags": ["icl/trial"],
          "range": [0.0, 11.0],  // in seconds relative to the global timestamp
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

## Computing with gazelib/common/v\*

In addition to being a storage format, tools can compute with it.

Requirements for any function that takes in gazelib/common formatted data:
- Document clearly which stream names, environment value names, and/or event tag names the function expects to find.
- Throw an error if one or more of the required names are missing, and provide them as a list in the error object.

Requirements for any function that modifies gazelib/common formatted data:
- Document clearly which names are added/removed/modified

## Specification

### schema

A string that identifies the used format. It is recommended to use an [URL](https://www.ietf.org/rfc/rfc1738.txt) i.e. a web address for uniqueness and semantic web compliancy although any UTF-8 string is allowed.

### streams

Requirement stream value list must have equal size to the timeline. Otherwise slicing the data becomes complicated.

Named "streams" over "series" because ambiguous plural of the latter.

### events

Order of events in the list does not carry any meaning.


## Specification (outdated)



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

#### range

Living time of the event. [start_time, end_time], inclusive-exclusive range because it is pythonic and also handy when joining.