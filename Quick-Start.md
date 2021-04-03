## Startup

```
java -jar document-archiver-#version-and-os#.jar
```
DocumentArchiver will present a file-open-dialog to you to select the file to archive.

If you want to pass a certain file or a folder, you can run
```
java -jar document-archiver-#version-and-os#.jar #path-to-file-or-folder#
```
(No file-open-dialog will be shown in this case.)

## Archiving screen
This screen will assist you with your input data for the archiving.

![Archiving screen](https://user-images.githubusercontent.com/9678681/113479314-af2a8b80-948e-11eb-9da4-bb5a37635d3a.png)

### Documents
A list of the documents to archive. If you decided to just open a single file, you will find the name of this file here. If you decided to open multiple files or a directory, a list of the names of the respective files.

### Please select date
To set the date of the document. This will be the first part of the filename within the archive.
The date will be pre-set to the creation date or the current file.

### Utilize time information
If the time information should be utilized for the resulting filename.

### Please define description
Define a description for the document. This will be found within the resulting filename within the archive.
Quick description words: You can define recurring description words (in the preferences) for quick access.

### Please select tags
By selecting "speaking" tags you will make it easier to find your documents in your archive. The tags will also be part of the resulting filename.

### Take over description and tags to next document
By checking this box DocumentArchiver will keep the current description and tags for the next document (to archive multiple similar documents).

### Archive file
Click to move the current file to the archive - it will be renamed according to the input you chose above.
