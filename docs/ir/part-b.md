# IR Part B — hard skills

Organised by **week**, because that is how the work happened and how it gets
assessed. Each week carries its own B1–B7 evidence; nothing is claimed twice,
and nothing is claimed before it exists.

## The weeks

| Week | Dates (2026) | What shipped | Criteria with evidence |
|---|---|---|---|
| [Sprint 1 · Week 1](b/s1-w1.md) | 15–21 Sep | Whole-rupiah money rules, deposit input limits | B1 B2 B3 B5 B6 B7 |
| [Sprint 1 · Week 2](b/s1-w2.md) | 22–28 Sep | Nasabah paging, profile-edit permissions, account linking | B1 B2 B3 B4 B5 B6 B7 |
| [Sprint 1 · Week 3](b/s1-w3.md) | 6–12 Oct | Responsive web shell (PIL-293), setoran on web (PIL-340) | B1 B2 B3 B4 B5 B6 B7 |
| [Sprint 2 · Week 1](b/s2-w1.md) | 12–16 Oct | Cross-origin custom headers in the backend (PIL-354), Pengurus schedule on the web (PIL-339) | B1 B2 B3 B4 B5 B6 B7 |
| [Sprint 2 · Week 2](b/s2-w2.md) | 13–19 Oct | Jenis sampah and harga on the web (PIL-338), and the panel-breakpoint defect PIL-339 shipped | B1 B2 B3 B5 B7 |
| [Sprint 2 · Week 3](b/s2-w3.md) | 20–26 Oct | An unauthenticated reflected XSS fixed, and a Content-Security-Policy per response context — both merged | B1 B2 B3 B4 B5 B6 B7 |
| [Sprint 3 · Week 1](b/s3-w1.md) | 27 Oct – 2 Nov | The setoran side sheet on web (PIL-432, two stacked PRs still open) and the Pengumuman entry points removed (PIL-436, merged) | B1 B2 B3 B4 B5 B6 B7 |
| [Sprint 3 · Week 2](b/s3-w2.md) | 3–9 Nov | The pencairan creation flow locked behind the menus that were already gone (PIL-434) and the required-field markers in the setoran forms (PIL-479), both merged | B1 B2 B3 B4 B5 B6 B7 |
| [Sprint 3 · Week 3](b/s3-w3.md) | 10–16 Nov | Tanggal lahir made optional for a nasabah, across both repositories (PIL-478, both halves merged); the docs page's CDN files pinned and verified against a ZAP alert (be 174, OWASP A08); two reviews on a teammate's pull requests | B1 B2 B3 B4 B5 B6 B7 |
| [Sprint 4 · Week 1](b/s4-w1.md) | 17–23 Nov | "Bank sampah saya" with an active bank a nasabah chooses and the backend field behind it (PIL-236, both halves merged); three reviews on teammates' pull requests | B1 B2 B3 B4 B5 B7 |
| [Sprint 4 · Week 2](b/s4-w2.md) | 24–30 Nov | Saldo, riwayat, jadwal and pengumuman all following the nasabah's one active bank (PIL-235, both halves merged); route access answered from a deny-by-default role table, with the backend refusal pinned for a dual-role account and staging fixtures to run it (PIL-492, three pull requests merged); a ZAP scan of the backend; four reviews on teammates' pull requests | B1 B2 B3 B4 B5 B6 B7 |
| [Sprint 4 · Week 3](b/s4-w3.md) | 1–7 Dec | Switching between Pengurus and Nasabah on web made legible, with a refresh that no longer re-asks for a role (mobile 326, merged); a confirmation before a setoran is saved, so a mis-picked nasabah is catchable before the saldo moves (PIL-566, mobile 329, merged); a ZAP scan of the backend; one review on a teammate's pull request | B1 B2 B3 B4 B5 B6 B7 |

Sprint 4 · Week 3 is the last week on this list. The final presentation is
10 December 2026.

!!! note "Sprint 4 · Week 3 is level 3 on B3, and its scan was run after its window"
    **B3 is level 3 there, not level 4**, on two merge requests: the criterion
    gives level 4 for more than two. That page says so rather than implying
    otherwise, and part of the reason it has two rather than three is that
    be 211, which merged inside its window, stays claimed on Sprint 4 · Week 2.

    **Its B6 scan was run on 11 December**, after the window closed, and the
    page prints the date. It is a **separate run against newer code** from the
    1 December scan that Sprint 4 · Week 2 stands on, diffed against it rather
    than presented as the same evidence, and the one difference between the two
    runs turned out to be a loss of reach in the scanning kit rather than a
    security improvement.

