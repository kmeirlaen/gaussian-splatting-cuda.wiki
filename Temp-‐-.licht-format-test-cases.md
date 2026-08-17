Evaluate features introduced in this release

## Test Case Overview

| Test Case | Linux Result | Windows Result | Notes |
| --- | --- | --- | --- |
| TEST 1 - Recover project is triggered after unintentional application close | - | Fail | Currently, the "recover" is only triggered when opening a project and the project had an autosave sidecar file with it |
| TEST 2 - Recover project is NOT triggered when after intentional application close | - | Fail  | application will prompt the user with a "confusing" dialog |
| TEST 3 - Application asks for save project upon exit | - | Pass | - |
| TEST 4 - Recover project is triggered when after unintentional application close, even when no project was saved previously | - | Fail  | Currently, the "recover" is only triggered when opening a project and the project had an autosave sidecar file with it |

---

### TEST 1 - Recover project is triggered after unintentional application close

When application is closed unintentionally, upon startup, the application will detect that it was closed unexpectedly and prompt the user to recover the last open state.

Refs: [#1640](https://github.com/MrNeRF/LichtFeld-Studio/issues/1640)

- [X] linux
- [X] windows

Complexity: 2

* open LFS
* load a .ply
* save the project
* use the transform tools to move the .ply - this should trigger "autosave"
* kill the application (using taskmanager on windows or kill on linux)
* open the applcation
* verify if the application prompts to recover the last known state
---

### TEST 2 - Recover project is NOT triggered when after intentional application close

When application is closed intentionally, upon loading a project, the application will not prompt the user to recover the last open state - the user has intentionally NOT saved the project and thus should not be prompted with the "recover" dialog.

Refs: [#1641](https://github.com/MrNeRF/LichtFeld-Studio/issues/1641)

- [X] linux
- [X] windows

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

- [X] linux
- [X] windows

Complexity: 1

* open LFS
* load a .ply
* close the application
* application will prompt the user to "save, discord or cancel" 

```

### TEST 4 - Recover project is triggered when after unintentional application close, even when no project was saved previously

When application is closed unintentionally, upon startup, the application will detect that it was closed unexpectedly and prompt the user to recover the last open state, even if no project was saved before.


Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [X] linux
- [X] windows

Complexity: 2


* open LFS
* load a .ply
* use the transform tools to move the .ply - this should trigger "autosave"
* kill the application (using taskmanager on windows or kill on linux)
* open the applcation
* verify if the application prompts to recover the last known state

```


TEST TEMPLATE

### TEST <NUBMER> - <TITLE>

<DESCRIPTION>

Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [X] linux
- [X] windows

Complexity: 2


<!-- Please write your test here. -->
```

