Welcome to the FolderCompare wiki!
# How to start

Build the application in the IDE of your choice and start it as any other Java application from `Terminal` or `Command Prompt`:
```shell
java -jar FolderCompare.jar
```
Above command works if Java executable is on the system path and the command is executed within the parent folder of the application. If necessary specify absolute path for the application.
The application works in the browser, the default port is `2222` and it can be changed in the `application.properties` before building the application.
It can be accessed on the same computer by specifying the port:
```shell
http://localhost:2222/
```
## Comparing folders
The application will list the root directories which is a starting point. Cookies are used to save the last selected paths and continue where the user left off.
The image below shows the UI. It looks similar to some desktop file managers. There are two sides for listing individual paths (absolute path marked 1 on the left side). Far right from the path line is the Up button which moves to parent directory. 
There is a switch which enables synchronized browsing on both sides, which can be turned off in order to select different paths (marked 2). It is used to speed up the browsing.
The Compare Dir button performs the comparison between the contents of the selected paths on both sides. The same files/folders remain grey while different files/folders are marked red, as well as extra files which are paired with an empty space for visual distinguishment.

![Initial screen](https://github.com/dejanstojanovich/FolderCompare/blob/main/readme/Folder_compare1.png)

## Comparing files
If the file has the allowed size and extension specified in the `application.properties` under:
```shell
#define the list of extensions as CSV without the dot (.), comment out to allow all extensions
diff.extensions=txt,java,css,html,php,log,js
#define maximum size of the file to be displayed and compared, 3MB is default
#acceptable units are B, KB, MB, GB, TB
diff.allowedDiffSize=3MB
```

then hovering over the file item will change the pointer to diff icon ![Diff icon](https://github.com/dejanstojanovich/FolderCompare/blob/main/readme/logo.png)