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
