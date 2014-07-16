##How to create uploader

Best way to understand how to make uploader is checking example uploader classes and doing right click "Find All References" in class name etc. There is many example uploaders and you can probably copy paste majority of codes from them and understand how things works.

In UploadersLib project create uploader class file in folder according to uploader type (ImageUploaders, TextUploaders, FileUploaders, URLShorteners).

```
namespace UploadersLib.FileUploaders
{
    public sealed class AmazonS3 : FileUploader
    {
    ...
    }
}
```

Check other uploader classes to know how to do upload etc.

```
    public override UploadResult Upload(Stream stream, string fileName)
    {
    ...
    }

```

After uploader class is ready, add uploader name to UploadersLib/Enum.cs (ImageDestination, TextDestination, FileDestination, UrlShortenerType)

```
    [Description("File uploaders"), DefaultValue(FileDestination.Dropbox)]
    public enum FileDestination
    {
    ...
        [Description("Amazon S3")]
        AmazonS3,
    ...
    }
```

In ShareX/UploadTask.cs have these methods to do upload: UploadImage, UploadText, UploadFile, ShortenURL, ShareURL. Inside this methods have switch(destination enum) statements and you need to create instance of your uploader there.

```
switch (fileDestination)
{
    ...
    case FileDestination.AmazonS3:
        fileUploader = new AmazonS3(Program.UploadersConfig.AmazonS3Settings);
        break;
    ...
}
```

You can store uploader settings in UploadersLib/UploadersConfig.cs which is accessible with Program.UploadersConfig.YourSettingName in ShareX project.

```
public class UploadersConfig : SettingsBase<UploadersConfig>
{
    ...
    // Amazon S3

    public AmazonS3Settings AmazonS3Settings = new AmazonS3Settings()
    {
        ObjectPrefix = "ShareX/%y/%mo",
        UseReducedRedundancyStorage = true
    };
    ...
}
```

Your uploader will be useable in ShareX now.