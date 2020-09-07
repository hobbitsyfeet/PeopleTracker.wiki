#### 2.1 Download Project
##### 2.1.1 Zipped method

* To download the zipped file, go to the [People Tracker Project](https://github.com/hobbitsyfeet/PeopleTracker)
* Click on the Green `Code` button
* Click DownloadZip

![](DownloadZip.PNG)

##### 2.1.2 Github Clone method
* To download the zipped file, go to the [People Tracker Project](https://github.com/hobbitsyfeet/PeopleTracker)
* Click on the Green `Code` button
* Copy the `Clone with HTTPS` address with the `.git` extension.

![Clone.PNG]

Enter your terminal/cmd and navigate to where you want to go.
* You can do this with Change Directory `cd {Folderpath}` where {Folderpath} is a relative location.
* To check where you are, print working directory `pwd`
* To check what folders are available, list them with `ls` (Mac) or `dir`(Windows)

#### 2.2 Unzip Project
* Extract the .Zip at a location where the project is expected to always be.
* A suggested location is inside of Documents with a Github folder, containing PeopleTracker-master.
#### 2.3 Create Environment
* If Python, Pip and Virtual Environment is installed, navigate to the PeopleTracker-master folder and enter `python -m venv env`.
* This will take a bit, and you will end up with a generated folder called `env`.
#### 2.4 Activate Environment
* To activate the environment, enter `. ./env/bin/activate`(Mac) or `./env/Scripts/activate.bat`.
* If these do not pop up, using the `Tab` key is your best friend.
* If successful, you will see `(env)` at the front of your command line.
#### 2.5 Install Requirements
* Before you do this, make sure you upgrade pip before installing with `python -m pip install --upgrade pip`. This prevents future errors.
* If you have a new environment `env` you will want to install the project requirements.
* To do this, navigate to the PeopleTracker-master folder and enter `python -m pip install -r requirements.txt`
* What this means is that the environment's pip, `python -m pip` is to `install` `-r` requirement file, `requirements.txt`
#### 2.6 Execute Program
* To execute the program, navigate to PeopleTracker-master folder
* Enter `python ./src/multitracker.py`