#Possible Errors
* If you see an error in the terminal referring to python code:
`No such file or directory` and if you see `subprocess.py` a couple of lines above this:
  This means that `ierlang/src/start-ierl-notebook.sh` is not referring to the correct location of your escript.

* If you see an error about `erlzmq:context()`, this means your ERL_LIBS are not configured correctly.

* If you're still gettin errors with `erlzmq` when starting IErlang. In the *ierlang* directory, try running the command:
```
ERL_LIBS=$ERL_LIBS ./ierlang-notebook.sh
```