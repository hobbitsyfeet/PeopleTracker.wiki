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

#### 2.5.1 Install Exiftool for Metadata
* Visit the [Exiftool site](https://exiftool.org/index.html), It's sketchy I know, but it works.
* It will come in a zip, unzip it and add it to [PATH (Windows)](https://answers.microsoft.com/en-us/windows/forum/windows_10-other_settings/adding-path-variable/97300613-20cb-4d85-8d0e-cc9d3549ba23) or [.bash_profile (Mac/Linux)](https://askubuntu.com/questions/60218/how-to-add-a-directory-to-the-path) or simply install it with `sudo apt-get install -y exiftool` (Linux)

#### 2.6 Execute Program
* To execute the program, navigate to PeopleTracker-master folder
* Enter `python ./src/multitracker.py`


#### 2.7 Install FFMPEG for Faster Processing
* Goto [FFMpeg](https://ffmpeg.org/download.html) and install (Static build).
* Add folder path containing your ffmpeg file to your .bash_profile (Mac/Linux) or Environment Variables PATH (Windows)
* Test to see if it works by entering `ffmpeg` into your terminal/command line.
- (MAC) `open -a TextEdit ~/.bash_profile` and copy your `pwd` where your ffmpeg is located.
- (Windows) Settings and search `Environment Variables` -> Edit the system environment variables -> Environment Variables button -> under User Variables edit `Path`. New -> Copy the folder containing FFMpeg.exe, which looks like `ffmpeg-20200729-cbb6ba2-win64-static\ffmpeg-20200729-cbb6ba2-win64-static\bin`
* To convert a file, enter `ffmpeg -i {FILE_NAME} -map_metadata 0 -filter:v fps=fps=30 -vf scale=720:480 -an -tune fastdecode output.mp4` where `{FILE_NAME}` is replaced with your video path.