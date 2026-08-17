## LichtFeld Studio Test Plan

Ensure that previously developed and tested software still performs after change.

### .licht Format

Evaluate features introduced in this release

### TEST CASES

| #   | OBJECTIVE | INPUT | EXPECTED RESULTS | OBSERVED |
| --- | --------- | ----- | ---------------- | -------- |
| 1   |  test         |  test     |      test            |   tes       |


TEST 1 - Recover project is triggered when after unintentional application close

When application is closed unintentionally, upon startup, the application will detect that it was closed unexpectedly and prompt the user to recover the last open state, even if no project was saved

```markdown

Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [ ] linux
- [ ] windows

Complexity: 2

---

<!-- Please write your test here. -->
```

TEST 2 - Recover project is NOT triggered when after intentional application close

```markdown
Refs: <!-- Refer to the issue that this test plan item is testing. -->

- [ ] linux
- [ ] windows

Complexity: 2

---

<!-- Please write your test here. -->
```