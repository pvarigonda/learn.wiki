### JDK install location
`/Library/Java/JavaVirtualMachines`

### JCE Policy files location
`/Library/Java/JavaVirtualMachines/jdk1.8.0_65.jdk/Contents/Home/jre/lib/security`

### shell script does not execute on mac -bash: ./hub.sh: /bin/sh^M: bad interpreter: No such file or directory
to fix it remove ^M from line ending
`$ perl -i -pe 'y|\r||d' hub.sh`