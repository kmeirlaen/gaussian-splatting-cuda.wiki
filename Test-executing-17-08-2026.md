Tested application: 4c84ad27

## Test Case Overview
🔴 Fail
🟢 Pass

| Test Case | Summary | Result | Notes |
| --- | --- | --- | --- |
| [TEST 1](#test-1---recover-project-is-triggered-after-unintentional-application-close) | Recover project is triggered after unintentional application close | 🔴 | Recover is only triggered when opening a project |
| [TEST 2](#test-2---recover-project-is-not-triggered-when-after-intentional-application-close) | Recover project is NOT triggered when after intentional application close | 🔴 | Recover project is triggered when a newer "autosave" file exists |
| [TEST 3](#test-3---application-asks-for-save-project-upon-exit) | Application asks for save project upon exit | 🟢 | - |
| [TEST 4](#test-4---recover-project-is-triggered-when-after-unintentional-application-close-even-when-no-project-was-saved-previously) | Recover project is triggered when after unintentional application close, even when no project was saved previously | 🔴 | Recover is only triggered when opening a project |
| [TEST 5](#test-5---start-training-after-saving-project) | Start training after saving project | 🔴 | After loading the project, training cannot be started as training panel is empty |
| [TEST 6](#test-6---resume-training-after-saving-project) | Resume training after saving project | 🟢 | - |
| [TEST 7](#test-7---dont-autosave-a-project-when-stopping-training) | Dont autosave a project when stopping training | 🔴 | Stopping training saves project and shows a dialog box every time |
| [TEST 8](#test-8---licht-must-save-camera-training-state) | .licht must save camera training state | 🟢 | - |
| [TEST 9](#test-9---application-saves-checkpoint-to-seperate-files) | application saves checkpoint to seperate files | 🔴 | Application saves (overwrites) project file if it exists |
| [TEST 10](#test-10---training-parameters-are-retained-when-restoring-a-project) | training parameters are retained when restoring a project | 🟢 | - |
| [TEST 11](#test-11---saving-multiple-projects-in-the-same-directory) | saving multiple projects in the same directory | 🔴 | saving a project with a different name or saving a project after checkpoint has been created throws an error |
