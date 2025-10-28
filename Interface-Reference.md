# Project settings for Linux4D
 
## Compiler Conditionals

There is one compiler conditionals that shall be added into the project settings in the section _Building/Delphi Compiler_ in the row _Conditional Defines_:

* **$(FrameworkType)**: Because Delphi has no predefined compiler conditionals to distinguish between the Firemonkey and the VCL framework add the symbol $(FrameworkType) into the conditional defines list of the project settings. This enables the differentiation of the framework within the Linx4D/ExtendedLinux4D library.

# Unit LX4D.SystemInfo
## TLX4DSystemInfo Record

The following lines shows the relevant part of the interface of TLX4DSystemInfo:

```
  TLX4DSystemInfo = record
    class property RunWithRootRights: boolean;
    class property UserID: cardinal;
    class property UserName: string;
    class property UserIDs: TUserIDs read GetUserIDs;
    class property UserNamesWithUserID: TStringList read GetUserNamesWithUID;
    class function GetUser(UserID: cardinal; var User: TUser): boolean; static;
    class function GetUserList(OnlyInteractiveUsers: boolean = false): TUsers; static;

    class property Distribution: TDistribution;
    class property DistrubutionKindStr: string;

    class property Kernel: TKernel;
    class property CPU: TCPU;

    class property LanguagePretty: string;
    class property Language: string;
    class property Region: string;
    class property EncodingStr: string;
    class property Encoding: TEncoding;

    class property EnvironmentVariables: TStringList;

    class function ToJSON: TJSONObject; 
  end;
```

### User Related Information

The record provides information about the logged-in user.

The property `RunWithRootRights` flag is true if the application was started with root rights, e.g. if sudo is placed in front of the application within the bash command.

The property `UserID` contains the UID of the current logged-in user. In case of running with root rights this value is 0.

The property `UserName` contains the name of current user. In case of running with root rights the user name of logged-in user will returned even UID is 0.

The following lines shows the the record for getting the details of installed users in the system:

```
    TUser = record
      UserName: string;
      UserID: cardinal;
      GroupID: cardinal;
      RealName: string;
      HomeDirectory: string;
      ShellProgram: string;
      function IsInteractiveUser: boolean;
      function IsCurrentUser: boolean;
      function ToJSON: TJSONObject;
    end;
    TUsers = TList<TUser>;
    TUserIDs = TList<cardinal>;
```
Not all users are real _interactive_ users. The function _IsInteractiveUser_ informs if this user has an own home directory.
The function _IsCurrentUser_ informs if this is the current logged in user.

The property `UserNames` contains a string list of all installed users. You do not need to free this TStingList. Is is done by the TLX4DSystemInfo.

The property `UserIDs` contains a list UIDs of all installed users. You do not need to free this TUserIDs. Is is done by the TLX4DSystemInfo.

The property `UserNamesWithUserID` contains a string list as key-value pairs (UserName=UserID) of all installed users. You do not need to free this TStingList. Is is done by the TLX4DSystemInfo.

The function `GetUser(UserID: cardinal; var User: TUser): boolean` returns the details for a given UserID and returns true, if the UserID is valid.

the function `GetUserList(OnlyInteractiveUsers: boolean = false): TUsers;` returns the list of all registered users on the system. The flag `OnlyInteractiveUsers` allows to filter out users without a home folder.  

### Information about the linux distribution

The following types have been defined to structure this information.

```
  TDistributionKind = (Unknown, Ubuntu, Mint, Debian, RedHat, Fedora);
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

The property `Distribution` returns the type above. The `TDistributionKind` will be extended in the future to cover all relevant linux distributions.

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

The property `EncodingStr` informs about the used encoding of the Linux distribution. For modern Linux installation it is always UTF-8.
The property `Encoding` contains the corresponding class of `TEncoding`.

### Environment Variables

The property `EnvironmentVariables` returns the actualized list of all environment variables with their values in a key-value pair string list.

**Hint:** The value of a single environment variable can be retrieven with the function `GetEnvironmentVariable` from System.SysUtils.

### Helper function to get all system information as a JSON object

The class function `ToJSON` returns a TJSONObject with the relevant information of this record.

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

The paths are retrieved from the currently logged in user and are independent of whether the application is running with root privileges or in the standard user context. The class function names and their meaning are identical to the versions in System.IOUtils. 

## TLX4DFile Record

This class contains extensions of IOUtils.TFile that are required for handling files in Linux and assigning authorizations.

```
  TLX4DFile = record
   type
    TPermission = (Read, Write, Execute);
    TPermissions = set of TPermission;

    class function SetFilePermissions(const FilePath: string; User, Group, Other: TPermissions): boolean;
    class function MakeFileExecutable(const FilePath: string): boolean; 
    class function SetOwnerShip(const FilePath: string): boolean; 

    class function GetGIOInfo(const FilePath: string): TStringList;
    class function MarkFileTrusted(const FilePath: string): boolean; 
  end;
