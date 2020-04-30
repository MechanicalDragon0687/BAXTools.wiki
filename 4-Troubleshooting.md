
#### Troubleshooting
 * No animation plays
    * You failed to put any `.bax` files into the `SD:/bax/` folder
    * You don't actually have CFW
 * `.bax` file is not created when running the script
    * Open the .bat files in notepad and add `Pause` as an additional line. 
      * When running the script, it will pause at the end to show you any errors.
    * Files cannot have spaces in their names/paths. Make sure to replace any spaces with _
 * FS_DIROPEN error occurs when booting the 3ds
    * You do not have a `bax` folder on SD root