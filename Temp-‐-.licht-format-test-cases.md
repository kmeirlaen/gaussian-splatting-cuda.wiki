Evaluate features introduced in this release

TEST 1 - Recover project is triggered when after unintentional application close

When application is closed unintentionally, upon startup, the application will detect that it was closed unexpectedly and prompt the user to recover the last open state.

```markdown

Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [ ] linux
- [ ] windows

Complexity: 2

---

* open LFS
* load a .ply
* save the project
* use the transform tools to move the .ply - this will trigger "autosave"
* kill the application (using taskmanager on windows or kill
```

TEST 2 - Recover project is NOT triggered when after intentional application close

When application is closed intentionally, upon loading a project, the application will not prompt the user to recover the last open state - the user has intentionally NOT saved the project and thus should not be prompted with the "recover" dialog.

```markdown
Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [ ] linux
- [ ] windows

Complexity: 2

---

<!-- Please write your test here. -->
```

TEST 3 - Application asks for save project upon exit

When user has been working inside LFS, when the application is closed, the application will prompt the user that changes have been made to the project and asks the user if they want to save or discard the project state, or cancel the exit operation.

```markdown
Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [ ] linux
- [ ] windows

Complexity: 2

---

<!-- Please write your test here. -->
```

TEST 4 - Recover project is triggered when after unintentional application close, even when no project was saved previously

When application is closed unintentionally, upon startup, the application will detect that it was closed unexpectedly and prompt the user to recover the last open state, even if no project was saved before.

```markdown

Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [ ] linux
- [ ] windows

Complexity: 2

---

* open LFS
* load a .ply
* wait 
```

TEST 5 - Application asks for save project upon exit

<DESCRIPTION>

```markdown
Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [ ] linux
- [ ] windows

Complexity: 2

---

<!-- Please write your test here. -->
```

TEST <NUBMER> - <TITLE>

<DESCRIPTION>

```markdown
Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [ ] linux
- [ ] windows

Complexity: 2

---

<!-- Please write your test here. -->
```