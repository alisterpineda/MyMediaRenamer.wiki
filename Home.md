Welcome to the MyMediaRenamer wiki!

# File Name Pattern


## Tags
```
<tag option0="value0" option1="value1" option2="value2" ...>
```


__Common Options__

* __MaxLength__ :: NUM > 0 :: Maximum number of characters. Characters exceeding that limit will be truncated.

* __ForceCase__ :: ENUM[lower, upper] :: Force all characters in the tag to be a certain letter case.

### DateTime
```
<datetime ...>
```

__Options__
* __Format__ :: STR, default = "u" :: See this [page](https://docs.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) for proper format strings.

### Hash
```
<hash ...>
```

__Options__
* __Algorithm__ :: ENUM[md5, sha1, sha256, sha384, sha512], default = md5 :: Algorithm used to get the file hash.

### Increment
```
<inc ...>
```

__Options__
* __Reference__ :: ENUM[file, directory], default = file :: Reference used to determine the incrementing number of each file.
  * file :: Files are numbered on a per-file basis. Ex: `/dirA/file.jpg -> /dirA/file1.jpg, /dirB/file.jpg -> /dirB/file2.jpg`
  * directory :: Files are numbered on a per-directory basis. Ex: `/dirA/file.jpg -> /dirA/file1.jpg, /dirB/file.jpg -> /dirB/file1.jpg`

* __Start__ :: NUM, default = 0 :: Starting value of the incrementing number.

* __Step__ :: NUM, default = 1 :: Step value for each increment.

* __Format__ :: STR, default = "G" :: Format string for the incrementing number value. See [this page](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-numeric-format-strings) for suggestions.

### Metadata
```
<meta ...>
```

__Options__

* __Name__ :: ENUM[...] :: Name of metadata to look for. See [this page](https://github.com/alisterpineda/MyMediaRenamer/wiki/List-of-Possible-Metadata) for a list of supported metadata.

* __UseRaw__ :: BOOL :: If "true", try to get the raw value of the metadata.

### Name
```
<name ...>
```

__Options__

* __Type__ :: ENUM[name, extension, full] :: Portion of the filename to get.
  * name :: `'Filename.extension' -> 'Filename'`
  * extension :: `'Filename.extension' -> 'extension'`
  * full :: `'Filename.extension' -> 'Filename.extension'`