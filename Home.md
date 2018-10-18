Welcome to the CameraSensorSizeDatabase wiki!
Add new Camera Sensor Size Data here, if you did not find yours in the database. In general updating by a GitHub-Users is performed by:
* forking of the CameraSensorSizeDatabase,
* add new records to the CameraSensorDatabase, e.g.
```
  Canon;Canon Digital IXUS 100 IS;6.16
```
* create a Pull-request of `openMVG`, so that the new records are added to this repository.
This procedure creates are huge number of forks, if someone just wants to add their own camera model. This Wiki can be used to avoid forking and just add the camera sensor width to the list below. When a Github user creates a new pull request she/he could add the listed records in the wiki as well.

Camera Sensor Database is used e.g. in [Regard3D](http://www.regard3d.org/). Additional Information about Camera Sensor Size can be found at https://newatlas.com/camera-sensor-size-guide/26684/

# Missing Camera Sensor Width Data 
The following list contains all missing camera models with their Sensor Width in mm. Please feel free to add new camera models in the Wiki. They can be updated by one the next pull requests or just by copy and paste into your downloaded `CameraSensorSizeDatabase`.
```
  CameraMaker;CameraModel;SensorWidth(mm)
Samsung;Samsung Galaxy S7;5.75
Samsung;Samsung Galaxy Note FE;5.75
Samsung;Samsung Galaxy S7 Edge;5.75
Samsung;Samsung Galaxy S7 Active;5.75
ZTE;ZTE AXON 7 A2017G;5.54
ZTE;Axon Secret 7;5.54
ZTE;Axon Secret 7 A2017;5.54
ZTE;Axon Secret 7 A2017G;5.54
ZTE;Axon Secret 7 A2017U;5.54
Asus; Asus Zen Pad 3s 10;5.54
Panasonic;Panasonic Lumix DC-TZ91;6.16
Panasonic;Panasonic Lumix DC-TZ90;6.16
Panasonic;Panasonic Lumix DC-TZ92;6.16
Panasonic;Panasonic Lumix DC-TZ93;6.16
Panasonic;Panasonic Lumix DC-ZS70;6.16
Meizu;m1 note;4.65
YUNEEC;CGO3+ 3.2.34(E);6.16
```

# Integrated in Pull Request
Any time the NEW camera sensor models are integrated in the database by a pull request, the list of missing camera models is copied to a section referencing the pull request from a GitHub user. See example below.

## Pull request 20xx/xx/xx by <tt>GitHub_user</tt>
Added Camera Models
```
  CameraMaker;CameraModel;SensorWidth(mm)
  Canon;Canon Digital IXUS 100 IS;6.16
```
