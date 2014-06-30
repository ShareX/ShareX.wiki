## How to record screen with FFmpeg?

### Set hotkey for be able to start/stop screen recording

Main window -> Hotkey settings -> Add

You can start screen recording from the `Capture` menu, but setting a hotkey is more convenient to start/stop a recording. You can press the tray icon at any time while recording to stop.

![](http://i.imgur.com/TevF62J.png)

### In the Screen recorder tab set Output to FFmpeg

Main window -> Task settings -> Capture -> Screen recorder

`FPS` means how many frames are being recorded per second. 20 is ideal for desktop recording.

`Fixed duration` will stop recording after that duration. When using a hotkey, duration not required because you can stop recording any time you want. It is mainly useful for make animated GIF, so I suggest disabling it.

`Start delay` is when recording will start. So 0.5 second gives you enough time to move your cursor to the recording area before the recording starts.

![](http://i.imgur.com/1gqEF9t.png)

### Open FFmpeg options window and automatically download required FFmpeg file or locate it if you downloaded manually

Because FFmpeg file is around 30mb we not included it in ShareX setup file. But ShareX can automatically download latest version and extract it to Tools folder. This way you can easily download latest version of FFmpeg. If you try to record with FFmpeg, and it is not downloaded already then ShareX will ask if you want to automatically download it, so you don’t even need to open the FFmpeg options window to download it.

![](http://i.imgur.com/93uDO4E.png)

You can check: [[FFmpeg options]] for detailed info about FFmpeg settings.

### Now you are ready to start recording

Press the screen recording hotkey you set and select region. Recording will start after you select a region. You can press the same hotkey again or click on red tray icon to stop recording. If in the `After capture tasks` an upload option is selected then the video will be automatically uploaded to the selected file uploader.

![](http://i.imgur.com/qYRot5C.png)