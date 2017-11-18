Have now submitted issues/PRs for the below:

 * "[Running via a Python 2 interpreter fails in a non-obvious way](https://github.com/dgonner/gerber2png.py/issues/1)" / "[Modification to enable script to run correctly under Python 2.](https://github.com/dgonner/gerber2png.py/pull/2)"

 * "[Circular board outlines are not supported ](https://github.com/dgonner/gerber2png.py/issues/3)" "[Enable circular board outlines to be processed correctly.](https://github.com/dgonner/gerber2png.py/pull/4)"

----

Dumping a couple of patches here (Python 2 support & Circle board edges):

```
diff --git a/gerber2png.py b/gerber2png.py
index e743fd7..f233e67 100755
--- a/gerber2png.py
+++ b/gerber2png.py
@@ -5,6 +5,14 @@ import sys
 from PIL import Image, ImageDraw, PngImagePlugin
 import math
 
+#if round(0.5) != 0:
+#	def round(value):
+#		if abs(__builtins__.round(value)-value) == 0.5:
+#			return 2.0*__builtins__.round(value/2.0);
+#		return __builtins__.round(value)
 BORDER_MM = 0.5
 PPI = 2000
 STEP = 1
@@ -337,8 +345,12 @@ class GerberData:
 		# x = cx + r * cos(a) 
 		# y = cy + r * sin(a) 
 		# Where r is the radius, cx,cy the origin, and a the angle from 0..2PI radians or 0..360 degrees.
 		if line.endswith("D01*"): # move with shutter OPEN
 			# make a path from lastPoint to x,y
+			print(">> sa, ea, lp, ar:", start_angle, end_angle, self.last_point, arc_resolution)
+			if ((start_angle == 0) and (end_angle == 0)):
+				end_angle = 6.3
 			angle = start_angle
 			while angle < end_angle:
 				xx = int( round(centerx + radius * math.cos(-angle)))
 
@@ -538,14 +553,16 @@ def get_max_dimensions(primitives):
 	highY = 0;
 
 	for p in primitives:
-		if type(p) == Circle:
+		if isinstance(p, Circle): # hasattr(p, "diameter"): # type(p) == Circle:
 			xmax = p.x+p.diameter
 			if xmax > highX:
 				highX = xmax
 			ymax = p.y+p.diameter
 			if ymax > highY:
 				highY = ymax
-		elif type(p) == Rect:
+		elif isinstance(p, Rect): # hasattr(p, "width"): # type(p) == Rect:
 			xmax = p.x+p.width
 			if xmax > highX:
 				highX = xmax
@@ -575,7 +592,7 @@ def create_image(filename, dimensions, ppi, border_mm, primitives, inverted=Fals
 	print("Generating image...")
 
 	for p in primitives:
-		if type(p) == Circle:
+		if isinstance(p, Circle): # hasattr(p, "diameter"): # type(p) == Circle:
 			x = p.x + border_pixels
 			y = p.y + border_pixels
 			if p.inverted or inverted:
@@ -583,7 +600,7 @@ def create_image(filename, dimensions, ppi, border_mm, primitives, inverted=Fals
 			else: 
 				fill = white
 			draw.ellipse( [ x, y, x+p.diameter, y+p.diameter], fill)
-		elif type(p) == Rect:
+		elif isinstance(p, Rect): # hasattr(p, "width"): # type(p) == Rect:
 			x = p.x + border_pixels
 			y = p.y + border_pixels
 			draw.rectangle( [x, y, x+p.width, y+p.height], fill)
```