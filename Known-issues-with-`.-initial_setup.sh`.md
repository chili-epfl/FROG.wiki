- For python version > 2.7, installing bcrypt will raise an error. A way to solve this is to run:
```bash
cd frog/
meteor npm install python=python2.7
```

- Because of the line:
```bash
$FROG=`pwd`
```
Errors occur if you have spaces in you folder names on the path to `FROG/`. Solve it by renaming your folders :)