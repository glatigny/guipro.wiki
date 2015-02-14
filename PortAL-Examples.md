## Open an url
You can select the browser you want to launch:
```XML
<app name="Guipro Website" exe="%programfiles%\Mozilla Firefox\firefox.exe" param="-url &quot;http://obsidev.github.io/guipro/&quot;"/> 
```
Or you can use the default browser to open the URL thanks to the Shell.
```XML
<app name="Guipro Website" exe="http://obsidev.github.io/guipro/" shell="true"/> 
```

## Open file using his default application
```XML
<app name="Work" exe="%mydocs%\work\in_progress.ods" shell="true"/> 
```

## Use an accelerator
```XML
<app name="Notepad" exe="%win%\notepad.exe"/>
<app name="&amp;Notepad++" exe="%programfiles%\notepad++\notepad++.exe"/>
```
Thanks to the accelerator, when the menu is open, if you press the `n` key, it will launch Notepad++ and not Notepad.

## Handling special parameters
Sometimes, applications must have the application filename for the first parameter.
Example with "putty" (a ssh client). The special key "mail" will start putty with a parameter in order to load a configuration. 
```XML
<app key="LAUNCH_MAIL" mod="None" name="Putty" exe="%programfiles%\putty\putty.exe" param="putty.exe -load &quot;server&quot;"/>
```

## Open the Control Panel
```XML
<app name="ctrl panel" exe="%win%\explorer.exe" param="::{20D04FE0-3AEA-1069-A2D8-08002B30309D}\::{21EC2020-3AEA-1069-A2DD-08002B30309D}"/> 
```