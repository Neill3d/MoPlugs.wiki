Plugin - manager_cameraLinkVis.dll
Python UI Tool - CameraAndGroupLinkingTool.py

## Tech notes

Property name for camera - **LinkedGroup**
 
If property exist - then manager during UIIdle will change group vis on camera change

## Performance usage

 global events
* OnUIIdle - check if current camera is not equal to the last one
* OnSceneChange - kFBSceneChangeRename, kFBSceneChangeRenamed
