Evaluate features introduced in this release

## Test Case Overview
🔴 Fail
🟢 Pass

| Test Case | Summary | Result | Notes |
| --- | --- | --- | --- |
| [TEST 1](#test-1---recover-project-is-triggered-after-unintentional-application-close) | Recover project is triggered after unintentional application close | - | - |
| [TEST 2](#test-2---recover-project-is-not-triggered-when-after-intentional-application-close) | Recover project is NOT triggered when after intentional application close | - | - |
| [TEST 3](#test-3---application-asks-for-save-project-upon-exit) | Application asks for save project upon exit | - | - |
| [TEST 4](#test-4---recover-project-is-triggered-when-after-unintentional-application-close-even-when-no-project-was-saved-previously) | Recover project is triggered when after unintentional application close, even when no project was saved previously | - | - |
| [TEST 5](#test-5---start-training-after-saving-project) | Start training after saving project | - | - |
| [TEST 6](#test-6---resume-training-after-saving-project) | Resume training after saving project | - | - |
| [TEST 7](#test-7---dont-autosave-a-project-when-stopping-training) | Dont autosave a project when stopping training | - | - |
| [TEST 8](#test-8---licht-must-save-camera-training-state) | .licht must save camera training state | - | - |
| [TEST 9](#test-9---application-saves-checkpoint-to-seperate-files) | application saves checkpoint to seperate files | - | - |
| [TEST 10](#test-10---training-parameters-are-retained-when-restoring-a-project) | training parameters are retained when restoring a project | - | - |
| [TEST 11](#test-11---saving-multiple-projects-in-the-same-directory) | saving multiple projects in the same directory | - | - |

---

### TEST 1 - Recover project is triggered after unintentional application close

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

### TEST 2 - Recover project is NOT triggered when after intentional application close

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

### TEST 3 - Application asks for save project upon exit

When user has been working inside LFS, when the application is closed, the application will prompt the user that changes have been made to the project and asks the user if they want to save or discard the project state, or cancel the exit operation.

Refs: <!-- Refer to the issue that this test plan item is testing. -->

Complexity: 1

* open LFS
* load a .ply
* close the application
* application will prompt the user to "save, discord or cancel" 

---

### TEST 4 - Recover project is triggered when after unintentional application close, even when no project was saved previously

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

### TEST 5 - Start training after saving project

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

### TEST 6 - Resume training after saving project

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

### TEST 7 - Dont autosave a project when stopping training

After stopping a training, the application must not autosave the project in order to avoid unintentional overwriting of projects.

Refs: [#1644](https://github.com/MrNeRF/LichtFeld-Studio/issues/1644) 

Complexity: 3

* open LFS
* load a dataset folder and import the dataset
* start training
* pause training at step 2000
* save the project
* close LFS
* open LFS
* load the previously saved project
* go to the "training" tab and press "reset" training
* after reset is completed, press "start training" 
* pause training at step 1000
* stop training
* close LFS, dont save the project
* open LFS
* load the previously saved project
* check the steps at which the project was saved - it should be 2000

---

### TEST 8 - .licht must save camera training state

When loading a project file, the .licht format must save and restore the proper camera state (enabled/disabled, visible/hidden)

Refs: 

Complexity: 2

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

### TEST 9 - application saves checkpoint to seperate files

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

### TEST 10 - training parameters are retained when restoring a project

After restoring a project, the training parameters must match the training parameters when the project file was saved

Refs: 

Complexity: 2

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

### TEST 11 - saving multiple projects in the same directory

When working in a project, it should be possible to save different versions of the project using different file names.

Refs: https://github.com/MrNeRF/LichtFeld-Studio/issues/1647

Complexity: 2

* open LFS
* load a dataset folder and import the dataset
* start training
* pause training
* save the project as "project.licht"
* close LFS
* open LFS
* load the previously saved project
* choose file, save project as, and choose "project_2.licht" in the same directory

--- 

### TEST 12 - .licht must save camera training state - 2 

After saving a project with training data, user must be able to start training.

Refs: 

Complexity: 2

* open LFS
* load a dataset folder and import the dataset
* disable the first camera for training
* hide the third camera from the view
* save the project
* close LFS
* open LFS
* load the previously saved project
* verify the camera state of the first and third camera - first camera should be disabled, second camera should be hidden





TEST TEMPLATE

---

### TEST <NUBMER> - <TITLE>

<DESCRIPTION>

Refs: <!-- Refer to the issue that this test plan item is testing. -->

Complexity: 2


<!-- Please write your test here. -->

