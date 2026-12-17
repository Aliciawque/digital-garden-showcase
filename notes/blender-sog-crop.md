# What 156 KB changed in a Blender SOG export

At flower height, two exports of the same garden looked almost identical. Subtracting the reference render told a different story.

I cropped 500,000 splats down to 387,125 in Blender 5.3. Both SOG versions kept every point in the crop. In Spark 2.4, v3 saved 156,306 bytes over v2, but the close view’s mean absolute RGB error rose from 0.267 to 2.148 on a 0–255 scale.

For a low camera pass I’d keep v2. This was a synthetic SH0 garden, so the test says nothing about higher-order color.

[See the difference images, three camera angles and reproduction scripts on Digital Garden](https://digitalgarden.si/blog/blender-sog-crop/).

Codex assisted with scripting, measurements and editing.
