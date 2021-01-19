Welcome to the FolderCompare wiki!
# How to start

Build the application in the IDE of your choice and start it as any other Java application from `Terminal` or `Command Prompt`:
```shell
java -jar FolderCompare.jar
```
Above command works if Java executable is on the system path and the command is executed within the parent folder of the application. If necessary specify absolute path for the application.
The application works in the browser, the default port is `2222` and it can be changed in the [application.properties](https://github.com/dejanstojanovich/FolderCompare/blob/main/src/main/resources/application.properties) before building the application.
It can be accessed on the same computer by specifying the port:
```shell
http://localhost:2222/
```
If the application is run on a different computer, replace localhost with the appropriate IP address and add it to the `application.properties` parameter `diff.allowedClients` list.

## Comparing folders
The application will initially list the root directories as is a starting point. Cookies are used to save the last selected paths in order to continue where the user left off.
The image below shows the UI. It looks similar to some desktop file managers. There are two sides for listing individual directory paths (absolute path marked 1 on the left side). Far right from the directory path line is the `Up` button which moves to the parent directory. 

Middle switch (marked 2) enables synchronized browsing on both sides. It can be turned off in order to select different paths on both sides. It is usually used to speed up the browsing to the desired path.

Typing a key on the keyboard will filter the directory listing and show only files and folders whose name starts with the typed key. It can be used for easier selection, especially when many items are listed. Typing `Escape` will reset the listing.

The `Compare Dir` button performs the comparison between the contents of the selected paths on both sides. The same files/folders remain grey while different files/folders are marked red, as well as extra files which are paired with an empty space for visual distinguishment.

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

then hovering over the file item will change the pointer to diff icon ![Diff icon](https://github.com/dejanstojanovich/FolderCompare/blob/main/readme/logo.png). This is used to select the file for comparison on the left and on the right side which is confirmed by top alert message.

When both files are selected, switching to second tab "File Listing" (marked 4 on the above image) provides additional functionality.
If the above file requirements are met, file contents can be displayed and compared as on the image below:

![File Listing](https://github.com/dejanstojanovich/FolderCompare/blob/main/readme/Folder_compare2.png)

Button `Compare Files` will perform the comparison and display the differences marked by specific color:
* blue - parts are different
* red - parts are missing in the file on the right side
* green - parts are missing in the file on the left side
* grey - parts are the same

Sometimes the files have the same contents but different size. That can be caused by the different line endings, so the determined line ending is displayed just below the file path.
In order to display and compare the files correctly, proper charset should be selected, UTF-8 is default charset.

## Limitations
The application works only as a viewer. Editing or deleting files is deliberately left out.

## Possible issues
For older Java versions [pom.xml](https://github.com/dejanstojanovich/FolderCompare/blob/main/pom.xml) should be updated and specify the version available on the system:

```shell
    <properties>
        <java.version>11</java.version>
    </properties>
```

If the project fails to build because it can not download dependencies, possible cause might be older Maven version (experienced with 3.0.5). The problem is caused because Maven is trying to download dependencies via `http` and not `https` and failing. The solution would be to upgrade Maven or add the correct repository information to [pom.xml](https://github.com/dejanstojanovich/FolderCompare/blob/main/pom.xml) directly under the `project` tag:

```shell
<pluginRepositories>
        <pluginRepository>
            <id>central</id>
            <name>Central Repository</name>
            <url>https://repo.maven.apache.org/maven2</url>
            <layout>default</layout>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
            <releases>
                <updatePolicy>never</updatePolicy>
            </releases>
        </pluginRepository>
    </pluginRepositories>
    <repositories>
        <repository>
            <id>central</id>
            <name>Central Repository</name>
            <url>https://repo.maven.apache.org/maven2</url>
            <layout>default</layout>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
        </repository>
    </repositories>
```