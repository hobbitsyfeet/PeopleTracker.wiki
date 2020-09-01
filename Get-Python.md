#### [1.1 Download Python](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Get-Python#11-download-python)
* Download [Python 3.6](https://www.python.org/downloads/release/python-368/) 
[Mac-32 Bit](https://www.python.org/ftp/python/3.6.8/python-3.6.8-macosx10.6.pkg) 
[Mac-64 Bit (2007 or later)](https://www.python.org/ftp/python/3.6.8/python-3.6.8-macosx10.9.pkg)
[Windows-32Bit](https://www.python.org/ftp/python/3.6.8/python-3.6.8.exe)
[Windows-64 Bit](https://www.python.org/ftp/python/3.6.8/python-3.6.8-amd64.exe) 

You can check if your Windows is 32-bit or 64 bit [Here](https://support.microsoft.com/en-ca/help/15056/windows-32-64-bit-faq)


#### [1.2 Install Python](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Get-Python#12-install-python)

Follow the installer and install it to the default location.

* You can upgrade it if you no longer want the old version
![](/images/Installer1.png)
* Make sure you have the following Selected and click `Next`
\
***Note***: If you check `pip` can skip [1.3 Install Pip](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Get-Python#13-install-pip)
![](images/Installer_Advanced1.PNG)

* If you want to perform an advanced installation (recommended if you need python for other projects) Click Custom Installation. Continue with `Next` and then `Install`.
![](images/Installer_Advanced.PNG)

***Note:*** When installed, open up a new cmd(Windows) or Terminal(Mac/Linux), and if installed properly, you can type `python` or `python3` if python2 was installed previously. If so, please use whatever works for the rest of the `python` commands mentioned through the documentation.

#### [1.3 Install Pip](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Get-Python#13-install-pip)
* If you did not select `Install Pip` you can install pip with [get-pip.py](https://bootstrap.pypa.io/get-pip.py)

* Navigate to your downloads by opening up cmd (Windows) or Terminal (Mac/Linux)
    `cd ~/Downloads/` - Linux
    `cd Downloads` - Windows

* After navigating to where you downloaded get-pip.py, execute `python get-pip.py`

#### [1.4 Install Virtual Environment](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Get-Python#14-virtual-environment)
* Once Pip is installed, you can install Virtual Environment which keeps all python packages for a project seperate from your global installation. This is useful to avoid conflicts between packages, or allows the ability to control which package version you install for a project without removing it on other projects.
* You can do this by entering `python -m pip install virtualenv`

#### [1.5 Creating an Environment](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Get-Python#15-creating-an-environment)
* Navigate to your project folder. In this case [Set up the Project](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Setting-up-a-Project#21-download-project) and inside of `PeopleTracker-master/` enter `python -m venv env`.
* This will create a folder called `env` within `PeopleTracker-Master`

#### [1.6 Activating Environment](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Get-Python#16-activating-environment)
* Navigate to your PeopleTracker Project. For example: `cd ~/Documents/PeopleTracker-master/`
* Type `pwd` to see where you are, `ls`(Mac) or `dir`(Windows) to see the contents of the folder you're in.
* If you see `env` within `PeopleTracker-master` you're in the right location
* `. ./env/bin/activate` (Mac) or `./env/Scripts/activate.bat` (Windows). Tab is your best friend for Autocompletion.

* If activated, you should see `(env)` in the front of your command line.

***For more information, please look at the Python Documentation*** [Windows](https://docs.python.org/3/using/windows.html)  [Mac](https://docs.python.org/3/using/mac.html)