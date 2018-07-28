# Request Class
get values from $_GET and $_POST
this class is only here to show how to use the file class


# App\Request\File class
Operations on uploaded files


# Methods
`__construct(array $file)` contructor
### params
array $file - array with file informations it required indexes are **name**,**size**,**tmp_name**,**error**
### return
`void`

***

`getExtension()` 
### return
**string** extension of file - it only return last part of extension (eg if it's tar.gz file it will return gz")

