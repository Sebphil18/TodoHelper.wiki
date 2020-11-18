# TodoHelper - Wiki
The aim of this project is to provide a very basic & simple program for querying and analyzing TODOs in a given project.

## Requirements and StartUp
Running this program requires a recent java version (Java 15 recommended) and a JavaFX runtime envoirement.
To execute the program you will have to define the module-path to your JavaFX runtime envoirement and the used modules.
With that the program can be executed with the following arguments:
`--module-path "pathToJavaFX\javafx-sdk-11.0.2\lib" --add-modules javafx.controls,javafx.fxml`.

## Usage
* To query for todos in a given file or project folder, choose the option "browse file/directory" in the File tab.
* ![](https://i.imgur.com/vmMaZNw.png)
* On the opened explorer window choose the directory or file you want to query. After such a directory/file was chosen all todos, which were reconized, will show up in a list where each node can be expanded to show additional information.
## Writing TODOs for this program
For a comment to be reconized as a TODO it has to contain atleast one 'todo' (not case sensitive). A simple todo could follow the follow on of these patterns: ![](https://i.imgur.com/3bMARsQ.png)
<br>
It is also possible to use multy line comments to give more information: <br>
![](https://i.imgur.com/uEM4ZbO.png) <br>
Note that the todo begins when the the first 'todo' was found and ends with the last commentline. The title always stays in the same line as the 'todo'. <br>
Another optional option is to give a date in the format YYYY-MM-DD in square bracket ('[YYYY-MM-DD]'). This date also has to be placed in the same line as the 'todo' to be recognised as such. The following comment tells the program, that the todo was written on the specific date: <br>
![](https://i.imgur.com/wTFUUP2.png) <br>
IT is also possible to give a todo a specific priority so that it will be displayed with a different color in the program. To give a todo a priority you have to place the specific priority into normal brackets ('(<priority>)') in the first line. Possible prioryties are: low, medium, high and critical (not case sensitive). The following comment describes a todo with a medium priority: <br>
![](https://i.imgur.com/LW2d2EN.png) <br>
## Examples
`// TODO: cleanup this function!` will produce: <br>
![](https://i.imgur.com/oL81r9e.png) <br>
<br>
![](https://i.imgur.com/sdUYiEL.png) <br>
will produce the following item: <br>
![](https://i.imgur.com/bRyvrRD.png)