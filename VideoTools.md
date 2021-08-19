```
# Video tools usage example
VideoTools.concat_multi_video('videos dir')
vp = 'demo.mp4'
vt = VideoTools(vp, verbose=True)
vt.video_2_frame()
vt.change_video_speed(speed=2)
vt.video_2_h264(inplace=True)
vt.cut_video('00:00:10', '00:00:15')
vt.add_text('text here', (100,450), 20 )
video_out_p = vt.video_concat('demo.mp4',concat_mode='hstack')
```