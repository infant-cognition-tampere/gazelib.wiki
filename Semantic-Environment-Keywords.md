Ordered alphabetically

## gazelib/gaze/eyetracker/manufacturer

A string of the name of the company that manufactured the eyetracker device. The valid values include "Tobii", "EyeTech", "The Eye Tribe".

## gazelib/gaze/eyetracker/model

A string of the eyetracker device model name. Do not include manufacturer, use `gazelib/gaze/eyetracker/manufacturer` instead.

## gazelib/gaze/head_id

An identifier string of a living being. In a lab setting, usually equal to participant number.

Example:

    "gazelib/gaze/head_id": "123b2"


## gazelib/gaze/tracked_display_size

Links [relative display coordinates](Relative-Display-Coordinates) to the dimensions of the physical world.

Example:

    "gazelib/gaze/tracked_display_size": {
      "physical_mm": {
        "width": 400.0,
        "height": 300.0
      },
      "resolution_px": {
        "width": 1280,
        "height": 1024
      }
    }

## gazelib/general/source_files

A list of file path strings. If the data was converted from other data files, it might be important to know which they were later on.

Example:

    "gazelib/general/source_files": ['measurements_123.csv', 'configuration_123.json']


## icl/gaze/tracker_successfully_calibrated

Boolean value. True = tracker was successfully calibrated, False = calibration failed and last known good calibration was used to collect the data.

## icl/gaze/trial_configuration_id

An identifier for trial setup. For example "SRT1".