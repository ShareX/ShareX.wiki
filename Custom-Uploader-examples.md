###This page will replace with:

###https://github.com/ShareX/CustomUploaders

***

You can copy [JSON](https://en.wikipedia.org/wiki/JSON) code from here and in "Destination settings -> Custom uploaders" tab press "Import -> From clipboard" button to import them.

These example custom uploader codes can be useful to learn how to use [[Custom Uploader]].

### [imgur.com](http://imgur.com)

```json
{
  "Name": "imgur.com",
  "RequestType": "POST",
  "RequestURL": "http://imgur.com/upload",
  "FileFormName": "Filedata",
  "Arguments": {},
  "ResponseType": "Text",
  "RegexList": [
    "\"hash\":\"(.+?)\""
  ],
  "URL": "http://imgur.com/$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [bpaste.net](https://bpaste.net)

```json
{
  "Name": "bpaste.net",
  "RequestType": "POST",
  "RequestURL": "https://bpaste.net/",
  "FileFormName": "",
  "Arguments": {
    "code": "$input$",
    "lexer": "text",
    "expiry": "never"
  },
  "ResponseType": "RedirectionURL",
  "RegexList": [],
  "URL": "",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [tinyurl.com](http://tinyurl.com)

```json
{
  "Name": "tinyurl.com",
  "RequestType": "GET",
  "RequestURL": "http://tinyurl.com/create.php",
  "FileFormName": "",
  "Arguments": {
    "url": "$input$"
  },
  "ResponseType": "Text",
  "RegexList": [
    "<blockquote><b>(http://.+?)</b><div"
  ],
  "URL": "$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [pomf.se](http://pomf.se)

```json
{
  "Name": "pomf.se",
  "RequestType": "POST",
  "RequestURL": "http://pomf.se/upload.php",
  "FileFormName": "files[]",
  "Arguments": {},
  "ResponseType": "Text",
  "RegexList": [
    "\"url\":\"(.+?)\""
  ],
  "URL": "http://a.pomf.se/$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [hizliresim.com](http://hizliresim.com)

```json
{
  "Name": "hizliresim.com",
  "RequestType": "POST",
  "RequestURL": "http://hizliresim.com/upload.php",
  "FileFormName": "local_files[]",
  "Arguments": {},
  "ResponseType": "Text",
  "RegexList": [
    "\\[img\\](?<url>.+)\\[/img\\]\\[/url\\]\">"
  ],
  "URL": "$1,url$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [cubeupload.com (Anonymous)](http://cubeupload.com)

```json
{
  "Name": "cubeupload.com Anonymous",
  "RequestType": "POST",
  "RequestURL": "http://cubeupload.com/upload_json.php",
  "FileFormName": "fileinput[0]",
  "Arguments": {
    "userHash": "false",
    "userID": "false"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"file_name\":\"(.+?)\""
  ],
  "URL": "http://i.cubeupload.com/$1,1$",
  "ThumbnailURL": "http://i.cubeupload.com/t/$1,1$",
  "DeletionURL": ""
}
```

### [cubeupload.com (User)](http://cubeupload.com)

```json
{
  "Name": "cubeupload.com User",
  "RequestType": "POST",
  "RequestURL": "http://cubeupload.com/upload_json.php",
  "FileFormName": "fileinput[0]",
  "Arguments": {
    "userHash": "Your user hash here",
    "userID": "Your user ID here"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"file_name\":\"(.+?)\"",
    "\"user_name\":\"(.+?)\""
  ],
  "URL": "http://u.cubeupload.com/$2,1$/$1,1$",
  "ThumbnailURL": "http://u.cubeupload.com/$2,1$/t/$1,1$",
  "DeletionURL": ""
}
```

### [puush.me](http://puush.me)

```json
{
  "Name": "puush.me",
  "RequestType": "POST",
  "RequestURL": "https://puush.me/api/up",
  "FileFormName": "f",
  "Arguments": {
    "k": "YOUR API KEY",
    "z": "poop"
  },
  "ResponseType": "Text",
  "RegexList": [
    "(?<=,)(.+?)(?=,)"
  ],
  "URL": "$1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [dpaste.com](http://dpaste.com)

```json
{
  "Name": "dpaste.com",
  "RequestType": "POST",
  "RequestURL": "http://dpaste.com/api/v2/",
  "FileFormName": "",
  "Arguments": {
    "content": "$input$",
    "expiry_days": "365"
  },
  "ResponseType": "RedirectionURL",
  "RegexList": [],
  "URL": "",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [coinurl.com](https://coinurl.com)

```json
{
  "Name": "coinurl.com",
  "RequestType": "GET",
  "RequestURL": "https://coinurl.com/api.php",
  "FileFormName": "",
  "Arguments": {
    "uuid": "YOUR_UUID_HERE",
    "url": "$input$"
  },
  "ResponseType": "Text",
  "RegexList": [],
  "URL": "",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [Stikked](https://github.com/claudehohl/Stikked)

```json
{
  "Name": "Stikked",
  "RequestType": "POST",
  "RequestURL": "http://paste.scratchbook.ch/api/create",
  "FileFormName": "",
  "Arguments": {
    "text": "$input$",
    "private": "1",
    "lang": "text"
  },
  "ResponseType": "Text",
  "RegexList": [],
  "URL": "",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [Sticky Notes](http://sayakb.github.io/sticky-notes/pages/home)

```json
{
  "Name": "Stick Notes",
  "RequestType": "POST",
  "RequestURL": "https://paste.kde.org/api/json/create",
  "FileFormName": "",
  "Arguments": {
    "data": "$input$",
    "language": "text",
    "title": "Test",
    "private": "true",
    "expire": "31536000"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"id\": *\"(.+)\"",
    "\"hash\": *\"(.+)\""
  ],
  "URL": "https://paste.kde.org/$1,1$/$2,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [uploadpie.com](http://uploadpie.com)

```json
{
  "Name": "uploadpie.com",
  "RequestType": "POST",
  "RequestURL": "http://uploadpie.com",
  "FileFormName": "uploadedfile",
  "Arguments": {
    "upload": "1",
    "expire": "4"
  },
  "ResponseType": "Text",
  "RegexList": [
    "value=\"(.+?)\""
  ],
  "URL": "$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [upl.io](http://upl.io)

```json
{
  "Name": "upl.io",
  "RequestType": "POST",
  "RequestURL": "http://upl.io",
  "FileFormName": "file",
  "Arguments": {},
  "ResponseType": "Text",
  "RegexList": [],
  "URL": "",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [lookpic.com](http://lookpic.com)

```json
{
  "Name": "lookpic.com",
  "RequestType": "POST",
  "RequestURL": "http://lookpic.com/upload.php",
  "FileFormName": "image",
  "Arguments": {},
  "ResponseType": "Text",
  "RegexList": [
    "value='<a href=\"(.+?)\".+<img src=\"(.+?)\""
  ],
  "URL": "$1,1$",
  "ThumbnailURL": "$1,2$",
  "DeletionURL": ""
}
```

### [uguu.se](http://uguu.se)

```json
{
  "Name": "uguu.se",
  "RequestType": "POST",
  "RequestURL": "http://uguu.se/api.php?d=upload",
  "FileFormName": "file",
  "Arguments": {
    "name": "",
    "randomname": ""
  },
  "ResponseType": "Text",
  "RegexList": [],
  "URL": "",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [maxfile.ro](https://maxfile.ro)

```json
{
  "Name": "maxfile.ro",
  "RequestType": "POST",
  "RequestURL": "https://maxfile.ro/static/upload.php",
  "FileFormName": "files[]",
  "Arguments": {},
  "ResponseType": "Text",
  "RegexList": [
    "\"url\":\"(.+?)\""
  ],
  "URL": "https://d.maxfile.ro/$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [anoxy.se](http://anoxy.se)

```json
{
  "Name": "anoxy.se",
  "RequestType": "POST",
  "RequestURL": "http://anoxy.se/ajax/upload/process_uploads.php",
  "FileFormName": "file[0]",
  "Arguments": {},
  "ResponseType": "Text",
  "RegexList": [
    "\"id\":(\\d+)?,"
  ],
  "URL": "http://anoxy.se/download.php?id=$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [waa.ai](https://waa.ai)

```json
{
  "Name": "waa.ai",
  "RequestType": "POST",
  "RequestURL": "https://api.waa.ai/shorten",
  "FileFormName": "",
  "Arguments": {
    "url": "$input$"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"short_code\":\"(.+?)\""
  ],
  "URL": "https://waa.ai/$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [lut.im](https://lut.im)

```json
{
  "Name": "lut.im",
  "RequestType": "POST",
  "RequestURL": "https://lut.im/",
  "FileFormName": "file",
  "Arguments": {
    "format": "json",
    "delete-day": "0",
    "first-view": "0"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"short\":\"(?<short>\\w+\\/\\w+)\"",
    "\"token\":\"(?<token>\\w+)\"",
    "\"real_short\":\"(?<real_short>\\w+)\""
  ],
  "URL": "https://lut.im/$1,short$",
  "ThumbnailURL": "",
  "DeletionURL": "https://lut.im/d/$3,real_short$/$2,token$"
}
```

### [vid.me](https://vid.me)

```json
{
  "Name": "vid.me",
  "RequestType": "POST",
  "RequestURL": "https://api.vid.me/video/upload",
  "FileFormName": "filedata",
  "Arguments": {
    "private": "true"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"url\":\"(?<code>\\w+)\""
  ],
  "URL": "https://vid.me/$1,code$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [zippyshare.com](http://zippyshare.com)

```json
{
  "Name": "zippyshare.com",
  "RequestType": "POST",
  "RequestURL": "http://www40.zippyshare.com/upload",
  "FileFormName": "file_0",
  "Arguments": {
    "private": "true"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\\/v\\/(?<code>\\w+)\\/file\\.html"
  ],
  "URL": "http://www40.zippyshare.com/v/$1,code$/file.html",
  "ThumbnailURL": "http://www40.zippyshare.com/thumb/$1,code$/file.html",
  "DeletionURL": ""
}
```

### [1339.cf](http://1339.cf)

```json
{
  "Name": "1339.cf",
  "RequestType": "POST",
  "RequestURL": "http://1339.cf/upload.php",
  "FileFormName": "files[]",
  "Arguments": {},
  "ResponseType": "Text",
  "RegexList": [
    "\"url\":\"(.+?)\""
  ],
  "URL": "http://a.1339.cf/$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [teknik.io (File upload)](https://teknik.io)

```json
{
  "Name": "teknik.io File upload",
  "RequestType": "POST",
  "RequestURL": "https://api.teknik.io/upload/post",
  "FileFormName": "file",
  "Arguments": {
    "get_delete_key": "yes"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"delete_key\":\"(?<delKey>\\w+)\"",
    "\"name\":\"(?<name>\\w+\\.\\w+)\""
  ],
  "URL": "https://u.teknik.io/$2,name$",
  "ThumbnailURL": "",
  "DeletionURL": "https://u.teknik.io/$2,name$/$1,delKey$"
}
```

### [teknik.io (Pastebin)](https://teknik.io)

```json
{
  "Name": "teknik.io Pastebin",
  "RequestType": "POST",
  "RequestURL": "https://api.teknik.io/paste",
  "FileFormName": "",
  "Arguments": {
    "code": "$input$",
    "password": "",
    "title": "%unix"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"id\":(?<id>\\d+)"
  ],
  "URL": "https://p.teknik.io/$1,id$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```

### [someimage.com](https://someimage.com)

```json
{
  "Name": "someimage.com",
  "RequestType": "POST",
  "RequestURL": "https://someimage.com/api/2/image/upload",
  "FileFormName": "file",
  "Arguments": {
    "apikey": "FA424427F03624EC6FE8CFCAD5127C7D",
    "familysafe": "1"
  },
  "ResponseType": "Text",
  "RegexList": [
    "\"imageid\":\"(.+?)\""
  ],
  "URL": "http://someimage.com/$1,1$",
  "ThumbnailURL": "",
  "DeletionURL": ""
}
```