```

The `SetFilePermissions` class function allows you to set permissions for a file on a Linux system for user, group, and others.

The `MakeFileExecutable` class function allows you to grant execution rights to a file.  

The `SetOwnerShip` class function changes the owner of the file to the currently logged in user. 

In Linux, GIO (Gnome Input/Output) is a library that provides a virtual file system (VFS) API. It allows applications to access local and remote files using a single, consistent interface, essentially making it easier for developers to interact with different file systems.
The following two functions are only available in **ExtendedLinux4D**.

The `GetGIOInfo` class function allows to retrieve information about a file or location, including attributes like metadata and content type. 

The `MarkFileTrusted` class function allows you to set up the metadata for blocked files (e.g. files downloaded from the Internet) in order to use them subsequently.  

# Unit LX4D.NetInfo
## TLX4DNetInfo Record

The functionality of this class is only available in **ExtendedLinux4D**.

The `GetIPv4Addr` class function allows to retrieve the list of IP adresses in version 4 of all network adapters.

The `GetIPv6Addr` class function allows to retrieve the list of IP adresses in version 6 of all network adapters.

# Unit LX4D.CmdLine
## TLX4DCmdLine Record

Most of the functions in the following record is only available in **ExtendedLinux4D**.

```
  TLX4DCmdLine = record
  public type
    TCmdOption = (RunWithRootPrivileges, CatchStdError, TrimLine);
    TCmdOptions = set of TCmdOption;
    TOnNewLine = reference to procedure(InNotOut: boolean; const Line: string);
    TOnCommandTerminated = reference to procedure(Success: boolean; const Error: string);
  public
    class function AppIsTerminated: boolean; 

    class function StartCommand(const Command: string; RunWithRootPrivileges: boolean = false): boolean;

    class function ExecuteCommandLineSynch(const Command: string;
      Options: TCmdOptions = []): TStringList; overload; 
    class function ExecuteCommandLineSynch(const Command: string; OnNewLine: TOnNewLine;
      Options: TCmdOptions = []): boolean; overload; 

    class procedure ExecuteCommandLineAsynch(const Command: string; OnNewLine: TOnNewLine;
      OnCommandTerminated: TOnCommandTerminated; Options: TCmdOptions = []); 

    class function ExecuteBashFileSynch(const BashFile: string;
      Options: TCmdOptions = []): TStringList; overload;
    class function ExecuteBashFileSynch(const BashFile: string; OnNewLine: TOnNewLine;
      Options: TCmdOptions = []): boolean; overload; 

    class procedure ExecuteBashFileAsynch(const BashFile: string; OnNewLine: TOnNewLine;
      OnCommandTerminated: TOnCommandTerminated; Options: TCmdOptions = []); 
  end;
```

The function `AppIsTerminated` returns for an FMX Linux GUI App the value true if the application is already terminated. This can be used to ensure that background threads will terminate fastly when the application was closed. For console applications this method returns always false.

The methode `StartCommand` allows to start a shell command or to launch a application. There is an option to run the command with  root provileges. 

The methode `ExecuteCommandLineSynch(const Command: string; Options: TCmdOptions = []): TStringList;` allows a command to be executed blocking and returns the standard output as a string list. The following options are taken into account:
* RunWithRootPrivileges: The command requires root provileges. The operating system decides whether the user must enter their password. This is always the case for the first call.
* CatchStdError: This flag controls whether error messages on the standard error output should also be added to the result or not.
* TrimLine: This function enables the elimination of fill characters before and after text in a line. This can be used to simplify a parser that analyzes the output.

The overloaded methode `ExecuteCommandLineSynch(const Command: string; OnNewLine: TOnNewLine; Options: TCmdOptions = []): boolean;` offers an alternative interface. Instead of a string list, this function returns true if the command could be executed without errors. When a new line is received from the standard output, the call back function `OnNewLine` is called, with which the return of the command can be continuously analyzed.

The methode `ExecuteCommandLineAsynch(const Command: string; OnNewLine: TOnNewLine; OnCommandTerminated: TOnCommandTerminated; Options: TCmdOptions = []);` allows to start a command in a background thread. When receiving a line from the standard output, the call back function `OnNewLine` is called. At the end of the command execution the call back method `OnCommandTerminated` is called and informs with a flag if the command was successfully processed. In failure case the failure message will be returned a second parameter of `TOnCommandTerminated`.

The class functions/methods `ExecuteBashFileSynch/Asynch` executes a bash script file. In a first step the method checks if this file exists. Otherwise a `ELX4DCmdLine` exception wqill be throwed.

# Unit LX4D.PackageManager
## TLX4DPackageManager Record


The functionality of the following record is only available in **ExtendedLinux4D**.

```
  TLX4DPackageManager = record
  public type
    TOnPackageInstalled = reference to procedure(const PackageName: string; Success: boolean; const Error: string);
  public
    class function GetLinuxInstallerCommand: string; 
    class function GetInstalledPackages: TStringList; 
    class procedure InstallPackage(const PackageName: string; OnPackageInstalled: TOnPackageInstalled; 
      OnLog: TLX4DCmdLine.TOnNewLine = nil); 
    class procedure UpdatePackageInstaller(OnPackageInstallerUpdated: TOnPackageInstalled;
      SingleStep: boolean = true; OnLog: TLX4DCmdLine.TOnNewLine = nil);
    class procedure UpdatePackageInstallerAndInstallPackagesInSingleStep(const PackageNames: TStringList;
      OnPackageInstallerUpdatedAndAllPackageInstalled: TOnPackageInstalled; OnLog: TLX4DCmdLine.TOnNewLine = nil);
  end;
```
The function `GetLinuxInstallerCommand` informs about the package manager application name and depends on the running Linux distribution.

The function `GetInstalledPackages` returns the list of the installed packages on running Linux system.

The function `InstallPackage` enables the asynchronous installation of a new package. When the installation is complete or an error occurs, the callback procedure `OnPackageInstalled` is called with the package name, a flag if the installation was successful and an error message if not. The caller must ensure that the ordered packages are not installed yet.

The function `UpdatePackageInstaller` updates the package installer and all installed packages either in one or 3 steps.

The function `UpdatePackageInstallerAndInstallPackagesInSingleStep` combines the updates of package installer together with the installation of a list of packages. The caller must ensure that the ordered packages are not installed yet.

   