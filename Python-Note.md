# Note
 + [yield使用浅析](http://www.ibm.com/developerworks/cn/opensource/os-cn-python-yield/)

# Read from Stdin in Python
  + `sys.stdin` is a file-like object on which you can call functions `read` or `readlines` if you want to read everything or you want to read everything and split it by newline automatically. (You need to import sys for this to work.)
  + If you want to prompt the user for input, you can use `raw_input` in Python 2.X, and just `input` in Python 3.
  + If you actually just want to read command-line options, you can access them via the `sys.argv` list.
