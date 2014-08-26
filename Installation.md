#IErlang Installation
Note that IErlang has only been tested with ***IPython 2.0.0***

**IErlang (for now) only works with OSX and Ubuntu that has IPython running on python 2.7.\*** 

###Steps
1. <a href="#one">Install IPython</a> (preferably in a virtualenv)
2. <a href="#two">Make ierlang-dev directory in $HOME directory</a>
3. <a href="#three">Downlaod IErlang</a>
4. <a href="#four">Install erlzmq2</a>
5. <a href="#five">Add ERL_LIBS environment variable</a>
6. <a href="#six">Edit IPython Unserializer</a>
7. <a href="#seven">Edit IErlang startup script</a>
8. <a href="#eight">Start IErlang</a>

<div id="one"></div>
###1. Install IPython (if not already installed)
```
sudo easy_install ipython[all]
```

<div id="two"></div>
###2. Make an IErlang directory in your home folder
```
cd $HOME
mkdir ierlang-dev`
cd ierlang-dev
```

<div id="three"></div>
###3. Download IErlang
Make sure you're in *ierlang-dev/*
```
git clone http://github.com/robbielynch/ierlang.git
```

<div id="four"></div>
###4. Install erlang bindings for ZMQ - **erlzmq2** - by running these commands:
Make sure you're in ierlang-dev/
 ```
git clone http://github.com/zeromq/erlzmq2.git
cd erlzmq2
make
make docs
make test
```

<div id="five"></div>
###5. Add erlzmq2 to ERL_LIBS environment variable
####OSX
Edit the **~/.bash_profile**

```
nano ~/.bash_profile
```
Paste the following code at the bottom of the file
```
ERL_LIBS=~/ierlang-dev/erlzmq2:$ERL_LIBS
export ERL_LIBS
export PATH=$PATH:$ERL_LIBS
```
Save the file, then run the command:
```
source ~/.bash_profile
```
   
####Ubuntu
Edit the **~/.bashrc**
```
gedit ~/.bash_profile
```
Paste the following code at the bottom of the file
```
#ERL_LIB
ERL_LIBS=~/ierlang-dev/erlzmq2:$ERL_LIBS
export ERL_LIBS
export PATH=$PATH:$ERL_LIBS
```
Save the file, then run the command:
```
source ~/.bashrc
```

<div id="six"></div> 
###6. Edit IPython
This is not an ideal situation where it's required to edit IPython's code.
However, it is a necessary step. But why?
>>#####Why edit IPython?
In erlang, strings are represented as lists of integers.
Therefore, when IPython receives messages from IErlang kernel,
it doesn't know what to do with the lists of integers, so it ends up doing nothing.

>>>Example of erlang string
```
    MyString = "awesome!".
    %%This is represented as
    [97,119,101,115,111,109,101,33]
```

>>#####IPython/kernel/zmq/session.py
>>This is the edited file and contains the Erlang message parser.

####Now, time to edit the file:
* `Copy` the contents of file `~/ierlang-dev/ierlang/ipython_edited_files/session.py`
* Open the IPython file located at.... and paste what you've copied above into it.
  * **OSX**
  ```
  /Library/Python/2.7/site-packages/YOUR-IPYTHON-PACKAGE-NAME.egg/IPython/kernel/zmq/session.py
  ```
  You might need to change the permissions of this file to edit it
  ```
  sudo chmod 777 /Library/Python/2.7/site-packages/YOUR-IPYTHON-PACKAGE-NAME.egg/IPython/kernel/zmq/session.py
  ```

  * **Ubuntu**
  ```
  /usr/local/lib/python2.7/dist-packages/IPython/kernel/zmq/session.py
  ```
  You might need to change the permissions of this file to edit it
  ```
  sudo chmod 777 /usr/local/lib/python2.7/dist-packages/IPython/kernel/zmq/session.py
  ```
 

<div id="seven"></div> 
###7. Edit the IErlang start up script
Navigate to `~/ierlang-dev/ierlang/src`
* Open both files beginning with `start-ierlang-*.sh` and check that the escript
location corresponds to the escript location on your machine. Change it if it not correct.

<div id="eight"></div> 
###8. Start IErlang
* Navigate to `~/ierlang-dev/ierlang/`
* Run the script `./ierlang-notebook.sh`
* Pray that it works
