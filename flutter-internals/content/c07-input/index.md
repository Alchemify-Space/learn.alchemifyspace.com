# Input: how a tap finds its widget

A touch is just a coordinate. Turning it into `onTap` takes hit testing and a
gesture arena. This chapter adds both to the mini framework and closes the loop
from a finger on the glass back to `setState`.
