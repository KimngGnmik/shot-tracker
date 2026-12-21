# Shot Tracker

Upload a video of the robot shooting and the page finds every volley, draws
each ball's flight path on the video, and measures:

- launch time of each ball, compared with the planned launch times you enter
- how much lower each ball peaked than the highest one
- spacing between balls in the air

You can remove a wrong path or a whole volley, download the marked-up video,
and download the numbers as a spreadsheet (CSV).

Everything runs in the browser; videos are not uploaded anywhere.

**Works best in:** Chrome, Edge or Safari on a computer.
iPhone videos are usually HEVC ("High Efficiency"); if a Windows PC can't open
them, install "HEVC Video Extensions" from the Microsoft Store, or set the
iPhone camera to Settings → Camera → Formats → Most Compatible.

**Filming tips:** keep the robot and the whole flight path in frame, use a
tripod or steady hand, and film at 60 fps or higher.

Uses [mp4box.js](https://github.com/gpac/mp4box.js) (BSD-3-Clause) and
[mp4-muxer](https://github.com/Vanilagy/mp4-muxer) (MIT); licenses are in the LICENSE-*.txt files.
