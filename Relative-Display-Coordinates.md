In the relative display coordinate system we refer to top-left corner of the display with the point (0.0, 0.0) and to bottom-right corner with (1.0, 1.0), see Figure 1. As [gazelib/gaze/tracked_display_size environment](Semantic-Environment-Keywords#gazelibgazetracked_display_size) stores the display dimensions they can be converted to millimetres or pixels. 

Values smaller than 0.0 or larger than 1.0 are allowed and they represents points outside the tracked display area. If eye trackers are used with very large screens, it is possible that the tracked area is smaller than the screen. Therefore we use the term "tracked display area" instead of "display area".

![At right edge of the tracked display area the relative x is 1.0.](https://docs.google.com/drawings/d/1wPxDLllTkzZx6sGjuoHt-0v2EPawW17AarZX_bWYEm8/pub?w=788&h=591)

Figure 1. Relative coordinate system