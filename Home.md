Welcome to the CtoPas wiki!

Several header file converters are available for C to Delphi conversion. These converters are easy to use, but guess about some data types and subroutine parameter types. The CToPas converter instead is based on some concrete compiler, to be supplied by the user, and shall also allow to convert entire libraries or programs from C to Delphi.

This project consists of loosely coupled modules, which also can be used independently. Eventually the project will be split into Delphi packages later. The front end part consists of a C scanner and preprocessor (uScanC), parser (uParseC), meta file reader and writer (uTablesC), and a general (uTranslator) and Pascal back end module (uToPas). A GUI has been added (fScanLog) for quick exploration and use as a header file translator. The user interface is not restricted to a GUI, see the hooks in uUI.

Please download a release package first, it contains documentation and configuration files which are required for efficient use of the converter.

## The C Front End
The scanner, preprocessor and parser implement a full C compiler front end, emulating various C compiler (MSVC, C++Builder, gcc). The related settings and header search path can be specified in configuration files, using C syntax and special pragmas. **ToDo:** The configuration files reside in the program data directory, which should be made available in addition to the source files.   
The preprocessor can generate preprocessed files in traditional (*.i) and augmented (*.l) format.   
The parser creates internal tables for Globals and further scopes (namespaces).

An extension for C++ is not intended, due to the incompatible class models, and because C++Builder can be used for that purpose.

## Meta Files
The parsed input can be stored in a meta file format, that allows to debug the front end, and can be read by any subsequent processing tool. The syntax is LL(1) and close to Delphi declaration syntax (var/const/type...).

## Pascal Output
One or more units can be created, depending on the project type (program, library). The C data types are converted into Delphi data types, based on the selected compiler definitions. Efforts were made to distinguish between Byte and Char types, which can not normally be distinguished in C.   
Since Delphi is case insensitive, a dupe count is appended to conflicting names.