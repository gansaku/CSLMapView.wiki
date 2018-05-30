CSLMapView now supports a set of command line parameters that specify how it behaves when it starts. 

Ex.
```Batchfile
>start /w cslmapview.exe foo.cslmap.gz -output foo.png -silent
```

## Options
### Automation
Option|Parameters|Meaning
---|---|---
-input|*fileName*|Loads specified cslmap file. If this is the first parameter, -input can be omitted<br>`cslmapview foo.cslmap` is same as `cslmapview -input foo.cslmap`.
-output|*fileName*|Writes map image to file. It should be specified with -input option, otherwise you'll get blank image file. All of png, jpeg, bmp and svg formats are supported.
-silent| |Option for batch execution. Gui opens with minimized and shutdowns after execution. Since cslmapview.exe returns control to the shell when it is started up, wait for completion with `start /W` (cmd.exe) or `Start-Process -Wait` (PowerShell) when writing batch processing.
-area|*x1*,*y1*,*x2*,*y2*|Adds print area. Coordinates must be specified from 0.0 to 1.0 range. For example<br> `cslmapview -area 0.333333,0.333333,0.666667,0.666667` Four numbers must be given as one argument. If you would like to insert space use double quotes as `cslmapview -area "0.25, 0.25, 0.75, 0.75"`

### Program Configuration
Option|Parameters|Meaning
---|---|---
-locale|*localeName*|Sets UI's language. For example: `cslmapview -locale zh-CN`
-log|**debug**\|**info**|For debugging use.