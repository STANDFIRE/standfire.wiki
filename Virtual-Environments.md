## Setting up Virtual Environments

If you are a contributor you will likely want to setup a virtual environment to make your life easier. The other option is to work from your python path site-packages, can get a little messy depending on your Python version and version of STANDFIRE dependencies. A virtual environment allows you create a project specific python distribution with only the external libraries you need, nothing more.  

**Important** - When you create a virtual environment, do so outside of your local copy of the STANDFIRE repository.  We don't want a Python executable and all the site-packages floating back and forth on clouds each time a commit is published. We recommend creating the virtual environment in the same folder where the root of the git repository lives, that's one step back ```cd ..``` from the folder that includes the ```.git``` or ```_git```.  If you work with multiple virtual environment, then will may want to keep those organized in a single folder in ```$ ~HOME``` directory.

### Install and create a new VirtualEnv

1.  Install virtualenv

    ```
    $ pip install virtualenv
    ```

2.  Create a new virtualenv

    ```
    $ cd /project/repo
    $ virtualenv sfvirtenv
    ```

    Now your directory should look like this

    ```
    $ tree repo
    repo
    |--standfire
       |--standfire package stuff
    |--sfvirtenv
       |--bin
       |--include
       |--lib
    ```

3.  Activate environment
    
    ```
    $ source sfvirtenv/bin/activate
    ```
    
    ```(sfvirtenv)``` should appear on the left hand side of your terminal.

### Using your VirtualEnv

Now that once you've activated the virtual environment you can install all external libraries required by STANDFIRE.

```
(sfvirtenv)$ cd standfire
(sfvirtenv)$ pip install -r requirements.txt
```

This will install the required packages in the site-packages folder of your virtual environment, not the site-packages folder designated by your python path in your computers environmental variables.  This keeps everything nice and tidy so you can focus on creating sick new STANDFIRE moduels!

Once you have all the requirements installed you can begin to develop and test new STANDFIRE modules!

Let's make a new class in fuels.py...
```
(sfvirtenv)$ cd standfire/standfire
(sfvirtenv)$ ls
capsis.py   fuels.py   intervene.py   metrics.py   pyfvs   scripts   wfds.py
(sfvirtenv)$ vim fuels.py
```

Happy coding!

***
### More stuff with VirtualEnv

To step out of the virtual environment simple type ```deactivate```.

Also, if your new contribution includes added dependencies then you will need to update the requirements.txt before committing

```
(sfvirtenv)$ cd ..
(sfvirtenv)$ ls
README   requirements.txt   docs   standfire
(sfvirtenv)$ pip freeze > requirements.txt
```



