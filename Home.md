# Request Class
get values from $_GET and $_POST
this class is only here to show how to use the file class


# App\Request\File class
Operations on uploaded files


# Methods
## __construct
`__construct(array $file)` contructor
### params
array $file - array with file informations it required indexes are **name**,**size**,**tmp_name**,**error**
### return
`void`

***
## getExtension
`getExtension()` 
### return
**string** extension of file - it only return last part of extension (eg if it's tar.gz file it will return gz")

***

## getName
`getName(boolean $extension = true)` get original file name
### params
**bool** $extension - default true, if false it will return filename without extension
### return
string file name

***

## getSize
`getSize(string $type = 'KB')` get file size
### params
**string** $type - unit, allowed types:
* KB: Kilobytes
* MB: Megabytes
* GB: Gigabytes
* TB: Terabytes
* bit: bites
### return 
**float** size of file in selected units

***

## getBasename
`getBasename()` get file basename without extension
### return
**string** file name without extension

***

## move
`move(string $name, $chmod = 0655)` move upload file to target directory
### params
**string** $name - target file name, path to file
**octal** $chmod - file permission, default 0655
### return
**boolean** true if file was moved and it exists, or false

***
## TargetDir
`TargetDir(string $directory, $chmod = 0755)` creates directory if not exists
### params
**string** directory
**octal** chmod file permissions, default: 0755
### return
**string** target directory with backslash at the end

***

## getMimeType
`getMimeType()` returns mime type of file, first check if finfo class exist, if not return mime_content_type()

***

## getType
`getType` return first part of mime type, might be useful to move uploaded file to its "type" directories

