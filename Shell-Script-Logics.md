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