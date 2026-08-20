Date:  20/08/2026
LichtFeld Studio Version: 9f1138b2


## Test Case Overview
🔴 🟢 🟠

| Test Case | Summary | Result | Notes |
| --- | --- | --- | --- |
| [LICHT001](#licht001---recover-project-is-triggered-after-unintentional-application-close) | Recover project is triggered after unintentional application close | 🟠 | The dialog shows, but information should be more clear.  We are not opening a project, which the dialog seems to imply.  Make the message "LichtFeld Studio closed unexpectedly and has detected a recovery file".  Provide "recover" and "open saved" as options.  Add a third option - "skip and create new". Also, when pressing escape on the dialog and closing the application, upon re-open of the application, the dialog shows again (even though this was a clean close) |
| [LICHT002](#licht002---recover-project-is-not-triggered-when-after-intentional-application-close) | Recover project is NOT triggered when after intentional application close | 🟢 | - |
| [LICHT003](#licht003---application-asks-for-save-project-upon-exit) | Application asks for save project upon exit | 🟢 | - |
| [LICHT004](#licht004---recover-project-is-triggered-when-after-unintentional-application-close-even-when-no-project-was-saved-previously) | Recover project is triggered when after unintentional application close, even when no project was saved previously | 🔴 | - |
| [LICHT005](#licht005---start-training-after-saving-project) | Start training after saving project | 🟢 | - |
| [LICHT006](#licht006---resume-training-after-saving-project) | Resume training after saving project | 🟢 | - |
| [LICHT008](#licht008---licht-must-save-camera-training-state) | .licht must save camera training state | 🟠 | test 008.02 fails, camera enabled/disabled is not properly restored when the project is saved before training is tarted.  When a dataset is loaded that has not started training, the dataset is "reset".  And resetting a dataset also enables all disabled cams (maybe that should be improved?) |
| [LICHT010](#licht010---training-parameters-are-retained-when-restoring-a-project) | training parameters are retained when restoring a project | 🟢 | - |
| [LICHT011](#licht011---saving-multiple-projects-in-the-same-directory) | saving multiple projects in the same directory | 🟠 | save to new file works, overwriting an existing file does not work |
| [LICHT012](#licht012---opening-a-project-file-that-is-no-longer-present-should-inform-the-user) | opening a project file that is no longer present should inform the user | 🟢 | - |
| [LICHT013](#licht013---opening-a-project-with-a-dataset-that-is-no-longer-present-should-inform-the-user) | opening a project with a dataset that is no longer present should inform the user | 🟢 | - |
| [LICHT014](#licht014---when-no-project-is-loaded-yet-some-menu-items-should-be-disabled) | when no project is loaded yet, some menu items should be disabled | 🟢 | - |
| [LICHT015](#licht015---the-panel-layout-and-view-is-saved-and-restored) | the panel layout and view is saved and restored | 🟢 | - |
| [LICHT016](#licht016---selection-groups-and-related-selections-are-saved-and-restored) | selection groups and related selections are saved and restored | 🟢 | - |
| [LICHT017](#licht017---transformations-on-splats-are-saved-and-restored) | transformations on splats are saved and restored | 🟢 | - |
| [LICHT018](#licht018---licht-format-can-store-mesh-objedcts) | .licht format can store mesh objedcts | 🟢 | - |
| [LICHT019](#licht019---save-project-after-recovery) | save project after recovery | 🟢 | - |
| [LICTH020](#licth020---recover-project-should-not-trigger-when-closing-normally) | recover project should not trigger when closing normally | 🔴 | Can be stuck in a loop - after dismissing the (escape) the current dialog and closing the applicatin properly, the asks again for a restore (we already dismissed the choice to recover, no need to ask again) |
| [LICHT021](#licht021---application-asks-for-save-project-when-a-new-dataset-load-is-triggered-and-current-project-is-dirty) | Application asks for save project when a new dataset load is triggered and current project is "dirty" | 🔴 | When new dataset is dragged into LFS, it does not ask to save the previous project |
| [LICHT022](#licht022---saved-project-is-visible-in-recent-projects) | saved project is visible in "Recent projects" | 🟢 | - |
| [LICHT023](#licht023---application-asks-for-stop-and-save-project-when-exiting-application-while-training-is-in-progress) | Application asks for "stop and save project" when exiting application while training is in progress | 🟢 | - |
| [LICHT024](#licht024---application-asks-for-overwrite-and-start-when-a-licht-project-already-exists-at-the-output-location) | Application asks for "overwrite and start" when a .licht project already exists at the output location | 🟢 | - |
| [LICHT025](#licht025---loading-licht-file-through-drag-and-drop) | loading .licht file through drag and drop | 🟢 | - |
| [LICHT026](#licht026---application-automatically-creates-a-project-file-in-the-defined-output-directory-when-training-is-started) | application automatically creates a project file in the defined output directory when training is started | 🟢 | - |
| [LICHT027](#licht027---application-writes-to-licht-project-on-the-defined-checkpoints-and-at-the-end-of-the-training) | application writes to .licht project on the defined checkpoints and at the end of the training | 🟢 | - |

---

### LICHT001 - Recover project is triggered after unintentional application close

When application is closed unintentionally, upon startup, the application will detect that it was closed unexpectedly and prompt the user to recover the last open state.

Refs: [#1640](https://github.com/MrNeRF/LichtFeld-Studio/issues/1640)

Complexity: 2

* open LFS
* load a .ply
* save the project
* use the transform tools to move the .ply - this should trigger "autosave"
* force quit the application externally
* open the applcation
* verify if the application prompts to recover the last known state
---

### LICHT002 - Recover project is NOT triggered when after intentional application close

When application is closed intentionally, upon loading a project, the application will not prompt the user to recover the last open state - the user has intentionally NOT saved the project and thus should not be prompted with the "recover" dialog.

Refs: [#1641](https://github.com/MrNeRF/LichtFeld-Studio/issues/1641)

Complexity: 2

* open LFS
* load a .ply
* save the project
* use the transform tools to move the .ply - this should trigger "autosave"
* close the application, when asked to save choose "discard"
* open the applcation
* load the previously saved project
* expected: project is loaded as saved

---

### LICHT003 - Application asks for save project upon exit

When user has been working inside LFS, when the application is closed, the application will prompt the user that changes have been made to the project and asks the user if they want to save or discard the project state, or cancel the exit operation.

Refs: <!-- Refer to the issue that this test plan item is testing. -->

Complexity: 1

#### 003.01
* open LFS
* load a .ply
* close the application using the red cross top right
* application will prompt the user to "save, discord or cancel" 

#### 003.02
* open LFS
* load a .ply
* close the application using "file, quit" from the menu
* application will prompt the user to "save, discord or cancel" 



---

### LICHT004 - Recover project is triggered when after unintentional application close, even when no project was saved previously

When application is closed unintentionally, upon startup, the application will detect that it was closed unexpectedly and prompt the user to recover the last open state, even if no project was saved before.


Refs: [#1642](https://github.com/MrNeRF/LichtFeld-Studio/issues/1642)

Complexity: 2


* open LFS
* load a .ply
* use the transform tools to move the .ply - this should trigger "autosave"
* force quit the application externally
* open the applcation
* verify if the application prompts to recover the last known state

---

### LICHT005 - Start training after saving project

After saving a project with training data, user must be able to start training.

Refs: 

Complexity: 2

* open LFS
* load a dataset folder and import the dataset
* save the project
* close LFS
* open LFS
* load the previously saved project
* go to the "training" tabe and start training


---

### LICHT006 - Resume training after saving project

After saving a project during training , user must be able to resume training after loading the project.

Refs: 

Complexity: 2

* open LFS
* load a dataset folder and import the dataset
* start training
* pause training
* save the project
* close LFS
* open LFS
* load the previously saved project
* go to the "training" tab and resume training


---

### LICHT007 - Dont autosave a project when stopping training

After stopping a training, the application must not autosave the project in order to avoid unintentional overwriting of projects.

Refs: [#1644](https://github.com/MrNeRF/LichtFeld-Studio/issues/1644) 

Complexity: 3

* open LFS
* load a dataset folder and import the dataset
* save the project
* start training
* pause training at step 2000
* save the project
* close LFS - choose "stop and save"
* open LFS
* load the previously saved project
* confirm the steps are at 2000
* go to the "training" tab and press "reset" training
* after reset is completed, press "start training" 
* pause training at step 1000
* stop training
* close LFS, dont save the project
* open LFS
* load the previously saved project
* check the steps at which the project was saved - it should be 2000

---

### LICHT008 - .licht must save camera training state

When loading a project file, the .licht format must save and restore the proper camera state (enabled/disabled, visible/hidden)

Refs: [#1684](https://github.com/MrNeRF/LichtFeld-Studio/issues/1684)

Complexity: 2

#### 008.01
* open LFS
* load a dataset folder and import the dataset
* disable the first camera for training
* hide the third camera from the view
* save the project
* close LFS
* open LFS
* load the previously saved project
* verify the camera state of the first and third camera - first camera should be disabled, second camera should be hidden

#### 008.02
* open LFS
* load a dataset folder and import the dataset
* disable the first camera for training
* hide the third camera from the view
* start training
* pause training
* save the project
* close LFS
* open LFS
* load the previously saved project
* verify the camera state of the first and third camera - first camera should be disabled, second camera should be hidden

---

### LICHT009 - application saves checkpoint to seperate files - ABSOLETE

When performing a training, the application allows defining of automated "checkpoints" that are saved to a seperate files from which training can be resumed.

Refs: [#1648](https://github.com/MrNeRF/LichtFeld-Studio/issues/1648)

Complexity: 2

* open LFS
* load a dataset folder and import the dataset
* change the checkpoint to 5000 from the default 7000
* start training
* verify a checkpoint file is created at step 5000
* pause training at step 10000
* save the project
* close LFS
* open LFS
* load the previously saved project
* confirm the training step is at 10000
* close LFS
* load the "checkpoint"
* confirm the training step is at 5000
* resume training 
* stop training
* close LFS

---

### LICHT010 - training parameters are retained when restoring a project

After restoring a project, the training parameters must match the training parameters when the project file was saved

Refs: 

Complexity: 2

#### 010.01
* open LFS
* load a dataset folder and import the dataset
* change the default training paramters
* save the project
* close LFS
* open LFS
* load the previously saved project
* go to the "training" tab and verify the training parameters match the values as set when the project was saved
* start/resume training

#### 010.02
* open LFS
* load a dataset folder and import the dataset
* change the default training paramters
* optional: start training
* optional: pause training
* save the project
* close LFS
* open LFS
* load the previously saved project
* go to the "training" tab and verify the training parameters match the values as set when the project was saved
* start/resume training

---

### LICHT011 - saving multiple projects in the same directory

When working in a project, it should be possible to save different versions of the project using different file names.

Refs: [#1647](https://github.com/MrNeRF/LichtFeld-Studio/issues/1647)

Complexity: 2

#### 011.01 - to a new file

* open LFS
* load a dataset folder and import the dataset
* save the project as "project.licht" in a location outside the normal "output" map
* start training
* pause training
* stop training
* save the project
* close LFS
* open LFS
* load the previously saved project "project.licht"
* choose file, save project as, and choose "project_2.licht" in the same directory
* close LFS

#### 011.01 to an existing file
* open LFS
* load a dataset folder and import the dataset
* save the project as "project.licht" in a location outside the normal "output" map
* start training
* pause training
* stop training
* save the project
* close LFS
* open LFS
* load the previously saved project "project.licht"
* choose file, save project as, and choose "project_2.licht" in the same directory
* close LFS
* load the previously saved project "project.licht"
* choose file, save project as, and choose "project_2.licht" in the same directory - choose to overwrite
* close LFS


---

### LICHT012 - opening a project file that is no longer present should inform the user

When loading a project through the "recent projects" list, when the .licht file is no longer present, the application should inform the user that the project file was not found and present user with option to "remove from recent list" or "cancel opening".

Refs: [#1654](https://github.com/MrNeRF/LichtFeld-Studio/issues/1654)

Complexity: 2

* open LFS
* load a dataset folder and import the dataset
* start training
* pause training
* save the project as "project.licht"
* close LFS
* remove or rename project.licht
* open LFS
* confirm the "open recent" contains the "project.licht" reference in the correct path
* open the "project.licht" from the path using the "open recent" menu
* confirm a dialog is presented to the user: "remove from recent list" or "cancel opening"


---

### LICHT013 - opening a project with a dataset that is no longer present should inform the user

When loading a project with training data, when the training data is no longer present at the referenced location, the application should inform the user upon opening the file and ask to relocate the dataset.  
The user is able to select a new directory for the data.  Relocation should be the folder containing the missing data in the same folder structure vs the required data.  If the folder structure does not match,
the application will inform the user what data element (image, mask, point cloud, etc...) did not match the expected path.


Refs: [#1656](https://github.com/MrNeRF/LichtFeld-Studio/issues/1656)

Complexity: 2

* open LFS
* load a dataset folder and import the dataset
* start training
* pause training
* save the project as "project.licht"
* close LFS
* rename the dataset folder
* open LFS
* load the previously saved "project.licht"
* confirm the application informs the user that not all training data could be loaded
* confirm the application gives the options to "locate dataset" or "cancel" the opening of the .licht project file
* after locating the dataset, application can resume training

---

### LICHT014 - when no project is loaded yet, some menu items should be disabled

when no project is loaded yet, some menu items should be disabled
* compact project

Refs: [#1657](https://github.com/MrNeRF/LichtFeld-Studio/issues/1657)

Complexity: 2

* open LFS
* confirm "compact project" is disabled
* load a dataset folder and import the dataset
* save the project
* confirm "compact project" is enabled
* choose file, new project and start a new project
* confirm "compact project" is disabled
* close LFS

* open LFS
* confirm "compact project" is disabled
* load a .licht project file
* confirm "compact project" is enabled
* close LFS

---

### LICHT015 - the panel layout and view is saved and restored

when a project is saved and then loaded again, the camera view and panel layout that existed are restored upon opening the project.

Refs: 

Complexity: 2

* open LFS
* load a .ply
* rotate to a different view (other than the default view)
* from the default panel layout, increase the size of the right side panel
* click the "histogram" icon in the tools panel on the left
* from the toolbar, click the first pictogram (selection) and from the middle top panel, select "color picker"
* from render view toolbar, select "gaussian rings"
* save the project
* close LFS

* open LFS
* open the saved project
* confirm the view is restored to the same view than the one at the time of saving
* confirm the right panel restores the size to the size at the time of saving
* confirm the histogram panel is restored to the size at the time of saving
* confirm the color picker tool is active
* confirm the view is "gaussian rings"
* close LFS

---

### LICHT016 - selection groups and related selections are saved and restored

when a project is saved and then loaded again, the selection groups and related selections are saved and restored upon opening the project.

Refs: 

Complexity: 2

* open LFS
* load a .ply
* in the selection group panel, create 2 additional selection group (3 in total)
* select group 1 and make a selection (red)
* select group 2 and make a selection (green)
* select group 3 and make a selection (blue)
* save the project
* close LFS

* open LFS
* open the saved project
* confirm the selection groups are restored
* confirm the selections restored with their proper colors
* close LFS

---

### LICHT017 - transformations on splats are saved and restored

when manipulating .ply data and saving a project, the related transformations are saved and restored up opening the project.

Refs: 

Complexity: 2

* open LFS
* load a .ply
* add a crop box - dont apply it
* use the transform tools to move the splat away from the starting position
* use the transform tools to rotate the splat out of the starting position
* save the project
* close LFS

* open LFS
* open the saved project
* confirm the crop box is present
* confirm that the cropbox can be applied
* confirm splat is in the position and rotation as saved
* reset the splat transformation - confirm the splat is positioned in its original position and rotation
* close LFS

---

### LICHT018 - .licht format can store mesh objedcts

LichtFeld can be used to view meshes. These meshes can be stored in the .licht format.

Refs: 

Complexity: 2


* open LFS
* load a .obj
* save the project
* close LFS

* open LFS
* open the saved project
* confirm the .obj is present
* close LFS


---

### LICHT019 - save project after recovery

After recovery of a project, check if the project can be saved again normally.

Refs: 

Complexity: 2


* open LFS
* load a .ply
* save the project
* use the transform tools to move the .ply - this should trigger "autosave"
* force quit the application externally
* open the applcation
* confirm that the application prompts to recover the last known state
* use recover
* confirm that the recovery is the state when killing the application
* use file-save to save the project to a new file/location
* close LFS
* open LFS
* confirm LFS opens normally
* load the newly saved the project
* confirm that the project is the state when saved

---

### LICTH020 - recover project should not trigger when closing normally

Complexity: 3

* open LFS
* load a .ply
* save the project
* use the transform tools to move the .ply - this should trigger "autosave"
* force quit the application externally
* open the applcation
* verify if the application prompts to recover the last known state
* press escape to close the dialog (or choose "skip and create new project")
* close LFS
* open LFS
* LFS should NOT ask for the recover (last known state was not an unexpected close)

--- 

### LICHT021 - Application asks for save project when a new dataset load is triggered and current project is "dirty"

* open LFS
* load a .ply
* drop a dataset in LFS
* application will prompt the user to "save, discard or cancel"  before the "load dataset" popup is shown
* cancel and close LFS

---

### LICHT022 - saved project is visible in "Recent projects"

* open LFS
* load a .ply
* save the project
* close LFS
* open LFS
* confirm the saved project is visible in the "Recent projects" list

--- 

### LICHT023 - Application asks for "stop and save project" when exiting application while training is in progress

when a training is in progress and application is closed, the application will ask the user for confirmation

* open LFS
* drop a dataset in LFS (make sure there is no output directory yet in this dataset folder)
* accept default parameters
* start training
* pause training
* stop training
* close application
* confirm the application shows a dialog box "stop and save", "discard and exit", cancel
* confirm the application continues training when cancel is selected
* confirm the application closes and does not save current training state when "discard and exit" is selected
* confirm the application closes and saves current training state in the current project file when "stop and save" is selected

--- 

### LICHT024 - Application asks for "overwrite and start" when a .licht project already exists at the output location

When a .licht project file already exists in the "output" directory, the application inform the user and ask confirmation before overwriting the file with new data.

* open LFS
* drop a dataset in LFS (make sure there is no output directory yet in this dataset folder)
* accept default parameters
* start training
* pause training
* stop training
* close application, save when asked
* open LFS
* drop same dataset in LFS 
* accept default parameters
* start training
* confirm the application shows a dialog with option to "overwrite and start" or "cancel"
* press cancel, training will not start
* start training
* confirm the application shows a dialog with option to "overwrite and start" or "cancel"
* confirm overwrite
* confirm application starts training

--- 

### LICHT025 - loading .licht file through drag and drop


* open LFS
* load a .ply
* save the project
* close LFS
* open LFS
* drag and drop the saved project file in the application
* confirm the project is loaded

--- 

### LICHT026 - application automatically creates a project file in the defined output directory when training is started


* open LFS
* drop a dataset in LFS (make sure there is no output directory yet in this dataset folder)
* accept default parameters
* start training
* confirm the .licht project file is created in the selected output directory
* pause training
* stop training
* close application, save when asked

--- 

### LICHT027 - application writes to .licht project on the defined checkpoints and at the end of the training

* open LFS
* drop a dataset in LFS (make sure there is no output directory yet in this dataset folder)
* accept default parameters
* change the number of iterations to 10000
* remove existing save/eval steps
* set 2 new eval steps: 1000 and 5000
* start training
* during training, confirm the .licht project is updating by monitoring log file and checking file timestamps



TEST TEMPLATE

---

### TEST <NUBMER> - <TITLE>

<DESCRIPTION>

Refs: <!-- Refer to the issue that this test plan item is testing. -->

Complexity: 2


<!-- Please write your test here. -->

