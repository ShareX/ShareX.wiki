##Code formatting

We are using [CodeMaid](http://www.codemaid.net/) for code formatting. You can import our project settings from [here](https://github.com/ShareX/ShareX/blob/master/CodeMaid.settings). When you press ``Ctrl + S`` to save current file, it will automatically format codes before saving.

**Tab spacing:** 4 spaces

**New line:** CR + LF (Windows)

##How to create a new uploader

Best way to understand how to make a new uploader is by going through existing uploader classes and doing right click "Find All References" in class name etc. There are many example uploaders and you can probably copy paste majority of codes from them and understand how things works.

In UploadersLib project, create a new uploader class file in the folder according to uploader type (ImageUploaders, TextUploaders, FileUploaders, URLShorteners). Inherit uploader according to uploader type (ImageUploader, TextUploader, FileUploader, URLShortener).

```C#
namespace UploadersLib.FileUploaders
{
    public sealed class AmazonS3 : FileUploader
    {
        ...
        public override UploadResult Upload(Stream stream, string fileName)
        {
            ...
        }
    }
}
```

After uploader class is ready, add uploader name to `UploadersLib/Enum.cs` (ImageDestination, TextDestination, FileDestination, UrlShortenerType)

```C#
[Description("File uploaders"), DefaultValue(FileDestination.Dropbox)]
public enum FileDestination
{
    ...
    [Description("Amazon S3")]
    AmazonS3,
    ...
}
```

In `ShareX/UploadTask.cs` have these methods to do upload: UploadImage, UploadText, UploadFile, ShortenURL, ShareURL. Inside these methods have switch(destination enum) statement and you need to create instance of your uploader there.

```C#
switch (fileDestination)
{
    ...
    case FileDestination.AmazonS3:
        fileUploader = new AmazonS3(Program.UploadersConfig.AmazonS3Settings);
        break;
    ...
}
```

You can store uploader settings in `UploadersLib/UploadersConfig.cs` which is accessible with `Program.UploadersConfig.YourSettingName` in ShareX project.

```C#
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

If config need to be set by user then in `UploadersLib/Forms/UploadersConfigForm.cs` form create new tab for your uploader. You can use `Config` variable for be able to reach your uploader settings.

```C#
public void LoadSettings(UploadersConfig uploadersConfig)
{
    ...
    // Amazon S3
    
    txtAmazonS3AccessKey.Text = Config.AmazonS3Settings.AccessKeyID;
    txtAmazonS3SecretKey.Text = Config.AmazonS3Settings.SecretAccessKey;
    ...
}
...
private void txtAmazonS3AccessKey_TextChanged(object sender, EventArgs e)
{
    Config.AmazonS3Settings.AccessKeyID = txtAmazonS3AccessKey.Text;
}

private void txtAmazonS3SecretKey_TextChanged(object sender, EventArgs e)
{
    Config.AmazonS3Settings.SecretAccessKey = txtAmazonS3SecretKey.Text;
}
```