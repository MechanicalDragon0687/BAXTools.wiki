
#### Troubleshooting
 * No animation plays
    * You failed to put any `.bax` files into the `SD:/bax/` folder
    * You did not move Luma3ds's `boot.firm` to `SD:/bax/` and put `Bax.firm` in SD root as `boot.firm`
    * You dont actually have CFW
 * Bax file is not created
    * Open the .bat files in notepad and add `Pause` as an additional line. 
      * When running the script, it will pause at the end to show you any errors.
 * FS_DIROPEN error occurs when booting the 3ds
    * You do not have a `bax` folder on SD root