## Startup

```
java -jar document-archiver-#version-and-os#.jar
```
If you want to pass a certain file or a folder, you can run
```
java -jar document-archiver-#version-and-os#.jar #path-to-file-or-folder#
```

## First screen (skipped if you specify a file or folder with the startup)
After startup DocumentArchiver will ask you to open (a) single file(s) or a folder containing files to archive.

![First screen](https://user-images.githubusercontent.com/9678681/109806195-7734ec00-7c35-11eb-8db3-73e47030123f.png)

## Archiving screen
This screen will assist you with your input data for the archiving.

![Archiving screen](https://user-images.githubusercontent.com/9678681/109806216-7f8d2700-7c35-11eb-99b3-9ac4e1a374c7.png)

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

### Move file
Click to move the current file to the archive - it will be renamed according to the input you chose above.
