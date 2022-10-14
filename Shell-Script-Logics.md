### Grep a file and sed content
```shell
#!/bin/bash

if grep -q 'string-to-look-for' <path/to/file/filename.ext>
  then
    echo 'this is what i'm doing'
    sed -i.bak 's/string-to-look-for/replacement-string/g' <path/to/file.filename.ext>
  else
    echo 'This ish is broke'
  fi
```

### Execute Command, execute activity if string is in results 
```shell
if ./somecommand | grep -q 'string'; then
   echo "matched"
fi
```

```shell
./somecommand | grep -q 'string' && echo 'matched'
```

### Looking to see if a specific file exists
```shell
#!/bin/bash 

/bin/ls /path/to/file/filename.ext
if [ $? -eq 0 ] 
  then 
    echo "The file exists"
  else 
    echo "Nothing to see here" 
fi 
```