!!! note "Sprint 4 · Week 2 claims B6 on a scan, and carries one pull request from outside its window"
    **B6 is claimed there without a new OWASP item**, which is a different
    thing from the two weeks before it. A ZAP scan of the backend supplies the
    criterion's level 3, the scan plus an explanation plus a patch plan for what
    remains, while the half only a commit can carry is absent for the third week
    running. The site's count of named items stays at **five**, and that page
    says so.

    **be 211 merged on 1 December, one day after the window closed**, having
    been raised and reviewed twice inside it. It is claimed there in full
    because that page was written as the project's last one and there was no
    later page for it, the same boundary choice recorded for
    [Sprint 1 · Week 3](b/s1-w3.md) and [Sprint 2 · Week 1](b/s2-w1.md).
    [Sprint 4 · Week 3](b/s4-w3.md) now covers 1 to 7 December and does not
    re-claim it. Nothing on this site is claimed twice.

!!! note "Sprint 3 · Week 1 reports B1 and B3 per pull request"
    The three pull requests differ in kind — a primitive built test-first, a
    refactor under an existing suite, and a removal — so B1 and B3 are split
    per pull request in tabs rather than blended. Two of the three were still
    open when the window closed, so those figures are the state at the window's
    end rather than at merge.

    B6 is reported with **no new OWASP item**, because none was named in a
    commit body this week, and the page says so rather than filling the
    criterion with an affirmative sentence.

!!! note "Sprint 3 · Week 3 claims all seven, and B1 reports a gap in one of its three pull requests"
    **B6 is claimed there**, and it is the fifth distinct OWASP item on this
    site: A08 on be 174, named in all five commit bodies, fixing the Sub Resource
    Integrity alert the 16 November ZAP scan reported on the API docs page.
    PIL-478 itself names no item and claims none.

    **B1 reports a real gap, and scopes it.** PIL-478's tests arrive in the
    same commits as its implementation, so that ticket's red-green order is not
    provable from its history. be 174 on the same page was built test-first in
    two red-green pairs, and the two are reported separately rather than
    averaged.

    **B4 there is two reviews given**, on backend pull requests a teammate
    opened on 16 November, at the end of that window, and which I reviewed the
    following morning. They are claimed on that page and are not claimed again
    on a later one. A third review in the same batch is positive-only and is
    not counted.

    Of its three pull requests, two merged inside the window and be 174 was
    raised on its last day and merged the following morning. The dates are
    printed beside each one.

    **B1 there reports a real regression** rather than working around it: the
    implementation and its tests arrive in the same commits, so the
    red-green-refactor order is not provable from that ticket's history. The
    coverage, the case inventory and a reviewer's mutation run are all on
    record; the commit discipline the earlier weeks demonstrate is not.

!!! note "Sprint 4 · Week 1 claims six of seven, and names the one it leaves empty"
    **B6 is empty there, and the page says why rather than filling it.** None
    of that week's 41 commits names an OWASP item in its body, on work that
    moves an authority decision from the client to the server. That is A01
    code, written and tested, and it is **not claimed**, because the criterion
    scores items named in the commit message at the time. The running total on
    this site therefore stays at five.

    **B1 there is built on test doubles**, and on one case where the production
    design was changed so that nothing had to be faked: a hand-written storage
    stub that can be made to fail on demand, a preview implementation extended
    to reach one refusal, and a null object that retired the double the empty
    case used to need. The criterion's top level names mock and stub for test
    isolation as its example.

    **Both of its pull requests merged inside the window**, so its figures are
    final. The second ticket of the same feature, PIL-235, was raised on that
    window's last day and finished on 28 November, so it is claimed on Sprint 4
    · Week 2 instead and nothing of it is counted on Week 1.

    **B4 there is three reviews, all written inside the window on its last
    day, and a fourth that is deliberately not counted**: it was posted on a
    pull request too far along to be useful, withdrawn the same day, and its
    comments deleted.

