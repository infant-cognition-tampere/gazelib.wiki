## icl/...

### trial

A short-duration stimulus-reaction experiment that is often varied and repeated multiple times. Can be enhanced with `icl/trial/sequence_number` if a special sequence numbering is used.

Example event:

    {
      "tags": ["icl/trial"],
      "range": [10.403, 21.409],
      "extra": {
        "icl/trial/sequence_number": 2
      }
    }

### stimulus

A stimulus is presented during this event. The other tags often include a type of the stimulus. 

Example event:

    {
      "tags": ["icl/stimulus", "icl/stimulus/image/face/happy"],
      "range": [10.403, 21.409],
      "extra": {
        "icl/trial/sequence_number": 2
      }
    }

### stimulus/image/face/happy

An happy face.