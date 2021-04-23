The `System` class provides a few useful variables and functions, notably :

 - The `newLine` variable which determines the correct new line ending for the current running operating system. It is either \n for *nix-based systems or \r\n for Windows-based systems.
 - The `toolkitVersion` variable to determine the current JavaToolkit version. It is mostly served for compatibility purposes.
 - The errors-related variables, such as `logErrors`, `errorOccurred` and `showErrors`. They are self-explanatory.

As for the functions, the class provides two functions :
 - `isWindows()`, which simply determines whether the system is Windows-based or *nix-based. Used by the `newLine` variable.
 - `getDateAndTime()`, which returns the current date and time. Used by the `Errors` class when an internal JavaToolkit error happens, and if the `logErrors` variable is `true`.