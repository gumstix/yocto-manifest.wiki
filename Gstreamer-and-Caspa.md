With the latest (As of May 21st, 2014) Overo image from the development branch, video streaming over the networking using the Caspa camera board and an Overo COM has been confirmed working. Note that this does not require DSP support. Also the Caspa will appear as `/dev/video6`. It looks like `video0` to `video5` seem to be registered for other video peripherals. 

On the Overo COM:

`smart install` the followings:

```
 gstreamer 
 gst-plugins-good-video4linux2
 gst-plugins-bad-autoconvert
 gst-plugins-base-theora 
 gst-plugins-good-rtp
 gst-plugins-good-udp
```

Execute the following commands:

##RAW
```
#Set the pipes
media-ctl -r -l '"mt9v032 3-005c":0->"OMAP3 ISP CCDC":0[1], "OMAP3 ISP CCDC":2->"OMAP3 ISP preview":0[1], "OMAP3 ISP preview":1->"OMAP3 ISP resizer":0[1], "OMAP3 ISP resizer":1->"OMAP3 ISP resizer output":0[1]'

#Set the formats
media-ctl -V '"mt9v032 3-005c":0[SGRBG10 752x480], "OMAP3 ISP CCDC":2[SGRBG10 752x480], "OMAP3 ISP preview":1[UYVY 752x480], "OMAP3 ISP resizer":1[UYVY 752x480]'

gst-launch -v v4l2src device=/dev/video6 ! rtpvrawpay ! udpsink host=[DESTINATION ADDRESS] port=5000
```

Then on your workstation, where you will watch video stream, run the followings:
```
gst-launch -v udpsrc port=5000 caps="application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)RAW, sampling=(string)YCbCr-4:2:2, depth=(string)8, width=(string)752, height=(string)480, colorimetry=(string)SMPTE240M, payload=(int)96" ! rtpvrawdepay ! xvimagesink
```
You should see a video window. 


##THEORA
```
#Set the pipes
media-ctl -r -l '"mt9v032 3-005c":0->"OMAP3 ISP CCDC":0[1], "OMAP3 ISP CCDC":2->"OMAP3 ISP preview":0[1], "OMAP3 ISP preview":1->"OMAP3 ISP resizer":0[1], "OMAP3 ISP resizer":1->"OMAP3 ISP resizer output":0[1]'

#Set the formats
media-ctl -V '"mt9v032 3-005c":0[SGRBG10 752x480], "OMAP3 ISP CCDC":2[SGRBG10 752x480], "OMAP3 ISP preview":1[UYVY 752x480], "OMAP3 ISP resizer":1[UYVY 752x480]'

LD_PRELOAD=/usr/lib/libv4l/v4l2convert.so gst-launch -v v4l2src device=/dev/video6 ! autoconvert ! theoraenc ! rtptheorapay ! udpsink host=[DESTINATION ADDRESS]
```

```
gst-launch -v udpsrc caps="[REPLACE WITH THE CAPS OUTPUT FROM ABOVE]" ! rtptheoradepay ! theoradec ! xvimagesink
```

##JPEG 
`smart install` the followings:
```
   gst-plugins-base-videorate
   gst-plugins-good-jpeg
   gst-plugins-good-multipart
   gst-plugins-base-tcp
```

Then from your Gumstix COM:
```
gst-launch v4l2src device=/dev/video6 ! autoconvert ! jpegenc quality=30 ! multipartmux ! tcpserversink port=5000 
```

```
gst-launch tcpclientsrc host=[IP ADDRESS OF YOUR GUMSTIX COM] port=5000 ! multipartdemux ! jpegdec ! xvimagesink
```
##Display Frame Rate
Replacing the last element `xvimagesink` with `fpsdisplaysink` shows load status overlayed on the screen. However the FPS remains at 0 and the number of dropped frame increases. Probably configuration issue. 

##Statistics

On Overo AirSTORM

|   | RAW  | Theora  | JPEG  |   |
|---|---|---|---|---|
|Bandwidth   | ~ 10MB/s  | ~30KB/s  | ~ 130KB/s  |   |
|Image Quality   | High  | Low  | Medium  |   |
|FPS   |   |   |   |   |
|CPU Load | ~94% |~94%  | ~94% |

##MISCELLENEOUS
- You should see the red LED lit on Caspa if video streaming is working
- The image has yellow tint - turning on the auto-white balance ought to fix this problem, except OMAP3 ISP does not have in-processor auto-white balance feature [1]. It requires a user-space application to calculate the corrected value and provide the value through a private IOCTL. Other settings (such as gain, exposure and etc) are linked through media-ctl as sub-devices.
- The [omap3-isp-live tool](https://github.com/gumstix/meta-gumstix-extras/commit/e7386360a668209bc13ac353875075c5729cddf9) can be useful, but I haven't been able to successfully run it. Kernel module omap3-vout fails to load.

[1] https://www.mail-archive.com/linux-media@vger.kernel.org/msg44723.html