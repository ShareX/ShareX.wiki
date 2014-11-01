## What you need to know for be able to translate?

* Unfortunately you must be knowing how to use Visual Studio because we are using .NET default translation support which is not easily translatable from its [resx](http://msdn.microsoft.com/en-us/library/ekyft91f(v=VS.90).aspx) (xml) file and you need to use Visual Studio extension for translation.
* Knowing how to use GitHub so you can pull/push translations.
* Having decent English knowledge.
* Having good understanding of ShareX settings, so when translating you won't translate it wrongly.
* And lastly you must have good patience because translation can take long time and can be boring. So it is better for you to not waste your time if you gonna give up in middle of translation.

## How to start translating?

Best way would be to contact us using [web site](http://getsharex.com) contact form and after that using messenger to contact further because probably you gonna have a lot of questions to ask when translating.

We using this Visual Studio extension when translating to other languages: [ResXManager](https://visualstudiogallery.msdn.microsoft.com/3b64e04c-e8de-4b97-8358-06c73a97cc68)

Screenshot of it:

[![](http://i.imgur.com/QdtWMCPm.jpg)](http://i.imgur.com/QdtWMCP.png)

So you just need to use this extension and set columns to your language.

When committing you must make sure only your language files committed like if you translating to Turkish then only file.tr.resx files should be committed not file.resx because English translation file should never be changed.

"Properties\Resources.resx" files contains hard coded string translations which means these texts used in codes not in form designer.

Some fields not require translation like this:

[![](http://i.imgur.com/UM5N69Dm.jpg)](http://i.imgur.com/UM5N69D.png)

I mark them as "Invariant" in extension which makes them gray. But sometimes when I edit form in Visual Studio form designer these "Invariant" fields can get removed automatically and there is no solution for it.

There can be situations when your translation text can stay behind or front another control because we designing our UI we not thinked about translation. I still tried to make majority of UI friendly for dynamic text size but if in your language one text is like 4x bigger than English text then in some places problems can happen. In this situations you can tell me that in messenger so I can try to change UI to fit your translation or optionally you can try to find shorter translation because translation not need to be 1 to 1 same as long as it is understandable. If I were to make UI from scratch then I would make UI more friendly for multi languages but it is too late now.

## How .NET translation support works?

**Note: These info never required for translators but still writing these in case you wondering how it works.**

When you set "Localizable" property "True" in form then default (English) resx file will be automatically created for that form. All controls text, position, size etc. fields will be automatically created in this default resx file.

After that when we add new control to form, resx field of it automatically created. When we update text on any control also its resx field automatically updating too. So we don't need to add each controls translations manually. Even position and size of control can be updated in resx file like one language can have more bigger size control than other language for be able to fit properly, otherwise inheriting default resx control size and positions.

We using Resharper for be able to move hard coded strings to resources file with one click because it can't be automated.