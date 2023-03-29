```
sed 's/abc/123/'
 replace _first_ occurrence of abc in every line with 123

sed 's/abc/123/g'
 replace _every_ occurrence of abc in every line with 123

sed '/sus/d'
 delete the sus lines. Output everything else

sed -i '<expression>' file.txt
 "sed inplace" to make changes permanent in file.txt

\ - escape character
```