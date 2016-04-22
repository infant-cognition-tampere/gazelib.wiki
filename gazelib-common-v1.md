This data structure stores numeric data streams, environment constants, and events. To ensure compatibility with tools, there is a list of field names to pick from, each with strictly defined semantics. It is designed to be an extendable format. It can for example be used as format where to data from all eye trackers can be normalised. Times are represented as microseconds.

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
      "time_reference": 1452616692000000,
      "timelines": {
        "eyetracker": [2000, 4000, 6000, ...],
        "eeg": [100, 150, 200, ...],
        "ecg": [10000, 20000, 30000, ...]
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
        "gazelib/gaze/vergence": {
          "timeline": "eyetracker",
          "values": [0.02, 0.325, 0.345, ...],
          "derived": "gazelib.features.vergence"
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
          "range": [0, 11000000],  // in microseconds relative to the global timestamp
          "extra": {
            "icl/trial-number": 1
          }
        },
        {
          "tags": ["icl/stimuli", "icl/face/happy"],
          "range": [4545000, 6903400]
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

### time_reference

An integer that tells the number of **microseconds** from the Jan 1st 1970, 00:00 i.e. the [UNIX epoch](https://en.wikipedia.org/wiki/Unix_time). Must be an integer because a float could cause rounding errors.

Enables to connect the relative elapsed times to the universal timeframe.

For easy time anonymization, it is recommended to represent all other times relative to this single global timestamp.

### streams

Requirement stream value list must have equal size to the timeline. Otherwise slicing the data becomes complicated.

Named "streams" over "series" because the ambiguous plural of the latter.

#### streams:derived

Optional name of the feature function that was used to derive this stream from other streams. Regardless of the value, this denotes that the event is derived and not measured directly.

#### streams:confidence

A list of unsigned decimal numbers inclusively between 0.0 and 1.0. Each number represents the reliability of the corresponding sample point. A sample point with confidence of 0.0 should not be trusted at all, where value 1.0 can be trusted perfectly.

Having confidence values can be used to increase robustness. For many algorithms, such as weighted K-means clustering, the confidence can be directly used as a weight vector.

### events

A list of event objects. The events annotate subsequences of the sample points.

Order of events in the list must match the ascending order of the starting times of their ranges.

#### events:tags

The types of the event, as list of strings.

#### events:range

Living time of the event, declared as a list [start_time, end_time].

#### events:derived

Optional name of the feature function that was used to derive this event from the raw data. Regardless of the value, this denotes that the event is derived and not measured directly.

#### events:extra

An optional dictionary of extra information about the event.

### timelines

Sampling times. A dict of lists of signed integers. Each number represents **microseconds** from the `time_reference`. A timeline cannot be an empty list.