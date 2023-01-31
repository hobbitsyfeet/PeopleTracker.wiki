### [3.1 Activate Environment (1.6)](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Get-Python#16-activating-environment)

***

### [3.2 Execute Program](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#32-execute-program)
* To execute the program, enter `python src/multitracker.py`.
* Select a video. This can be `mp4`, `avi` and `mov`.
* You will see the ***Information Window***

![](images/Information_Window.PNG)

and a ***Video Window*** with your video.

***

### [3.3 Add Tab](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#33-add-tab)
* Click the ***Add Tab*** Button to add a new Tracker.

![](images/AddTab.png)

##### [3.3.1 Select a ROI box](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#331-select-a-roi-box)
* Navigate to the ***Video Window***
* Click and drag your mouse to create a Rectangle ***Region of Interest (ROI)***

![](images/SelectNotFinished.PNG)

* Continue correcting your tracker by clicking and dragging your mouse until the region is what you want.
##### [3.3.2 When satisfied, press space bar](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#332-when-satisfied-press-space-bar)
* Press space bar when done. It will turn into a red rectangle, and you will see it moving. It does this because as the frame is not changing, it is continuing to track that object.

![](images/SelectFinished.PNG)

##### [3.3.3 Misc Tab Details](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#333-misc-tab-details)
* You often want to select the entire object, along with some of the surroundings. This allows the tracker to track more accurately, and prevent losing what you are tracking if an object moves partially infront of it.
* By default, the type of tracker selected is [CSRT](https://arxiv.org/pdf/1611.08461.pdf). As [PyImageSearch](https://www.pyimagesearch.com/2018/07/30/opencv-object-tracking/) describes it, it is accurate, but slower than KCF Tracker. It is selected **by default** because it seems to have a nice balance between performance and speed. There is currently no option to change this in the UI, but this may be available in the future.

***

### [3.4 Reset Tracker](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#34-reset-tracker)
##### [3.4.1 Click on the Information Window](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#341-click-on-the-information-window)
* Click on the ***Information Window***. If information was being entered, space bar will type instead of activating.
To avoid this, you can navigate to `read only` then activate and deactivate it. This is a work-around.
##### [3.4.2 Press Space bar or `Edit->Set Tracker`](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#342-press-space-bar-or-edit-set-tracker)
* Press the `CTRL+Space Bar`/`Command+Space Bar` or `Edit->Set Tracker` `

[Continue by Selecting a ROI box](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#331-select-a-roi-box)

***

### [3.5 Record Data and Export](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#35-record-data-and-export)
##### [3.5.1 Add Tracker (3.3)](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#33-add-tab)
##### [3.5.2 Play Video, Reset position if needed (3.4)](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#34-reset-tracker)
* If you see  ![](images/ExportDeactivated.PNG) There is no data currently recorded. This means you need to play the video and record data before you can export it.
* After you play the video with a [tracker set](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#33-add-tab), you will see it turn to ![](images/ExportActivated.PNG)
##### [3.5.3 Use Read Only to suppress recording](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#353-use-read-only-to-suppress-recording)
* Read Only is a useful tool to set whether a tracker is activley recording data, or reading and displaying it to the user. 
![](images/ReadOnly.png)
* You will see a Green Dot instead of a Rectanlge and Red Dot for frames where data is recorded when Read-Only is active.
![](images/ReadOnlyVideo.PNG)

* It is best to **Pause** the video and then set Read-Only.
##### [3.5.4 When done, Pause and press Export Data](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#354-when-done-pause-and-press-export-data)
* Pause the video, and click the `Export Data` button. 
* ***NOTE***: Make sure the file you do not have the `csv` open in an Excel Spreadsheet or you will get an error looking like this: ![](images/PermissionDenied.PNG) in the bottom **Info Log**
 To solve this, close the csv that is open in the Spreadsheet Editor such as Excel, and press `Export Data` again. 
##### [3.5.5 Data Review and meaning](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#355-data-review-and-meaning)
#### Video Data
* ***Frame_Num***: The number of frame the row of data that was recorded. To get Time(seconds), use Frame_Num/FrameRate.
* <del> ***Pixel_Loc***: A pair of x and y coordinates of the tracked location (the dot). </del>  ***DEPRECIATED (OLD)***
* ***Pixel_Loc_x***: x coordinates of the tracked location (the dot) (starts from 0 on the left and increases to the right)
* ***Pixel_Loc_y***: y coordinates of the tracked location (the dot) (starts from 0 on the bottom and increases to the top)
* ***Perc_X***: Percentage of width where the x coordinate is located (right is 100%)
* ***Perc_Y***: Percentage of Height where the y coordinate is located (top is 100%)
* ***Max_Pixel_x***: Maximum width of the frame the user is working in. This can be different than the video resolution. 
* ***Max_Pixel_y***: Maximum height of the frame the user is working in. This can be different than the video resolution. 
* ***BBox_TopLeft_x***: The top left x of the bounding box relative to the bottom left being (0,0)
* ***BBox_TopLeft_y***: The top left y of the bounding box relative to the bottom left being (0,0)
* ***BBox_BottomRight_x***: The bottom right x of the bounding box relative to the bottom left being (0,0)
* ***BBox_BottomRight_y***: The bottom right y of the bounding box relative to the bottom right being (0,0)
* ***Region***: True or False if the dot exists in the region of that frame.
* ***Name***: Name of the person or Identifier of tracked object.
* ***Sex***: The sex, male, female or other (neither) of the thing being tracked.
* ***Time_Rec(Hour)***: Number of hours the object is being tracked (HH in HH:MM:SS).
* ***Time_Rec(Min)***: Number of minutes the object is being tracked (MM in HH:MM:SS).
* ***Time_Rec(Sec)***: Number of seconds the object is being tracked (SS in HH:MM:SS).
* ***Total_Sec_Rec***: A calculation (in seconds) of the duration of how long the object is being tracked for. 
* ***Description***: A visual description of the object being tracked.
* ***Beginning***: True and False value whether an object is present at the beginning of the video.
* ***Other_Room***: True and False value whether an object is in another room and cannot be seen.
* ***Chair***: True and False value whether an object (or active region) is a chair.
* ***Total_People***: An integer describing how many people the user can see in the video.
#### Metadata
* ***FileName***: Name of the video
* ***FileType***: Filetype of the video (MP4, AVI, MOV, ect.)
* ***CreateDate(YYYY:MM:DD HH:MM:SS)*** : Create Date with all information in one tab formatted with colons and spaces.
* ***CreateYear***: Number of year created
* ***CreateMonth***: Number of month created
* ***CreateDay***: Number of day created
* ***CreateHour***: 24-hour based hour created
* ***CreateMinute***: 0-59 minute created
* ***CreateSecond***: 0-59 second created
* ***Width(px)*** : Video source width in pixels
* ***Height(px)*** : Video source height in pixels
* ***FrameRate***: Framerate (frames per second) the video is recorded at
* ***HandlerDescription***: A Handler description of the video. This is useful for defining what type of camera was used.
* ***PeopleTrackerVersion***: A floating point version to help identify the software version within the data.

***

### [3.6 Delete Tab (and tracker)](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#36-delete-tab-and-tracker)
##### [3.6.1 Add tab (3.1)](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#33-add-tab)
##### [3.6.2 Press Play](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#371-play-and-pause)
##### [3.6.3 Export information if needed (3.5)](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#35-record-data-and-export)
##### [3.6.4 Delete Tab and all the information](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#364-delete-tab-and-all-the-information)

***

### [3.7 Video Tools](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#37-video-tools)
##### [3.7.1 Play and Pause](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#371-play-and-pause)
##### [3.7.2 Skip Frame](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#372-skip-frame)
##### [3.7.3 Scroll Bar](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#373-scroll-bar)

***

### [3.8 Quit Program](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#38-quit-program)
##### [3.8.1 Export ALL Data recorded (3.5)](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#35-record-data-and-export)
##### [3.8.2 In the File toolbar, use Quit `File->Quit`](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Using-the-Program#382-in-the-file-toolbar-use-quit-file-quit)


***

### [3.9 Log reports and Bugs](https://github.com/hobbitsyfeet/PeopleTracker/wiki/Crash-Logs-and-Bug-Reports)

### 4.0 [Per-Frame labeling]()
While tracking, if read only is not Enabled, you can use left and right arrow keys to go back and overwrite the tracker. If you need to undo a point, place the tracker into Read Only mode and refer to 4.1 on how to undo a tracker label.

### 4.1 [Undoing tracked labels]
To remove or undo a tracked label press the backspace button. This will remove the tracker up to and including the frame you are currently on. If you do not like the current tracked frame, press backspace and it will remove that frame on the selected tracker.

One backspace will delete 2 frames, the current frame and one frame before.