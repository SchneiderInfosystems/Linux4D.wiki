# Unit LX4D.IOUtils
## TLX4DPath Record 

This record is currently required because the RTL functions in TPath does not work properly for non-English Linux Systems.
If you only work with English Linux systems, the TPath methods from System.IOUtils are best suited. 

The following lines shows the relevant part of the interface of TLX4DPath: 

```
  TLX4DPath = record
  public
    class function GetDesktopPath: string; 
    class function GetDownloadsPath: string; 
    class function GetPublicPath: string; 
    class function GetDocumentsPath: string; 
    class function GetMusicPath: string; 
    class function GetPicturesPath: string; 
    class function GetMoviesPath: string; 
  end;

```

These are the functions of the interface class that you need to obtain system paths for the logged-in user. Please note that in cases where your application runs with root rights, no system paths are available.

**Hint:** The commercial library offers also a solution for situations with root privileges.

# Unit LX4D.SystemInfo
## TLX4DSystemInfo Record

The following lines shows the relevant part of the interface of TLX4DSystemInfo:

```
  TLX4DSystemInfo = record
    class property RunWithRootRights: boolean;
    class property UserID: cardinal;
    class property UserName: string;

    class property Distribution: TDistribution;
    class property DistrubutionKindStr: string;

    class property Kernel: TKernel;
    class property CPU: TCPU;

    class property LanguagePretty: string;
    class property Language: string;
    class property Region: string;
    class property Encoding: string;

    class function ToJSON: string; 
  end;
```

### User Related Information

The record provides information about the logged-in user.

The property ```RunWithRootRights``` flag is true if the application was started with root rights, e.g. if sudo is placed in front of the application within the bash command.

The property ```UserID``` contains the UID of the current logged-in user. In case of running with root rights this value is 0.

The property ```UserName``` contains the name of current user. In case of running with root rights the user name of logged-in user will returned even UID is 0.

### Information about the linux distribution

The following types have been defined to structure this information.

```
  TDistributionKind = (Unknown, Ubuntu, Debian, RedHat, Fedora);
  TDistribution = record
    Kind: TDistributionKind;
    ID: string;
    BaseID: string;
    CodeName: string;
    PrettyName: string;
    Release: double;
    Details: TStringList;
    SourceFile: string;
  end;
```

The property `Distribution` returns the type above.

The property `DistributionKindStr` returns a string for the type `TDistributionKind`.

### Information about the Kernel
    
The following types have been defined to structure this information.

```
  TKernel = record
    SystemName: string;
    NodeName: string;
    Release: string;
    Machine: string;
    function PrettyName: string;
  end;
```

The property `Kernel` returns the type above.

### Information about the CPU
    
The following types have been defined to structure this information.
```
  TCPU = record
    ModelName: string;
    VendorID: string;
    CPUMHz: Double;
    LogicalCores: Integer;
    FPU: boolean;
    CacheSize: string;
    Details: TStringList;
    function PrettyName: string;
  end;
```

The property `CPU` returns the type above.

### Information about the Installed Language and the Encoding Type

The property `LanguagePretty` returns a human-readable string with information about the language and the language region.
E.g. _"English (United States)"_ or _"English (United Kingdom)"_ or _"German (Germany)"_ or _"German (Switzerland)"_ or many others.

The property `Language` returns the abbreviation of the installed language.

The property `Region` returns the abbreviation of the installed region.

The property `Encoding` informs about the used encoding of the Linux distribution. For modern Linux installation it is always UTF-8.

### Helper function to get this information as a JSON object

The function `ToJSON` returns a string with the relevant information of this record.

