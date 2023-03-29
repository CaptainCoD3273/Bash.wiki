```
Syntax
 awk [options] 'selection _criteria {action }' input-file > output-file

awk -F: '{print $1}'
 displays 1st field delimited by a ":"

awk '{print $2}'
 displays 2nd field; delimited automatically by white space.

awk -F: '($3 == 0) {print $1}' /etc/passwd

awk 'OFS="-"{print $1,$2,$NF}'
 OFS - Field Separator

root:x:0:0:root:/root:/bin/bash
 $1 $2$3$4 $5   $6    $7($NF)

$1 - User
$2 - Encrypted password
$3 - UID
$4 - GID
$5 - Full name of user
$6 - User home directory
$7 - Login shell

```