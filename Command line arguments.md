### "filepath"

Uploads file.

### -multi or -m

Allows ShareX to load multiple instances. By default it is not possible to open more than one instance of ShareX.

### -portable or -p

Loads ShareX in portable mode. In portable mode, the application will create a folder (if it doesn't exist already) in its startup path to save configuration files and images.

### -sandbox

ShareX will open with default settings and won't save any settings (ApplicationConfig.json, HotkeysConfig.json, UploadersConfig.json, History.xml) in the hard disk.

### -silent or -s

Loads ShareX to tray without showing the main window.

### -clipboardupload

Performs clipboard upload as soon as ShareX opens.

### Using hotkey actions

You can use any hotkey actions as command line argument.

Example: `-ClipboardUpload`, `-RectangleRegion`, `-ScreenColorPicker` etc.

You can find full list of hotkey actions from `enum HotkeyType` in [here](https://github.com/ShareX/ShareX/blob/master/ShareX/Enums.cs).