!!! info "Two of the week headings are reporting slots, not claim windows"
    The claim windows are now fixed: Sprint 2 ran **6–12 Oct** (Week 1),
    **13–19 Oct** (Week 2) and **20–26 Oct** (Week 3), and Sprint 3 runs
    **27 Oct – 2 Nov**, **3–9 Nov** and **10–16 Nov**. All six of those pages
    sit in theirs.

    Two pull requests cross a boundary and each is claimed once, on the page
    that says so: PIL-479 was raised 9 Nov and merged 11 Nov, and is reported
    on **Sprint 3 · Week 2** with its final post-merge figures; PIL-478 was
    also raised 9 Nov and merged 11 Nov, and is reported on **Sprint 3 ·
    Week 3**, the window it landed in.

    PIL-235 crosses the Sprint 4 boundary the same way and is treated the same
    way: both halves were raised on 23 Nov, the last day of Week 1, and both
    took further commits and merged on 28 Nov. It is reported on **Sprint 4 ·
    Week 2** with its final figures, and Week 1 says so on its own page rather
    than leaving the gap to be noticed.

    The two earlier pages do not, and are left as submitted rather than
    retrofitted: **Sprint 1 · Week 3** reports work done 6–12 Oct, and
    **Sprint 2 · Week 1** reports work done 12–16 Oct. Each carries a note
    saying so.

    Every date in the table is the real date of the real work. Where a slot
    label and a claim window disagree, the dates are the thing to trust, and
    nothing is claimed on two pages.

Sprint 1 · Week 1 claims no B4, because no peer review happened in it, and
Sprint 2 · Week 2 claims none because its two reviews are reported on the
adjacent page. Sprint 2 · Week 2 also claims no B6: PIL-338 had no honest OWASP
claim to make. An empty criterion is left empty rather than filled with an
affirmative comment. Sprint 3 · Week 3 claims no B6, for the same reason:
there was nothing honest to put in it. **Sprint 4 · Week 1 claims no B6 for a
different and worse reason**, and that distinction is kept: the code was there and
no commit named it, which is a process failure rather than an honest absence.

## Deep dives

Two tickets were large enough to deserve their own write-up rather than a
paragraph inside a week:

<div class="grid cards" markdown>

- :material-view-dashboard-outline: **[PIL-293 — the responsive web shell](../contributions/pil-293.md)**
  Platform decides the navigation family, width decides how much of it fits.

- :material-cash-register: **[PIL-340 — recording a setoran on the web](../contributions/pil-340.md)**
  Six slices, three bugs found by tests, two refuted design claims.

</div>

## Standing conventions

These do not belong to a single week — they are how every week is worked.

### The commit convention

The red-green-refactor cycle is visible in the git history, because that is the
only way a claim to practise TDD can be checked:

| Prefix | Means |
|---|---|
| `red(scope)` | A failing test for **one** behaviour. Run, and seen to fail. |
| `green(scope)` | The smallest change that makes it pass. |
| `refactor(scope)` | Real cleanup, no behaviour change. |

Two rules I hold to:

- **The test and the implementation are never in the same commit.** If they
  are, nobody can tell whether the test was written first.
- **One behaviour per cycle.** Bundling slices makes the history unreadable and
  hides which test drove which line.

Commit bodies record the commands actually run and their output, so a reviewer
can re-run them rather than take my word:

```text
flutter test test/design/layout/layout_breakpoint_test.dart -> 10 lulus
flutter test test/features/main/role_navigation_test.dart   -> 15 lulus, tidak ada regresi
flutter analyze lib/design/layout test/design/layout        -> No issues found
```

### How I find corner cases

Not by intuition — by asking three questions of each input:

1. **Where does the answer change?** Every `if` and every comparison is a
   boundary. Test the last value on each side, not a comfortable value in the
   middle.
2. **What is the smallest or emptiest valid input?** Zero weight, an empty
   destination list, a width of `0` before the first frame has measured the
   window.
3. **What does the type allow that the domain does not?** `double` permits a
   negative width; the domain does not. That produced a deliberate decision —
   return the narrowest form rather than throw, because the caller should not
   have to guard a transient startup state.

### Proving a test actually guards the line

A test that passes is not evidence that it would fail. When I add a test to pin
existing behaviour, I break the line on purpose and watch it fail, then restore
it. If it does not fail, it was not guarding anything.

