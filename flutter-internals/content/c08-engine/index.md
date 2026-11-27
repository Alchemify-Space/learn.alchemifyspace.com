# The engine boundary

Dart ends where the C++ engine begins. This chapter reads the real boundary:
`dart:ui`, the `Animator`, vsync, Skia and Impeller. You will not rebuild native
code, but you will finally understand who asks Dart for a frame and who puts
the pixels on the glass.
