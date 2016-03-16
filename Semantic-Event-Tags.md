
## icl/experiment/...

Tags for the events that are designed by the experiment designer before the experiment.

### icl/experiment/reaction/...

Tags for saccadic reaction time experiment.

#### icl/experiment/reaction/period/wait

An inter-trial interval. During this period, no stimuli except the background is shown.

#### icl/experiment/reaction/period/attention-grabber

During this period, the gaze is expected to fixate on a single location (e.g. at the center of display).

#### icl/experiment/reaction/period/pretarget

During this period, the gaze is expected to remain on a single location. This period precedes the target period.

#### icl/experiment/reaction/period/target

During this period, a new stimulus is presented in a new location. A saccade to this location is expected. Sometime the stimulus of pretarget is moved to target location, and sometimes it stays and a second stimulus is presented as the target.

#### icl/experiment/reaction/trial

A short-duration stimulus-reaction experiment that is often varied and repeated multiple times. Can be enhanced with `icl/experiment/reaction/trial/sequence_number` if a custom sequence numbering is used.

Example event:

    {
      "tags": ["icl/experiment/reaction/trial"],
      "range": [10.403, 21.409],
      "extra": {
        "icl/experiment/reaction/trial/sequence_number": 2
      }
    }

## icl/stimulus/...

### icl/stimulus

A stimulus is presented during this event. The other tags often include a type of the stimulus. Can be enhanced with an extra `icl/stimulus/filename` and `icl/stimulus/image/rectangle`.

Example event:

    {
      "tags": ["icl/stimulus", "icl/stimulus/image/face/happy"],
      "range": [12.993, 15.001],
      "extra": {
          "icl/stimulus/filename": "happyface.png",
          "icl/stimulus/image/rectangle": [0.4, 0.4, 0.6, 0.6],
      }
    }

### icl/stimulus/image/...

#### icl/stimulus/image/face/happy

An image stimulus of a happy face.