I look for the same thing when reviewing — see
[Sprint 1 · Week 2](b/s1-w2.md#b4-peer-review) for a reviewer who did exactly
that to my own code.

### The rule for test doubles

1. **No double** when the unit has no collaborators.
2. **Stub** by default, as low as possible — fake the socket, keep the app.
3. **Mock** only when there is no observable result: a side effect that leaves
   the app, or a state the stub physically cannot produce.

The failure mode this avoids is a suite that mocks the layer directly beneath
the one under test. It passes forever, breaks on every refactor, and never
catches an integration bug. Worked through in full — including the practical
difference between the two, with line-level references — in
[Sprint 1 · Week 3](b/s1-w3.md#test-doubles-what-is-faked-and-what-it-costs).

Rule 1 is not a formality. [Sprint 2 · Week 1](b/s2-w1.md#test-doubles-none-and-that-is-the-honest-answer)
uses **no double at all**: the defect was in the configuration of a middleware,
so a test that faked that middleware could not have caught it.

### Gates run before every push

**Backend — `pilah-be`**

```bash
ruff check . && ruff format --check .
mypy api apps config shared_kernel tests      # strict
python manage.py makemigrations --check --dry-run
python manage.py test
```

**Mobile — `pilah-mobile`**

```bash
flutter analyze lib test                                     # --fatal-infos in CI
dart format --output=none --set-exit-if-changed lib test codegen
flutter test --coverage
flutter build web --release -t lib/main_development.dart
```

`makemigrations --check` is there because a model change without a migration
passes every other check and then breaks the next person to pull.

### What the security criterion actually asks

Worth stating plainly, because I had it wrong at first. B6 is scored by **how
many** of the OWASP Top 10 the code demonstrably prevents, named in the commit
message body:

| Level | Requirement |
|---|---|
| 1 | Code preventing **1** of the Top 10, named in the commit message |
| 2 | Code preventing **at least 5** of the 10, named in the commit messages |
| 3 | A scan with Metasploit or similar, explained, with a patch plan |
| 4 | Penetration testing with video evidence |

Note the wording: *"has shown some/all of the code that **already** prevents"*.
Pointing at existing protections counts, not only at code written this week —
so each week marks what I **wrote** against what I am **citing**.

!!! warning "The running total, stated honestly"
    Across every week the distinct items named in commit bodies are **A01,
    A03, A04, A05 and A08** — **five**, which is what level 2 asks for.

    **A08 (software and data integrity failures) is new in
    [Sprint 3 · Week 3](b/s3-w3.md#b6-security)**, and it is the item this
    page previously said it would not pad the count with. It was recorded as a
    **miss** on [Sprint 1 · Week 3](b/s1-w3.md#b6-security): the code
    genuinely prevented it, and no commit body said so. It is now named in
    all five commit bodies on be 174, chosen while the slices were being
    planned, on an alert a real scan had reported. The count moved because the work
    did, not because the tally was re-read.

    **A03 (Injection / XSS) is new in [Sprint 2 · Week 3](b/s2-w3.md#b6-security)**
    and is the first genuinely new item since Sprint 1: an unauthenticated
    reflected XSS in the OAuth popup, fixed across three `green` commits, one
    per output context.

    PIL-354 did not add a fourth. It moved **A05 from cited to written**: the
    CORS gap found in Sprint 1 · Week 3 is fixed in code in
    [Sprint 2 · Week 1](b/s2-w1.md#b6-security). A better claim on the same
    item, not a bigger number.

    Level 3 is a different axis rather than more of the same — it asks for a
    **scan**, explained, with a patch plan, and it is **met**. That arrived in
    [Sprint 2 · Week 1](b/s2-w1.md#b6-security): an authenticated OWASP ZAP
    scan of the local backend, each alert triaged into real or artefact, and a
    patch plan for the one real finding. The plan was then implemented and
    merged in
    [Sprint 2 · Week 3](b/s2-w3.md#the-patch-plan-from-week-1-now-implemented-and-merged),
    which level 3 does not even require.

    **Level 4 is out of reach, and not for want of a re-scan.** It asks for
    penetration testing *with a video of the process*. There is no video, so
    level 3 is the ceiling. The re-scan matters for the Part A Secure
    Programming row, which wants the before **and after** of code fixed on the
    basis of a screening — see
    [Sprint 2 · Week 3](b/s2-w3.md#where-this-week-lands-in-part-a). That
    re-scan has since been run, on 19 November, and its before and after table
    is on [Sprint 3 · Week 3](b/s3-w3.md#the-re-scan-on-19-november).

    I would still rather report four real items and a scan than pad the count
    to five, which is what this box said while the total was four. The fifth
    arrived on its own terms in Sprint 3 · Week 3, three sprints after the
    same item was recorded as a miss.

### B7 · how I use AI

Each week's B7 section carries that week's own evidence — the context I
supplied, and the prompts where I rejected or redirected what I was given. What
cannot live in a single week is the **tally across all of them**, which is
below, because a pattern is only visible once the weeks are added up.

**How I use it.** Drafting, which I then read line by line — implementation,
tests, commit bodies, PR descriptions, review comments. Running the checks and
reporting their output: `flutter analyze`, `dart format`, the suites, the
builds, where the output is the evidence rather than a summary of it. Driving
the TDD cycle I specify, a failing test committed on its own and then the
smallest change that passes it. And browser QA automation against a running
app, which produced the screenshots in the
[PIL-293 case study](../contributions/pil-293.md).

One standing rule, which exists because of the blank-page incident in
[Sprint 1 · Week 3](b/s1-w3.md#b7-ai-literacy):

!!! important "It does not get to tell me something works"
    A claim that a build passes, a test is unrelated, or a page renders has to
    arrive with the command and its output. Without that I do not accept it.

**Counting the corrections.** Anecdotes do not show a pattern; tallying them by
*cause* does. This tally changed how I work more than any single incident did.

| Cause | Count | Incidents |
|---|---|---|
| Claimed verified, verification too narrow | 5 | blank page from clean logs (×2), "all nine failures pre-existing", content-cap screenshot, `collectstatic` run locally then called green |
| A test that passed without testing anything | 4 | `</script>` slicing that hid the injection, `DEBUG` compared three wrong ways, a test skipped in CI only, an escape map that was a no-op |
| Inferred instead of checked directly | 4 | merge conflict never tested, tool called deprecated from its version number, `DJANGO_DEBUG` blamed before reading `ci.yml`, a reviewer's suggested fix applied before being run |
| Requirement known but not built into planning | 3 | OWASP missing from commits on PIL-168, then again on PIL-293, then PIL-338's "no claim here" never written down |
| Claim stronger than the evidence | 3 | PR split "required" by the rubric, Android build "blocked", a `refactor` commit claiming no behaviour change while carrying one |

Nineteen incidents, and the shape has shifted. The top two rows are **nine of
them**, and they are the same underlying mistake in two costumes: a conclusion
reached without the one check that would have settled it. Row 1 is believing my
own environment; row 2 is believing my own test.

Row 2 is new, and it only became visible once there were four of them. A test
that passes is not evidence that it would fail, and four times this project has
produced a green assertion over code that was wrong — twice because the
technique for reading the evidence excluded it, once because the setting being
compared was not the setting in force, once because the test never ran at all.
That is what moved manual mutation testing from something I did occasionally to
something every guard added after green now gets.

**What changed as a result**, in order of how much each has since caught:

1. **Screenshots replaced log tails** for anything user-visible.
2. **"Verified" must name its scope** — *which* files were run, which is what
   would have exposed the two untested ones.
3. **The OWASP item is chosen at slice-planning time**, not at commit time. Two
   misses of the same shape meant the remedy had to move earlier in the process
   rather than be applied harder at the end.
4. **Plans written before the work** — the
   [programming principles](b/s1-w3.md#b2-programming-principles) page states
   what PIL-340 will claim before its commits exist, so the claim can be
   checked against them instead of reverse-engineered from them.

Item 3 is still open, and the record got worse before it got better: PIL-338's
twelve commits carried no OWASP line at all. The honest reading is that a
layout-and-lifecycle ticket had no claim to make — but "there was none to make"
has to be *stated at planning time*, which is the discipline the remedy was
supposed to install. The security work the following week names its items in
every `green` commit, so the remedy works when the slice has a claim; it is the
decision that there is none which is still not being recorded. The two weeks
sit side by side in [Sprint 2 · Week 2](b/s2-w2.md#b6-security) and
[Sprint 2 · Week 3](b/s2-w3.md#b6-security), which is the clearest evidence
either way.

A fifth change, from [Sprint 2 · Week 3](b/s2-w3.md#b7-ai-literacy):

5. **Every guard added after green is proved by breaking what it protects.**
   Six such mutations in that week alone. This is the direct consequence of row
   2 of the tally above — it exists because four tests passed over broken code.

**Why the record includes my own mistakes.** Several entries make my own
earlier statements look wrong too — the Android blocker I reported as blocking
turned out to need only a config file present, and I had accepted the "nine
pre-existing failures" claim before CI contradicted it. That is deliberate. A
log of AI use containing no disagreements is not a log of AI use.

### Secrets handling

Not an OWASP item as such, but it is where mistakes are cheapest to make:

- `.env`, Firebase credentials and `google-services.json` are never committed.
  `.env` is a declared Flutter asset, so builds fail without it — which makes
  the temptation to commit it real.
- CI materialises `google-services.json` from a repository secret. When I could
  not build a debug APK locally without it, I reported the blocker rather than
  working around it.
- Local QA runs with a permissive CORS setting and a fake-Google-token flag.
  Both are development-only and documented as such. The CORS patch described in
  Sprint 1 · Week 3 was deliberately left **uncommitted** at the time, because
  the team said the gap was already being handled. Once that was cleared it was
  fixed properly in the backend instead — PIL-354,
  [be #97](https://github.com/bank-sampah-PILAH/pilah-be/pull/97) — so no local
  patch is carried any more.
