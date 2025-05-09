# TLX4DPath 

This record is currently required because the RTL functions in TPath does not work properly for non-English Linux Systems:

This is the interface class function which you need to get paths  

```
  TLX4DPath = record
  public
    class function GetDesktopPath: string; static;
    class function GetDownloadsPath: string; static;
    class function GetPublicPath: string; static;
    class function GetDocumentsPath: string; static;
    class function GetMusicPath: string; static;
    class function GetPicturesPath: string; static;
    class function GetMoviesPath: string; static;
  end;

```

These are the functions of the interface class that you need to obtain system paths for the logged-in user. Please note that in cases where your application runs with root rights, no system paths are available.   

