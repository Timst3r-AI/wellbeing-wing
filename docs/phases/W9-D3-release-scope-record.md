# W9-D3 — Release Scope Record

**Status:** Accepted by human reviewer, 2027-01-01. **Effective only on publication and remote verification.**
**Date:** January 2027
**Phase:** W9 — Application Release Scope and Contract
**Deliverable:** W9-D3 — Release scope
**Identity:** `W9-D3-RSR`, type `phase-record`
**Position:** the W9-D3 scope record, prepared behind the effective opening brief `W9-D3-RSB`. It answers the runway's third question at one named published commit. On its acceptance, publication and independent remote verification — and only then — the intended use, the first intended reader, the one supported environment, the shell decision route and the named crossings become fixed input for W9-D4 to W9-D7, each as what this record marks it to be. It opens none of them, and it selects nothing.
**Derived public baseline:** `17025c93c733699177f43e8cae43fc8e1394a96a`, the published and remotely verified W9-D3 opening-brief landing
**Governed by:** the W9-D3 opening brief (`W9-D3-RSB`), whole, as the assignment; the W9 runway (`W9-AR`), whole; ADR-0062, whole, consumed as fixed input and never re-decided, with the human act its landing records; the W9-D2 baseline record (`W9-D2-CBR`), consumed as fixed input at its stated scope, with the human act its landing records; the W9-D2 opening brief (`W9-D2-CBB`) for the classes and the closed set of routes; ADR-0006 and ADR-0008, whole, with ADR-0007; the checklist (`W2-D3`) rules 2, 4, 5, 7 and 8; ADR-0003; the W8 closure record (`W8-CR`) §9 and §11; and every record the fences of `W9-AR` §7 carry
**Tier at landing:** J — Judgment. Full ceremony.

---

**The runway asked what the proposed release is for, whom it is first written for, on what single environment it would first be supported, and by what route an application shell would ever be chosen. This record answers from the tracked bytes of one commit, the accepted records that govern them, the published landing messages and the standing proofs as they run there. It states one intended use, of the release as a project artefact; one first reader, as a class; and one environment, by class — each marked as the choice it is, because the sources fix the bounds of each and the content of none. It finds that the corpus holds no observed evidence about any application shell: what it holds is one evidence pass over headless slices, made to choose a runtime for the engine. It sets out what a selection would need and in what order, and reports seven points on that route as not established from the sources. It names four crossings, one of which the stated scope would need whatever shell were chosen. It selects no shell, gathers no evidence, authorises no crossing, answers no open decision and accepts no part of any release.**

## 1. What this record is, and what it is not

1. **This record is the scope the runway requires before the release contract**: *"scope lands before the release contract"* (`W9-AR` §6.1). It does the five things the runway's row assigns (`W9-AR` §6; `W9-D3-RSB` item 6): it states the intended use of the proposed release (section 3); it states the first intended reader (section 4); it names one supported environment (section 5); it sets out the route by which an application shell would be decided, with the evidence that decision would need (section 6); and it names the directory and dependency crossings the stated scope would need (section 7).

2. **This record is not:** a selection of an application shell, or the record that would take one · an evidence pass, or the authority for one · a claim that anything is supported, works or has been verified anywhere · a finding that any capability exists, or that any component is fit for, adequate to or ready for a release · an authorisation of any application, directory, dependency, manifest, packaging, fixture, demonstration, model contact or later deliverable · an answer to ADR-0062 decision 14 or a judgement of any build's effect · a workflow trace, an integration posture or a release criterion · or a repair of any record, derivative or line of code. *"A complete W9-D3 is scope stated, not capability begun and not a shell chosen."* (`W9-D3-RSB` item 53).

3. **How to read a marking.** Every point of sections 3 to 7 is marked as one of three things (`W9-D3-RSB` item 37). Where a point has a part of one kind and a part of another, each part carries its own marking.
    - **[carried]** — the point is fixed by a published source, which is cited. This record adds nothing to it.
    - **[choice]** — the sources leave the point open, and this record puts one answer to the human reviewer for acceptance, with the alternatives the sources leave open and what each would entail. A choice is never a finding, and accepting it supplies no more than the choice.
    - **[needed]** — the point would need evidence that does not exist or an authority that has not been given. The record names what is missing and the route to it, from the closed set of `W9-D2-CBB` item 21, and supplies neither. A point the sources themselves do not settle is held under this marking as *not established from the sources*.

    *"Scope accepted on paper is not evidence, not authority to build, and not a selection."* (`W9-D3-RSB` item 37).

4. **The terms are ADR-0062's.** The repository, a project artefact, a project run, the public reference application, a reference build, an installation, a local runtime, release evidence and a channel are used as ADR-0062 Part B defines them, and this record adds no term that narrows or widens one of them. ADR-0062 records of the public reference application that *"None exists"*, and nothing in this record says otherwise.

## 2. The baseline, and how it was read

5. **The object.** The repository at `17025c93c733699177f43e8cae43fc8e1394a96a`, re-grounded live before any reading: the local checkout, the fetched remote-tracking ref, the remote's own listing and the hosting service's branch record each stood at that commit, with the working tree clean. The commit tracks 454 files: 20 under `engine/`, 7 under `runtime/`, 4 under `scripts/`, 72 under `tests/`, 29 under `fixtures/`, 149 under `governance/`, 168 under `docs/` and five root files. **Every statement of this record is a statement about that commit and about no other.**

6. **The four sources, and no others** (`W9-D3-RSB` item 15): the tracked bytes at that commit; the accepted records that govern them, at the bytes their registry entries bind; the published landing commits, for what their messages record; and the standing proofs, as they run at that commit. The three named stale derivatives — the root `README.md`, `docs/governance/registry.md` and `docs/wellbeing-wing-concept-overview.md` — are cited here only as what they are, and nothing in this record rests on them (`W9-AR` §12). **This record relied on no planning summary, preparation note, exploratory sketch, stated preference or unpublished material of any kind** (`W9-D3-RSB` items 3 and 42).

7. **The standing proofs, as they run at the baseline.** The standing suite ran unaltered over the exact tree of the baseline commit: 852 tests run, 843 passed, 9 skipped, no failure and no error, with 5,019 subtest callbacks, under both runners; the nine skips are the nine stubs of the pending ledger. The public-safety scan in its normal mode read 454 tracked files with zero findings and 118 suppressions. **These are counts of proofs that ran and files that were read, and nothing more.** No statement of scope rests on a count, a green run or a silent scan, and *"existing suite results remain evidence about their own subject: they establish nothing about an application that does not exist."* (`W9-AR` §15).

8. **This record gathered no new observed evidence and created no evidence of behaviour** (`W9-D3-RSB` item 16). It ran no evidence pass, spike, benchmark, test installation or platform experiment, in the repository or outside it; installed no candidate anywhere; wrote no test and no proof module; authored no fixture, example, demonstration, mock-up or capture; and built no application, interface, caller or packaging. Where the evidence a statement would need does not exist, the gap is reported under **[needed]** and filled by nothing.

9. **The source-integrity work this record relied on, each at its actual reach.** All of it reads and counts, and changes nothing it reads; none of it is a standing proof, and none of it is evidence that a behaviour or a capability exists (`W9-D3-RSB` item 16; `W9-D2-CBB` item 12).

| Reading | What it does | Its reach, and no further |
| :---- | :---- | :---- |
| Enumeration of tracked files | Lists the files the baseline commit tracks under each top-level entry | The file names and counts at that commit. It says nothing of what a file does |
| Registry binding check | Recomputes, from the object bytes at the baseline, the content hash of every record this record depends on, against the hash its registry entry binds | That the bytes read are the bytes bound. It says nothing of what those records mean |
| Classification re-ground | Compares the baseline with the audited commit of the baseline record: which paths differ; that every path a relied classification reads is the same object at both commits; that every registry entry present at the audited commit is unchanged; and that the fence proof passes in a clean clone at the baseline | That the bytes a classification read have not moved. It re-makes and tests no classification |
| Citation check | Confirms that every registry identity this record cites resolves, that every path and test identity it cites exists at the baseline, and that every quoted passage occurs in a tracked file | That a cited thing is where this record says it is. **It does not show that a passage is quoted from the right place, or that it means what this record takes it to mean**: that is review-only |
| Landing-message check | Confirms that the two published commit messages relied on for human acts hold the passages this record carries | The words of those messages, and nothing of what was decided beyond them |
| Phrase search | Lists every tracked record under `docs/` and `governance/` in which the phrase *the review-package phase* occurs | That the phrase occurs where listed and in no other tracked record there. It does not find the same phase under another name |
| Reading of the fence proof | The standing proof of the two fences was read as source text, to state what it reads and against what | A reading of what the text does, made for this record. It is not a measurement, and no instrument was run to produce it |

10. **How far each governing record was read.** The opening brief pins entry points and binds every effective record whether listed or not (`W9-D3-RSB` item 44). This record states its own reach honestly. It read **whole**: the opening brief, the runway, ADR-0062, ADR-0006, ADR-0008 and the checklist. It read **for the parts cited**: the baseline record `W9-D2-CBR` (its sections 1 and 2; inventory item G-3; its sections 3.4 to 3.7; its section 4 as far as the end of the journey rows, with its section 4.4 and the fourteen criteria rows and its section 4.6; its section 5; its item 73; and its sections 7 to 13); `W9-D2-CBB` (items 12 and 21); ADR-0007, ADR-0004, ADR-0009, ADR-0010 and ADR-0043 (their decisions); ADR-0024 (decision 4); and `W8-CR` (§9 and §11). For every other record it names it read **the registry entry and the status line**, and cites that record as the opening brief and ADR-0062 carry it. **Where a record was not read whole, this record does not state that it contains nothing further.**

11. **The baseline record's classifications, re-grounded before they are relied on** (`W9-D3-RSB` item 11). Each classification of that record is a statement about one commit, `70fbc9f23c8a0ee4af42d9fc362da3b0876fee5d`: *"A classification is true of the commit it names: a later deliverable that relies on one at a later commit re-grounds it first."* (`W9-D2-CBR` item 83). The tracked tree at this record's baseline differs from that commit in four paths only: the baseline record itself, the opening brief `W9-D3-RSB`, the registry and the board. Every other tracked path stands at the same object at both commits, every path under `engine/`, `runtime/`, `scripts/`, `tests/` and `fixtures/` and every decision record among them; and every registry entry present at the audited commit is unchanged. On that ground, and on no other, this record relies on the following, each as the baseline record made it and no further.

| Relied on | As the baseline record holds it | Used in |
| :---- | :---- | :---- |
| G-3 | The dependency manifest at three exact pins: *tested*, for the two properties the fence proof holds, with the limit that *"A manifest under any other name, or a dependency declared by other means, is outside the check"* | Sections 5 and 7 |
| PD-9 | The first caller that ADR-0010 decision 3 specifies: published design. *"No caller exists"* | Sections 3 and 6 |
| PD-13 | The platform doctrine for any application shell: published design. *"No application shell has been selected"*, and *"no tracked code is a shell"* | Sections 5 and 6 |
| PD-1 to PD-4 | The four rooms: published design, each contract authorising no implementation | Section 3 |
| Item 12 and L-7 | Every standing proof is evidenced on one operating-system class only | Section 5 |
| L-5 | A lost passphrase is a lost vault, by decision: a fixed property | Section 4 |
| L-16 | Vault layout, naming, listing, indexing and search are deferred | Section 5 |
| Items 48 and 61, with the rows for RC-01 and RC-12 | What the capability map routes to this deliverable | Section 6 |

    **This record reads the word *tested* as that record uses it**: a statement of what a named proof exercises or a named check holds, and never a finding that anything is fit for, adequate to or ready for a release (`W9-D2-CBR` item 73). It found no classification wrong, and it upgrades, corrects and re-makes none.

12. **The baseline record's findings, carried as the human act left them** (`W9-D3-RSB` item 13). The human act that the baseline-record landing records in its published commit message accepted, on finding BF-1, the published milestone chains as evidence of historical authorisation within their recorded scopes, with the missing briefs retained as a limitation; and it directed that findings BF-2 to BF-8 be recorded as findings only. This record carries exactly that. It does not say that the briefs exist, and it adds no doubt the act did not leave. It repairs no finding and relies on none having been repaired. Where a statement of scope rests on something a finding touches, the finding is named:

| Finding | What of this scope rests on what it touches |
| :---- | :---- |
| BF-1 | Every statement that presupposes a caller of the tracked engine and the runtime (items 13, 24, 30 and 39): carried with the judgement the human act gave and the limitation it retained |
| BF-3 | The clause of the intended use that speaks of what authority each task used (item 13): the runtime's events are not joined to the engine's ledger store |
| BF-4 | The crossing for an application tree (item 48): the two posture proofs read the engine alone |
| BF-7 | The clause that speaks of recovering the installation (item 13): one assertion of the backup proof compares a value with itself |
| BF-8 | What the published instructions would have to say to the first reader about a lost passphrase (item 21): the key-loss sentence is not in the governed string catalogue |

    Findings BF-2, BF-5 and BF-6 concern parts of the engine that no statement of this scope names. The scope rests on them only as it rests on the engine as a whole, under the first row. They stand as reported.

## 3. Intended use

13. **The intended use, as one bounded statement.** **[choice]**, inside bounds that are **[carried]** (item 14).

> **The proposed public reference release is for one thing: to be a reference build of the governed pattern this repository publishes, so that the pattern can be run and examined on the synthetic material the release itself supplies — the common governed journey and one bounded task in each of the four rooms, as the runway proposes them; what information and what authority each task used; a refusal; the rights the build supports; and the recovery of the installation from the published instructions — with no model and no device, and claiming nothing that its retained synthetic evidence does not support.**

14. **Where each part comes from.** The sources fix the bounds of the statement and do not write it. The statement is the choice; its parts are these.

| Part of the statement | Source | Marking |
| :---- | :---- | :---- |
| *a reference build of the governed pattern* | *"It may be a reference build of the governed pattern, if decision 14 is ever answered so that one may be held here, and then only as each build's own judgement of effect allows (decision 15)."* (ADR-0062 decision 28). *"The public repository proves the pattern. Everything lived is elsewhere."* (the W7 runway, as ADR-0062 decision 13 carries it) | **[carried]** as a bound. That such a build may be held here at all is **[needed]**: decision 14 (section 9) |
| *run and examined on the synthetic material the release itself supplies* | *"It may hold code and synthetic material only."* (ADR-0062 decision 28); the north star's own words, *"with synthetic material"* (`W9-AR` §3); synthetic-only by construction (`W9-AR` §8) | **[carried]** |
| *the common governed journey and one bounded task in each of the four rooms*; *what information and what authority each task used*; *a refusal*; *the rights the build supports*; *the recovery of the installation from the published instructions* | The north star (`W9-AR` §3) and the journey and tasks of `W9-AR` §10, which are *proposed, not accepted* there: *"every permission below is W9-D4's to trace and none is settled here."* | **[carried]** as the runway's proposals. This record includes and removes no room, task or journey step |
| *with no model and no device* | *"The release must remain useful with no model and no device."* (`W9-AR` §3); the model-contact and device boundary (`W9-AR` §9) | **[carried]** |
| *claiming nothing that its retained synthetic evidence does not support* | *"A release may claim only what retained evidence in a lawful form supports"* (ADR-0062 decision 25); *"It may claim only what retained synthetic evidence supports, and nothing about any person's use."* (ADR-0062 decision 28) | **[carried]** |
| *for one thing* — that this, and nothing wider, is what the release is for | No source states the intended use. The runway asks for it (`W9-AR` §5 question 3) | **[choice]** |

    **The alternative the sources leave open** is to take the north star's own sentence as the intended use, without restating it. It would entail a statement written as what *"A person unfamiliar with this repository should be able to"* do, which ADR-0062 Part J admits only where the evidence for it takes a form its Part F permits, and it would state no purpose for the release at all. A statement that gave the release any wider purpose — a use for any person's own information, or any use beyond showing the pattern at work — is not an alternative the sources leave open: ADR-0062 decisions 28 and 30 bar a public record from stating it. The runway's sentence stays the measure and is not rewritten: *"W9 does not build toward that sentence. It decides what the sentence would have to mean, and what would have to be decided before any part of it could be built."* (`W9-AR` §3).

15. **The statement is of the release as a project artefact, and it stops where ADR-0062 stops.** **[carried]** *"The design is public; no one's use is."* and *"No public record holds, describes or depends on any real person's use."* (ADR-0062 decision 28). What item 13 says of running and examining is said of the build and of the synthetic material the release supplies. It says nothing of what any person does, would do or should do with a copy inside that person's own local runtime: *"the published sources do not say what a person may do with a copy inside their own local runtime"* (ADR-0062 decision 30), and this record does not say it either. **Any real-person adoption is a separate governed authority outside this repository.**

16. **An intended use is a statement of scope and never a claim.** **[carried]** (`W9-D3-RSB` item 19). It does not say that any capability exists: the four rooms are published design (PD-1 to PD-4), *"No caller exists"* (PD-9) and *"no tracked code is a shell"* (PD-13). It accepts no criterion and no part of any release contract: *"No release contract is accepted; this runway accepts none"* (`W9-AR` §4). And it is no diagnostic, therapeutic, crisis, legal, `certif-`, `complian-`, production-readiness, safety, correctness or approval statement of any kind (`W9-AR` §11).

17. **What stands between this statement and the standing law.** **[needed]** Two things, each carried from its source and neither settled here.
    - **The threshold.** The statement presupposes a reference build that a person could install and operate. That is ADR-0062 decision 14, open (section 9). **Route:** the human reviewer's own judgement, by its own accepted record.
    - **The review path.** The statement carries the common journey as the runway proposes it, and ADR-0062 Part J finds that journey *"Not within the standing law without a governing change"*: its step *"approve or decline through an authorised path"* needs Approved-status items in a store that is not a test store, which ADR-0010 bars. **Route**, as Part J states it: *"a new decision record on the review path, as ADR-0010 decision 5 requires and `W9-AR` §7 anticipates; W9-D4 identifies and sequences it."* This record does not remove the step to make the use fit, and it does not treat that record as made.

    **A bounded intended use can be stated, and item 13 states one. The release as the runway proposes it cannot be realised whole inside the standing law until that governing change is decided.** This record reports the issue and its route, and widens nothing to make the use fit (`W9-D3-RSB` item 19; `W9-AR` §8).

## 4. The first intended reader

18. **The first intended reader, as a class.** **[choice]**

> **The first intended reader is a reader who has never seen this repository and who can use a computer of the environment class of section 5 in the ordinary way. The release assumes of that reader what the table below states, and nothing else.**

| | What the release may assume before the published instructions begin | What it may not assume |
| :---- | :---- | :---- |
| **Knows** | How to use such a computer in the ordinary way: to start and close a program, to find and open a file, and to follow written steps in order | Anything of this repository, its records, its vocabulary or its history · programming, a command interpreter or a language toolchain · cryptography · any clinical or health knowledge |
| **Has** | The use of one computer of the environment class, on which the reader is able to install and remove software · local storage on it · the published instructions · the synthetic material the release supplies | Any account, network service, model or device · any software the instructions do not name · any material other than what the release supplies |
| **Can do** | Read the language the instructions are published in · operate the computer by the ordinary means of the environment class, the keyboard and the assistive means that class itself provides among them | Anything that would need help from the project: no channel to the project exists or is presumed (item 21) |

19. **The grounds of the choice, and the alternative.** The runway's own figure is *"A person unfamiliar with this repository"* (`W9-AR` §3), and it adds no other assumption. Its draft criteria speak the same way: a person who can install, start and remove the build *"from the published instructions alone"* (RC-01), and essential flows that are *"accessible and understandable"* (RC-12), each a draft accepted by nothing. ADR-0006 makes accessibility *"a first-class scored criterion"* (decision 5). **[carried]** Those are grounds for the class of item 18. **They do not fix it**: no source says what such a reader knows, has or can do. **[choice]** **The alternative the sources leave open** is a class of which more is assumed — a reader who can work at a command interpreter and can install a language runtime and its packages unaided.

| | The class of item 18 | The alternative |
| :---- | :---- | :---- |
| What the release would have to carry itself | Everything between the published instructions and a running build: a packaging decision no record has taken (item 24), and an interface such a reader can operate | Little beyond what is tracked: the reader would supply the language runtime and the three pinned packages |
| What it asks of the shell question | More: a shell whose interface meets doctrine decision 5 for this class, shown on observed evidence (section 6) | Less: the question could end with no shell, or with a caller of the kind the corpus already specifies as published design (PD-9) |
| Its relation to the runway's figure | It adds no assumption to that figure | It adds assumptions the runway does not make, and it narrows the class that RC-01 and RC-12 speak of |

    **Neither class is proposed because a shell or a caller is at hand: none is.** *"A scope that is convenient to state is not thereby supported, and a shell that is at hand is not thereby chosen."* (`W9-D3-RSB` item 43). Accepting the class of item 18 accepts a set of assumptions and nothing else.

20. **A class authored from nothing.** **[carried]** (`W9-D3-RSB` item 20). The reader of item 18 is not an identified person. It is drawn from no real person's characteristics, circumstances or needs, and its description carries no content of the kinds `W9-AR` §8 excludes. It states no age, condition, occupation, circumstance or purpose: every cell of the table is an assumption about what the release may take for granted, and none describes anyone.

21. **No channel to a reader, and no evidence about one.** *"no evaluation channel to a person exists or may be created"* (ADR-0062 decision 23). This record designs, proposes and presumes no way of observing, testing with or hearing from any person. **[carried]** Whether a reader of this class could in fact follow the release is a question of comprehension evidence, and *"The lawful form of any evidence that depends on a person's comprehension is unsettled"* (`W9-AR` §15). **[needed]** **Route:** W9-D6, named and not opened, which must settle the form inside ADR-0062 Part F. This record supplies no form. Nor does it decide what the published instructions would say; it carries one fixed property they would have to state plainly — *"a lost passphrase is a lost vault by decision, with no recovery path and none to be added"* (`W9-AR` §12; L-5) — and notes that the sentence which states it is not an entry of the governed string catalogue (finding BF-8).

22. **First is not a sequence.** **[carried]** (`W9-D3-RSB` item 21). A reader named first is not a statement about any later reader. None is scheduled and none is implied.

## 5. One supported environment

23. **The environment, named by class.** **[choice]**

> **The one environment the release would first be supported on is a single computer of the operating-system class that the runtime-selection record names *"Windows-class"*, used locally by whoever operates the build.**

    It is named by class and no finer: *"environment evidence is stated at class level only"* (ADR-0062 decision 12), with no machine-identifying detail beyond operating-system class (ADR-0007 decision 4). **[carried]** This record therefore names no version, edition, architecture, hardware, configuration or machine.

24. **What the class includes that a release would depend on, and what it leaves out.**

| Part of the environment | What the sources say of it | Marking |
| :---- | :---- | :---- |
| The operating-system class | Named in item 23 | **[choice]** (item 28) |
| One machine, used locally, with no server component | *"The Wing runs on the user's machine; no server component exists in the first release."* (ADR-0006 decision 1) | **[carried]** |
| Local storage on that machine | The engine seals to a store its caller supplies. How a vault is laid out, named and listed there is deferred (L-16) and is an open decision of the corpus (`W9-D2-CBR` item 76) | **[carried]**, with that decision open |
| The keyboard, and the assistive means the class itself provides | Accessibility is a scored criterion of the doctrine (ADR-0006 decision 5). The draft criterion RC-12 names *"Keyboard and assistive-use checks in the supported environment"*, and is accepted by nothing | **[choice]** that they are part of the environment named. Any evidence about them is **[needed]** (item 26) |
| No network connection, account or external service | The doctrine bars a server component, unobserved transmission, background processes and automatic updates (ADR-0006 decisions 1 to 4). That the release depends on no external service at all is the wording of the draft criterion RC-02, accepted by nothing | **[carried]** for what the doctrine bars; **[choice]** for the rest |
| No model and no device | *"The release must remain useful with no model and no device."* (`W9-AR` §3); `W9-AR` §9 | **[carried]** |
| What a build needs beneath it: whether the environment must already hold the language runtime the tracked engine and runtime are written for, with the three pinned packages (G-3), or the build carries what it needs | A packaging decision. ADR-0006 deferred packaging specifics to its selection record; ADR-0008 took *"no packaging or distribution decisions"* and records the packaging path as *"assessed, not exercised"* | **[needed]** — *not established from the sources*. **Route:** the record that selects a shell (item 39), or a later runway, brief and Tier F authorisation |
| The least resources a machine of the class must have | No source states any | **[needed]** — evidence of the configurations actually tested (item 26) |
| Left out: every other operating-system class; any mobile or hosted setting; any arrangement of more than one machine | *"no mobile posture; no hosted anything"* (ADR-0006, *Non-goals*). Of other operating-system classes the sources say only that verification is deferred (item 27) | **[carried]** for the mobile and hosted settings; **[choice]** for the rest |

25. **Naming an environment is a decision of scope. That anything is supported there is a claim, and a claim follows its evidence** (ADR-0062 decision 25). **[carried]** Nothing is supported on the named class today: no build exists. What observed evidence the published corpus holds about that class, and of what:

| Evidence | Of what | Its reach |
| :---- | :---- | :---- |
| The first spike pass of the runtime-selection record, made on that class as its single target (ADR-0008) | Three headless thin slices built to choose a runtime for the engine, one of which did not run (item 37) | By that record's own account it *"is sufficient for this selection"*, the selection of the engine's runtime in *"the environment where development actually happens — not cross-platform release confidence"*. It is evidence about those slices |
| The standing proofs, as they run at this baseline (item 7) | The engine, the runtime, the scripts and the governed registers | Every standing proof the baseline record cites is evidenced on one operating-system class only (`W9-D2-CBR` item 12 and limitation L-7). *"they establish nothing about an application that does not exist."* (`W9-AR` §15). Two standing proof findings vary with the line-ending conversion of the checkout on that class, and are carried unsolved (`W8-CR` §9 row 24) |

    The corpus publishes no other observed evidence about the class.

26. **What a claim of support would still need.** **[needed]** A public reference release is a specified build that *"meets its own accepted contract for function, comprehension, security and maintenance, on the configurations actually tested"* (`W9-AR` §4). A claim that the release is supported on the named class would therefore need: a build, which needs the judgement in decision 14 and a later runway, brief and Tier F authorisation; an accepted release contract, which is W9-D6's and does not exist; the configurations within the class on which the build was actually exercised, stated — the draft criteria name a clean-environment exercise (RC-01), keyboard and assistive-use checks (RC-12) and a versioned compatibility matrix (RC-13), each a draft accepted by nothing; and observed silence for that build (ADR-0062 obligation B6). **This record supplies none of it.**

27. **One environment first settles nothing about any other.** **[carried]** Verification on other systems is deferred, and its trigger is an open question of the corpus: *"Cross-OS verification trigger — define at packaging/release planning, not before."* (ADR-0008 open question 4; `W9-D2-CBR` item 76). This record carries that question at its published standing and defines no trigger. Its choice relates to the question in one way only: to name first the class on which the existing evidence was observed calls for no verification on another system, so the choice neither meets the trigger nor moves it. This record makes no statement about any other environment: none is excluded for the future, none is scheduled, and none is said to be unsupported for any reason but that nothing has been observed there.

28. **The grounds of the choice, and the alternatives.** The named class is the only operating-system class on which the published corpus holds observed evidence of any kind (item 25). **[carried]** That is a ground for naming it first. **It does not fix the choice**: the runway asks for *"one supported environment"* and names none. **[choice]** **The alternatives the sources leave open:** to name another operating-system class, which would entail that before anything is observed there *"a further evidence pass runs under the same rules"* (ADR-0008, *Single-OS sufficiency*), on a class of which the corpus holds no observation, and that the trigger of item 27 be defined first. To name the environment more finely is not open (item 23), and to name none is not open either: the runway's row requires one. **The class is not named because a shell for it is at hand: none is** (PD-13).

## 6. The application-shell decision route

29. **This record sets out the route and selects no shell.** **[carried]** ADR-0006 fixed doctrine and deferred selection: *"No app-shell selection"* is made by it or by its selection record (decision 6), and that record *"selects no app shell, no surface stack, and reopens no doctrine"* (ADR-0008). The runway carries the same state — *"No application shell has been selected"*, and *"selection needs its own record with observed evidence"* (`W9-AR` §7) — and bars this phase from selecting *"an application shell without observed evidence under ADR-0006"* (`W9-AR` §11). **This record is not that selection record** (`W9-D3-RSB` item 25). It treats no class as chosen, favoured or excluded beyond what ADR-0008 already records.

### 6.1 What the sources mean by an application shell

30. **The sources name an application shell and do not define one.** What they say of it — **[carried]**:
    - ADR-0006 narrowed its own decision to what the engine needed: *"the shell question is deferred to the review-package phase, decided with a working engine as evidence"* (*Context*), because *"a shell chosen without a working engine is chosen on aesthetics"* (*Options considered*).
    - It drew candidates from *"three classes — a lightweight native-shell class, a local-process class, and a bundled-runtime class"*, and kept the concrete list out of the record *"so the landed doctrine names categories, not products"* (decision 7).
    - ADR-0008 selected, **for the engine spine**, *"the local-process / headless engine class"*. It rejected the bundled-runtime class for the spine, adding that *"It may remain a future surface candidate"* if a later phase revisits it. It held the native-shell class *"Deferred, not rejected"*. It names an app shell and a surface stack as two things it does not select, and it describes the engine as *"headless by accepted shape — one governed core, many callers, no privileged path"*.
    - The corpus specifies one caller and holds none. The first caller of ADR-0010 decision 3 — intake, status and provenance inspection, export and backup, with review and approval excluded — is published design, and *"No caller exists"* (`W9-D2-CBR` PD-9). ADR-0062 defines the public reference application as *"Tracked source for a runnable caller of the sealed engine and the runtime."*
    - *"no tracked code is a shell"* (`W9-D2-CBR` PD-13).

    **Where they stop.** **[needed]** No source says whether a caller with no window is an application shell; whether the app shell and the surface stack that ADR-0008 names separately are one selection or two; or what, exactly, a selection record would select. This record adds no definition from preference (`W9-D3-RSB` item 26). It uses the words as the sources use them, speaks of candidate classes and never of products, and holds the object of a selection as *not established from the sources* (S-1 of item 40).

### 6.2 The doctrine any candidate must meet

31. **ADR-0006 decisions 1 to 5, exactly as published**, *"binding on any candidate"*. **[carried]** They are conditions on any shell and on any build made with one.

| Decision | The doctrine, in its own words |
| :---- | :---- |
| 1 | *"Local-first native execution."* *"The Wing runs on the user's machine; no server component exists in the first release."* |
| 2 | *"Verifiably telemetry-silent — proven by observation, never by documentation trust."* *"A stack whose telemetry, crash reporting, or phone-home cannot be provably and completely silenced is disqualified regardless of other merits."* |
| 3 | *"No background processes."* *"The Wing runs when the user runs it: no daemons, no launch agents, no schedulers."* |
| 4 | *"User-initiated updates only."* *"No auto-update machinery may be inherited from the stack by default."* |
| 5 | *"Accessibility is a first-class scored criterion"*, *"not a later patch — future surfaces inherit whatever the stack makes possible."* |

32. **The fences a shell would meet whatever its class**, each carried as published and none weakened to make a class fit (`W9-D3-RSB` item 27). Where a fence is quoted, the words are the runway's statement of it (`W9-AR` §7). **[carried]**
    - **Plaintext residue** (ADR-0004): *"nothing decrypted persists past task end, logs are plaintext-free in every build configuration, and the enumerated artefact classes — content caches, previews, serialised interface state holding content — are forbidden without their own record"*.
    - **The review posture** (ADR-0010): *"nothing real becomes Approved until real review surfaces exist; a review command is a review surface in any medium; user acts are constructed only in the test tree; reversal needs a new decision record"*.
    - **The surface contract** (ADR-0043): *"a surface writes nothing and persists nothing; recording a human act requires a future governed record creating a lawful store"*.
    - **The engine import cap** (ADR-0009), and **the runtime's separation from the sealed engine** in both directions (ADR-0024 decision 4).
    - **The notification fence** (`W2-D3` rule 7): *"anything that contacts a person outside an active session is the notification layer, which does not exist and may not be built without its own record"*.
    - **Every path the standing law forbids** (ADR-0062 Part H): no automatic transmission of anything, and no path defined in application code by which content an installation holds, or a record of its operation or use, could reach the project.
    - **The model-contact and device boundary** (`W9-AR` §9), whole.

### 6.3 The evidence a selection would need, stated before any exists

33. **What must be observed, and may not be read.** **[carried]** Silence is proven *"by network capture at install, first run, idle, and exit"* (ADR-0006 decision 2), and *"Vendor documentation claiming silence is an input to where to look, never evidence of silence itself."* The same obligation falls on a build: the landing that first creates a runnable build bears observed silence, whose reach is *"the build, configurations and moments captured, and no further"* (ADR-0062 obligation B6).

34. **What a record that selects would have to show.** ADR-0006 required of its own selection record that it *"must show, item by item, how the chosen stack satisfies doctrine decisions 1–5, with the network-capture result for decision 2 summarised explicitly"* (*Testing / evaluation requirements*). Whether a record that selects a shell owes the same: the substance is **[carried]** — decisions 1 to 5 are *"binding on any candidate"*, and the runway asks which shell *"satisfies the standing platform doctrine on observed evidence rather than on preference"* (`W9-AR` §5 question 3), so a record that selected a shell without showing each of the five on observed evidence would not meet the runway's own words. The form is **[needed]**: ADR-0006 wrote the requirement of the record it planned, and no source repeats it in terms for a shell. That a shell's selection record must take that item-by-item form is *not established from the sources* (S-2).

35. **The criteria a selection would be scored against.** ADR-0006 fixed eight scored criteria: *"telemetry silence (network capture, per decision 2); residue behaviour (what the stack writes where — ADR 0004 compatibility); crypto-binding quality and memory-handling honesty; footprint and startup; packaging/signing path; accessibility behaviour of the slice; update posture (shippable with all auto-update machinery absent); transitive dependency surface."* (decision 9), and held that *"The selection record inherits a fixed scoring table it cannot quietly amend."* Whether those criteria govern a shell selection too: ADR-0006 fixed them for the spike of its own plan, and the scope of that plan is *"runtime + crypto-binding quality + residue behaviour + packaging path"*, with no shell (decision 6). ADR-0008 scored candidates of all three classes against them, the native-shell class among them, and deferred that class's evaluation to a later phase without saying on what table. **That the eight criteria are the table for a shell selection is *not established from the sources*, and no other table is established either** (S-3). **[needed]** What the sources do fix is narrower. Four of the eight restate doctrine that binds any candidate: silence (decision 2), residue (ADR-0004), accessibility (decision 5) and update posture (decision 4). The sources name no criterion for a shell beyond the eight. And ADR-0006's own reason for fixing its table first holds of any table: *"Fixing the criteria before the evidence prevents the classic failure (scoring rigged post-hoc around a favourite)"* (*Rationale*). **This record adds no criterion, removes none and adjusts none toward any class** (`W9-D3-RSB` item 28).

36. **The slice a pass would build.** ADR-0006 set *"One identical thin slice per candidate:"* *"create an encrypted store with a candidate crypto binding, import one synthetic file, read it back, terminate — then measure."* (decision 8). That slice exercises a store and shows nothing to a reader: it is a slice for choosing a runtime. **What slice a pass made for a shell would build is *not established from the sources*** (S-4). **[needed]**

### 6.4 The observed evidence that exists, at its real reach

37. **One evidence pass is published, and it was made to choose a runtime for the engine.** **[carried]** ADR-0008's evidence summary is *"the spike's only lasting public trace"*. The pass was made on one operating-system class as its single target. *"Three primaries were authorised."*, one from each candidate class, each to build an identical thin slice of the kind item 36 quotes, *"in disposable workspaces outside the repository, since deleted in full"*. For each, what the record reports, kept apart as the record itself keeps it:

| Candidate class | What was observed | By what method | What was assessed, documented or not observed | What it does not reach |
| :---- | :---- | :---- | :---- | :---- |
| Local-process | The slice completed. No connection during a held run. No residue beyond the intended store file. Its footprint, its start time and a dependency surface of three packages | Sampling of the connection table during a held run: *"full packet capture unavailable this pass — method limitation recorded"* | Packaging and signing: *"assessed, not exercised"*. Accessibility and update posture: stated in the comparison, with no observation described | No capture at install, first run, idle and exit. No interface: the slice was headless |
| Bundled-runtime | The slice completed, with findings: secure-buffer allocation was unavailable to it, and its runtime *"wrote serialized state unprompted"*, with no window open. No connection across its process tree during the hold. Its footprint, its start time and a dependency surface of eighty-nine packages | The same | Packaging and signing: assessed. Accessibility and update posture: stated in the comparison, with no observation described | The same. Nothing of an interface built on that class |
| Native-shell | Nothing of the slice: the candidate *"failed fast at the toolchain gate"*. What was observed is that a toolchain it needs was absent from the evaluation environment | The attempt to build | Silence, residue, crypto binding and footprint: *"not observed"*. Dependency surface: not measured. Packaging: assessed from documentation. Accessibility and update posture: documented | Everything about the class except its entry cost in that environment at that pass: *"no product judgment can honestly be made from an unrun slice"* |

38. **What that evidence establishes about a shell.** **[carried]**, from the runtime-selection record's own account of its method and its limits. It is evidence about three headless slices, at one pass, on one operating-system class, of the candidates as they then stood. **It holds no observation of any shell**: no slice presented anything to a reader, no interface was built, and no accessibility behaviour was observed. For silence it holds no observation that meets the method of decision 2 for any candidate: sampling a connection table during a held run is not capture at install, first run, idle and exit, and the record says so of itself. For the two classes whose slices ran, it holds observations of the runtime each slice ran on — what it wrote unprompted, what it could not allocate, how large it was. Those are observations of those slices, and not of a shell made with either. For the class whose slice did not run, it holds entry cost and nothing more, *"not as product evaluation"*. **This record counts nothing else as observed evidence about a shell, and the published corpus holds nothing else.** The standing proofs are evidence about the engine and the runtime (item 7); and of the two standing checks that bear on transmission, *"Neither sees a dynamic import, reach through another module, or any other means of communication, and neither proves that a path is absent."* (ADR-0062 obligation B6).

### 6.5 The route

39. **The route, in order, from the sources.** Each step is marked. **The record states the route. It does not walk it.**

| Step | What the sources fix — **[carried]** | What they leave — **[needed]** |
| :---- | :---- | :---- |
| **1. The object, the criteria and the slice are fixed before any evidence is gathered** | The reason for fixing a table first (item 35) | What a selection would select (S-1); the table (S-3); the slice (S-4) |
| **2. An evidence pass is authorised, and its candidates and its systems are confirmed** | ADR-0006 left the concrete candidate list to be *"confirmed at spike kickoff by the reviewers"* (decision 7), and the number of systems to its open question 1, *"decided at kickoff"*. Its own gate made its spike lawful: *"The spike may run only after this record and its paired policy are published."* ADR-0008 left a further, smaller pass to be authorised by a later brief, if design needed it | Whether ADR-0006's gate reaches a pass made for a shell, which its decision 6 puts outside its scope, and by what act or record such a pass is authorised (S-5). Whether a pass is ever authorised, with which candidates and on which systems, is the human reviewer's judgement (`W9-D3-RSB` item 55). Nothing in W9 gives it |
| **3. The pass runs under the rules of project work** | Item 41 | — |
| **4. A record selects a shell on that evidence, or records that none is selected** | *"selection needs its own record with observed evidence"* (`W9-AR` §7). The one selection record the corpus holds is a decision record (ADR-0008). What that record must show is item 34; whether the tracked engine is the *"working engine"* ADR-0006 asks for is a judgement the record would have to carry | The form of the showing (S-2). The judgement about the engine (S-7). The packaging decision that ADR-0006 deferred to its selection record and ADR-0008 did not take (item 24) |
| **5. That record has a place in the programme** | ADR-0006 and ADR-0008 place the shell question in *"the review-package phase"*, and ADR-0008 adds that *"Native-shell evaluation belongs to the future review-package / app-shell phase"*. The runway routes the question through this deliverable, and says that *"Every W9 deliverable is a governed document."* (`W9-AR` §1) | Where the record sits, and whether a pass may run while W9 is open (S-6) |
| **6. The two open triggers are defined by their own acts** | Item 42 | Both triggers |
| **7. The question may end with no shell selected** | Item 43 | What then becomes of the release as proposed |

40. **The points the sources do not establish.** **[needed]** Each is held as *not established from the sources* and filled by nothing. None is a stop: *"a gap is not a stop"* (`W9-D3-RSB` item 49).

| | The point | What is missing | Route, from the closed set |
| :---- | :---- | :---- | :---- |
| **S-1** | What a selection would select: what an application shell is; whether a caller with no window is one; whether the app shell and the surface stack are one selection or two | A source that defines the term, or the object of the selection | A need whose route the published sources do not identify. It would have to be settled by, or before, the record of step 4 |
| **S-2** | Whether a shell's selection record owes the item-by-item showing in the form ADR-0006 set for the runtime | A source that says so of a shell | The selection record itself: a decision record the sources expressly require and have not yet named or allocated (`W9-AR` §7) |
| **S-3** | Whether the eight criteria of ADR-0006 decision 9 are the table for a shell selection | A source that fixes a table for a shell | As S-1, and before any evidence is gathered |
| **S-4** | What slice a pass made for a shell would build | A source that sets one | As S-1, and before any evidence is gathered |
| **S-5** | By what act or record an evidence pass made for a shell is authorised | A source that extends ADR-0006's gate to a shell, or an act that authorises a pass | The human reviewer's own judgement, which the opening brief reserves (`W9-D3-RSB` item 55) |
| **S-6** | Where the selection record sits. The phrase *"the review-package phase"* occurs in four decision records, ADR-0006, ADR-0008 and ADR-0010 among them, and in no runway, brief or closure record but the opening brief, which quotes it. Nothing that uses it identifies the phase with W9, with any later phase or with any of the runway's labels, which are *"planning labels, not phases"* (`W9-AR` §16). Whether a selection record could land inside W9 once its evidence existed, and whether a pass may run while W9 is open, are not said | A source that places the phase, or the record | A need whose route the published sources do not identify |
| **S-7** | Whether the tracked engine is the *"working engine"* that ADR-0006 makes the condition of a shell decision | A judgement. The baseline record classifies the engine's items and makes no fitness statement (`W9-D2-CBR` item 73), and this record makes none | The human reviewer's own judgement, carried by the record of step 4 |

41. **Under what rules a pass would run.** **[carried]** An evidence pass, if one is ever authorised, is project work: a project run, *"wherever it runs and on whoever's machine"*, whose products are project artefacts (ADR-0062 decision 3). It therefore uses synthetic material only — *"Every development artifact — local debugging included — uses synthetic fixture data only."* (ADR-0007 decision 1). It carries no machine-identifying detail beyond operating-system class (ADR-0007 decision 4; ADR-0062 decision 12). Its raw output stays where it was made: *"Raw logs never leave the workspace."* (ADR-0006 decision 11). It is *"Disposable, outside the repo, never committed."* (ADR-0006 decision 10). And nothing of it enters the repository except a public-safe evidence summary inside the record that selects: *"Spike artifacts never become product artifacts — not by copy, not by paste."* (ADR-0006 decision 12; ADR-0007 decision 5). Whether ADR-0006 decisions 10 to 13 govern a pass made for a shell by their own words: they are written of the spike of ADR-0006's plan, and ADR-0008 extends them in terms to one further pass, the one for other systems — *"a further evidence pass runs under the same rules"*. For a pass made for a shell the opening brief states them as the rules (`W9-D3-RSB` item 31), and ADR-0007 and ADR-0062 bind every project run without that question arising. So the rules bind such a pass whichever way ADR-0006's own words are read, and this record leaves that reading where the sources leave it. **No part of this is authorised by the opening of W9-D3 or by the acceptance of this record.**

42. **The two triggers the runtime-selection record leaves open**, each carried at its published standing and neither defined here. **[carried]** For verification on other systems: *"Cross-OS verification trigger — define at packaging/release planning, not before."* (ADR-0008 open question 4). For the return of the native-shell class to evaluation: *"Native-shell revisit trigger — the review-package phase's kickoff should say whether the class re-enters evaluation there."* (ADR-0008 open question 5). The second hangs on the same unplaced phase as S-6.

43. **The question may end with no shell selected.** **[carried]** The runway asks which application shell, *"if any"*, satisfies the doctrine. If no candidate satisfies decisions 1 to 5 on observed evidence, none is selected, and the doctrine is not weakened to admit one. **[needed]** What would then become of the release as proposed — changed, or left as it is — is an unmade human decision the register already carries (`W9-D2-CBR` item 80). This record does not take it.

44. **What the capability map routed here, answered within this assignment** (`W9-D3-RSB` item 14). **[carried]** For every step of the journey the baseline record names *"W9-D3 for the shell in which the step would appear"*; for RC-01, *"W9-D3, for the shell and the environment"*; and for RC-12, W9-D3 again. This record answers with an environment named (section 5) and a route set out (this section). **It closes none of those entries**: no shell exists for a step to appear in, and each row keeps every other need it lists.

## 7. Directory and dependency crossings, named and not authorised

45. **The two fences, and the proof that holds them.** **[carried]** The directory and root-file fence (`W2-D3` rule 4): *"No implementation directories until a phase document explicitly authorises them, by name."*, with root files inside it — *"otherwise a new or modified root file is treated as a fence crossing, exactly as an unauthorised directory would be"*. The dependency fence (`W2-D3` rule 5): *"Any new dependency manifest or package is a named fence-crossing requiring explicit human approval before it exists in a commit. Zero-dependency alternatives must be stated alongside any crossing request."* The standing proof of both is `tests/test_repo_state.py`, which ADR-0062 obligation B9 records as *"Mechanical; standing"*. Its reach, as its source reads at the baseline: it reads the names of the top-level entries of the working tree, tracked or not, against one authorised set, and refuses six directory names outright; it refuses eleven manifest file names anywhere in the working tree, and a file named as the approved manifest anywhere but the root; it compares the approved manifest's lines with the three pins; and it refuses a test file outside the test tree. **Its fence checks read the content of no root file but the manifest**, and *"A manifest under any other name, or a dependency declared by other means, is outside the check"* (`W9-D2-CBR` G-3).

46. **The crossings the stated scope would need.** **[needed]** Four are named, and each would need an authority that has not been given. One follows from the scope as stated; three would follow only from a selection or a decision that has not been made. **None is authorised, allocated or reserved.**

| | What would cross, as a kind of thing | The fence, and what holds it | What of the stated scope needs it | From the scope as stated, or only from a shell not yet selected | Zero-dependency alternative | The authority it would need and does not have |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **X-1** | A tracked home for application source: the source of a runnable caller of the engine and the runtime | Rule 4; the proof's check of top-level names | The intended use (item 13). A reference build is made from tracked source, and of that source ADR-0062 records that *"None exists"* | **From the scope as stated**, whatever shell were selected and if none were. The runway anticipates *"at least one new top-level directory for an application layer"*; whether more than one would follow depends on a selection | Not a dependency | *"Any application directory is a Tier F fence crossing"* (`W9-AR` §7): a later runway, brief and Tier F authorisation (`W9-AR` §1) |
| **X-2** | A new root file, or a change to an existing one | Rule 4. A new root file is refused by the proof's check of names; a change to an existing root file other than the manifest is outside its fence checks, and is review-only | Two possible needs. The entry point of the published instructions, if it is a root file: the root `README.md` is the front page a reader unfamiliar with the repository meets first, and is a stale derivative whose repair decision is unmade (`W8-CR` §9 row 26). And any root file a selected class, or a packaging decision, would bring | The first is *not established*: the instructions could be held under `docs/`, where no fence is crossed, and where they begin is undecided. The second would follow **only from a shell not yet selected**, or from a packaging decision not yet taken | Not a dependency | An accepted landing brief that names the exact root file and its purpose (rule 4). For the front page, also the derivative repair decision, which is the human reviewer's |
| **X-3** | A new package, or any change to the three exact pins | Rule 5; the proof's comparison of the manifest's lines | Nothing in the scope as stated: the engine and the runtime stand on the three pins (G-3) | **Only from a shell not yet selected**, or from a packaging decision not yet taken | An application layer, and any shell, that uses only the three pinned packages and what the language runtime itself provides. Whether that alternative can meet doctrine decision 5 for the reader class of item 18 has not been observed | Explicit human approval before it exists in a commit (rule 5); a later runway, brief and Tier F authorisation |
| **X-4** | A new dependency manifest | Rule 5; the proof's check of manifest names | Nothing in the scope as stated | **Only from a shell not yet selected** whose class brings its own manifest, or from packaging tooling that needs one | The one approved manifest, unchanged | As X-3 |

    A tracked home for application source placed inside a directory that already exists would trip no check of names, and would need the same authority: *"The first line of application code, the first new directory and the first new dependency belong to no W9 deliverable, and each would arrive only behind its own later runway, brief and Tier F authorisation."* (`W9-AR` §1).

47. **Naming is not reserving.** **[carried]** This record allocates no directory name, package, manifest or version, and reserves none. The words *a tracked home for application source* are a description, and not a proposal to be carried out. *"A crossing that depends on the shell is named as conditional on a selection that has not been made, and is never used as a reason to make one."* (`W9-D3-RSB` item 34). And of every crossing: *"This runway may name anticipated crossings; it authorises none."*, and *"Each arrives behind its own authority, or it does not arrive."* (`W9-AR` §7). The same holds of this record.

48. **What a crossing would meet beyond its fence.** **[carried]** An application tree would hold the first application artefacts. ADR-0062's obligations B1, B3, B5 and B6 over application artefacts fall to the landing that first creates one, each *"a debt, not a receipt"*. The two posture proofs of ADR-0010 read the engine alone (finding BF-4): a caller in any other tree is outside their reach until a change of proof is authorised by its own record. And the proof of item 45 refuses a test file outside the test tree. These are named so that the authority a crossing would need is not understated. None is discharged here.

49. **The other anticipated crossings stay where the register carries them** (`W9-D2-CBR` item 77; `W9-D3-RSB` item 35). They are not directory or dependency crossings. The stated scope rests on three of them; it names them for that reason and takes none. **[needed]**
    - **The decision record on the review path**, on which the journey step of item 17 rests.
    - **A governed record creating any lawful store an application would need**, on which that step, and any record of a human act, rests (ADR-0043).
    - **The decision records for the rights operations not yet built**, on which the clause *the rights the build supports* rests.

    Which rights a build would support, and every permission in the journey and the tasks, are W9-D4's to trace.

50. **One thing this record cannot place.** **[needed]** Where a reference build would be made, in what form, and how the project would publish it are packaging and distribution decisions that no record has taken (item 24). The proof of item 45 reads the working tree as it stands, so a built object or a build's output inside a working tree would be read by it. Whether that would be a crossing depends on a decision that has not been made, and this record names none for it. **Route:** the record that selects a shell, or a later runway, brief and Tier F authorisation.

## 8. What is put for acceptance, and what acceptance would not supply

51. **Each statement of scope is put for acceptance as what it is, and acceptance supplies no more than that** (`W9-D3-RSB` item 36).

| What this record puts to the human reviewer | As | What its acceptance would not supply |
| :---- | :---- | :---- |
| The intended use of item 13 | A **[choice]**, inside carried bounds | That any capability it mentions exists; any release criterion or part of a release contract; any claim; an answer to decision 14; the review-path record |
| The first intended reader of item 18 | A **[choice]** | Any evidence about a reader; any channel to a person; the lawful form of comprehension evidence, which is W9-D6's |
| The environment of item 23, with the parts of item 24 marked as chosen | A **[choice]** | Evidence that anything is supported there; any statement about another environment; the trigger for verification on other systems |
| The route of section 6 | **[carried]** where the sources fix it; seven points **[needed]** (item 40) | A shell; a selection record; an evidence pass, its candidates or its systems; an answer to any of S-1 to S-7 |
| The four crossings of item 46, named | X-1 from the scope as stated; X-2 to X-4 conditional | Any crossing; any name, package or version; the later runway, brief and Tier F authorisation each would need |

52. **Three choices, and no more.** The intended use, the reader and the environment are the only points this record puts forward as choices. Everything else in sections 3 to 7 is carried from a source or is still needed. If any one choice is refused, every carried and every needed point stands as it is.

## 9. Decision 14, carried open

53. **This record relies on neither answer to ADR-0062 decision 14.** What the last exclusion family denotes for a reference build that a person could install and operate is *"not decidable from the published sources"* (ADR-0062 decision 36), and *"no later W9 deliverable may rely on a reference build being lawful to hold here, and none may rely on its being unlawful"* (ADR-0062 decision 15).

54. **Every statement of scope that presupposes such a build carries decision 14 as an open dependency**, with both consequences that decision 15 sets out and neither chosen: the intended use (item 13); the reader's installing and operating a copy (item 18); the environment a build would be supported on (item 23); the shell a build would be made with (section 6); and every crossing of item 46. If the clause is judged to bar that class, the build *"needs a different home"*: this record says that in those words and no more, and it designs, names and prepares no such home. If the clause is judged not to bar it, *"every element of the proposed release that needs a build is within the standing law only under the rules of Parts C to H"*. And on either answer, *"every landing that would hold or publish a build owes its own judgement of effect under the eleventh family, over its exact bytes, in a fresh P4b act"*.

55. **No statement here bears on decision 14 in either direction, and none is drafted so that only one answer would leave it standing.** The intended use, the reader and the environment say what a release would be for, for whom first and on what, if one may be held here. The first answer would not withdraw them and the second would not confirm them: they describe a release, and not where it may be kept. That a scope can be stated is no evidence of what the clause denotes. *"No later deliverable may supply either by drafting, by scope, by a criterion or by a count of proofs."* (ADR-0062 decision 43).

## 10. The dependency register, carried, and what this scope adds

56. **The register of `W9-D2-CBR` section 7 is carried whole, at its published standings. No dependency is resolved, ranked, converted or reclassified by being carried** (`W9-D3-RSB` item 39). The source entry governs. The table states which entries this scope touches, and how.

| Entry of the register, with that record's item | Its standing, as published | Touched by this scope |
| :---- | :---- | :---- |
| Decision 14 (its item 75) | Open | Every statement that presupposes a build (section 9) |
| Each later build's own judgement of effect (its item 75) | Owed at that build's own landing, in a fresh P4b act | Carried. Nothing here supplies one |
| The reading of decision 9, and the ten extensions (its item 75) | Accepted, by the human act that the ADR-0062 landing records | Consumed as accepted, and not re-decided |
| The review-path decision record (its item 75) | Required by ADR-0010 decision 5; not taken; W9-D4 identifies and sequences it | The journey step the intended use carries (item 17) |
| The shape of any demonstration, example or evidence artefact (its item 75) | Not decided | Not touched: this record authors none |
| The form of release evidence (its item 75) | W9-D6's to settle | Comprehension evidence for the reader (item 21); what a claim of support would need (item 26) |
| Obligations B1 to B9 (its item 75) | Each as ADR-0062 Part K states it, with the landing that bears it | B6, observed silence (item 33); B9, the fences (item 45); B1, B3 and B5 over application artefacts (item 48) |
| The E9 export format; profile export and whole-vault plaintext export; printed recovery codes; retention defaults and the audit-trail surface (its item 76) | Open decisions, inherited unanswered | Not touched |
| Vault layout, listing, indexing and search (its item 76) | Open | Local storage in the environment (item 24) |
| The application shell (its item 76) | Open | Section 6: the route is set out, and the decision stays open |
| Verification on other systems (its item 76) | Open; its trigger undefined | Item 27: carried, and no trigger defined |
| The anticipated crossings (its item 77) | Named for foresight, and authorised by nothing | Section 7 |
| The model-contact and device boundaries (its item 78) | As published | Carried as bounds of the intended use and of the environment (items 13 and 24) |
| The whole inventory of `W8-CR` §9, thirty rows (its item 79) | Each row at the standing it publishes | Row 24, the two proof findings that vary with the checkout (item 25); row 26, the stale front page (item 46). No other row |
| The unmade human decisions (its item 80) | Unmade | Whether the proposed release is changed (item 43); the repair decision for the front page (item 46); whether each finding is pursued (item 12). None is made here |

57. **Dependencies this scope creates**, each with its source. None is resolved here.

| Dependency | Source | Route |
| :---- | :---- | :---- |
| The seven points S-1 to S-7 | Item 40 | As item 40 states each |
| The packaging decision: what a build needs beneath it, where it is made and how it is published | ADR-0006, which deferred it to its selection record; ADR-0008, which did not take it | The record that selects a shell; a later runway, brief and Tier F authorisation |
| The configurations a claim of support would name | `W9-AR` §4 | W9-D6, named and not opened |
| The form of comprehension evidence for the reader class | `W9-AR` §15; ADR-0062 Part F | W9-D6, named and not opened |
| Where the published instructions begin | `W2-D3` rule 4; `W8-CR` §9 row 26 | The human reviewer's own judgement; an accepted landing brief |

    **This record sequences none of them**, except where the sources already set an order, which it carries: scope before the release contract (`W9-AR` §6.1); and criteria before evidence, and evidence before selection (ADR-0006; `W9-AR` §6).

## 11. Decidability

58. **Every rule of this record declares whether a machine can decide it**, under the discipline that *"an obligation is not called mechanical until a working check has been demonstrated against real bytes."* (ADR-0047 decision 24).

| Rule | Decidability | What decides it here |
| :---- | :---- | :---- |
| Every cited registry identity resolves, and every cited path and test identity exists at the baseline | Mechanical in kind | The citation check of item 9: a working helper's result, at its reach. **Not a standing proof** |
| Every quoted passage occurs in a tracked file | Mechanical in kind | The same check. It does not decide that the passage is quoted from the right place |
| Each consumed record is read at the bytes its registry entry binds | Mechanical | The standing registry-consistency proofs (`tests/test_repo_state.py::RegistryConsistency`), and the binding check of item 9 |
| Each classification relied on stands at the bytes it read | Mechanical in kind | The re-ground of item 9, at its reach |
| This record's own registry entry, hash and status header | Mechanical | The same standing proofs, at this record's own landing |
| The external boundary is referred to in the fixed form | Mechanical in part | `tests/test_w7_boundary_invariant.py::BoundaryInvariantExactForm`, at the reach ADR-0062 obligation B1 states |
| The directory and dependency fences | Mechanical; standing | `tests/test_repo_state.py::DirectoryFence`, at the reach item 45 states |
| **Whether the intended use is bounded as the opening brief requires** | **Review-only** | No green result is evidence for it in any degree |
| **Whether the reader is a class authored from nothing** | **Review-only** | Likewise |
| **Whether the environment is stated at class level and no finer** | **Review-only** | Likewise |
| **Whether each piece of evidence is described at its real reach** | **Review-only** | Likewise |
| **Whether the route is complete, and whether every crossing is named** | **Review-only** | Likewise |
| **Whether each marking is the right one** | **Review-only** | Likewise |
| Non-naming (P2), no contact asserted (Q3), and the eleven exclusion families (P4b) | **Review-only, in full** | The human reviewer's own acts (section 14). The mechanical P4a is reported apart from P4b and is never a substitute for it |

59. **No obligation over artefacts that do not yet exist is created here.** The obligations ADR-0062 assigns to the landing that first creates an application artefact stand as that record states them: observed silence among them, which the landing that first creates a runnable build bears, and which is *"a debt, not a receipt"* (ADR-0046 decision 28; ADR-0062 obligation B6). **This record proposes no proof module.** Whether a proof should accompany it is a census question for this candidate's own review and the human reviewer's own instruction, and *"no mechanical proof may claim to establish a statement of scope, the reach of any evidence or the completeness of a route."* (`W9-D3-RSB` item 51).

## 12. Inheritance

60. **What this record hands W9-D4 to W9-D7, as fixed input once it is effective:** the intended use (item 13), the first intended reader (item 18), the one supported environment (item 23), the shell decision route (section 6) and the named crossings (item 46) — each at the marking it carries here: three as choices accepted, and the rest as carried from a source or as still needing evidence or authority. A later deliverable that finds a statement of scope wrong reports it with its route. None widens scope by drafting, by a workflow or by a criterion.

61. **What it does not hand them:** a shell · an evidence pass · a crossing · a workflow · an integration posture · a criterion · an answer to decision 14, or a judgement of any build's effect · or a finding that anything is fit for a release. **W9-D4 still requires its own brief.**

62. **What it does not touch.** Every accepted record, every line of tracked code and every standing proof stands at the bytes the baseline tracks. The baseline record's classifications stand as that record made them, and its eight findings stand reported and unrepaired.

## 13. Carried states and boundaries

63. **Carried states, named and untouched.** The whole inventory of `W8-CR` §9 stands exactly as that record carries it, each row at its published standing, and this record reopens, solves and reclassifies none of it. The four positions `W9-AR` §2 binds on every W9 deliverable bind here unchanged: the W8-D5 finding is undetermined; the W8-D6 decision is a decision that authorises nothing, its separate instruments unopened and its authority question unanswered; ADR-0047 precondition 3 is outstanding in its lawful resting state; and ADR-0058's reservation stands — the published records classify no exchange and state neither way whether model contact occurred. The three named stale derivatives stay named and unrepaired.

64. **Model-contact and device boundary, carried whole** (`W9-AR` §9; ADR-0062 decision 34). This record authorises no model contact. It selects no provider or model class, builds no transport, prepares no credential, authors no prompt for contact, introduces no model binary and treats no future contact as inevitable. It admits no device-originated data and designs no device source. The hosted class stays closed; E12 stays reserved; E10, Z4 and Z5 stay dormant. **It states neither way whether model contact occurred.**

65. **Public/private boundary, carried whole** (`W9-AR` §8; ADR-0062 Part G). This record holds no real-person data of any kind, no credential, token, key or private configuration, and no machine-identifying detail beyond class-level information. The reader it states is a class, and the only material it speaks of is synthetic. The external side is named in exactly one way:

> **Any real-person adoption is a separate governed authority outside this repository.**

## 14. Human acts, and the judgements this record does not supply

66. **Owed by the human reviewer at this record's landing, and performed by no machine result:** **P2**, the non-naming review over the exact candidate (ADR-0046 decision 27, review-only in full); **Q3**, the no-contact-asserted review over the exact candidate (ADR-0047 decision 24, review-only in full); and **a fresh P4b act** over the exact candidate across all eleven families of ADR-0046 decision 11 (ADR-0052), reported separately from the mechanical P4a and never inferred from it. Acceptance is the human reviewer's dated act, and publication is only as the ADR-0056 public project identity.

67. **Judgements this record identifies and does not supply** (`W9-D3-RSB` item 55): the judgement in ADR-0062 decision 14, and any build's own judgement of effect · whether the intended use, the reader and the environment stated here are accepted, each as the choice it is · whether an evidence pass is ever authorised, with which candidates and on which systems · the selection of a shell, or the decision that none is selected · the seven points of item 40, so far as each turns on a judgement · whether any crossing is ever authorised · whether the proposed release is changed in light of this scope, or left as it is · whether any finding of the baseline record is pursued, and by what record · and whether any component is fit for a release. **Silence is never a decision, and a green suite is never an acceptance.**

## 15. Positions this record proposes for the human reviewer's acceptance

68. Accepting this record accepts these positions and no others: **(a)** the identity `W9-D3-RSR`, type `phase-record`, and this file name; **(b)** the baseline commit of item 5 as the one commit every statement describes; **(c)** the intended use of item 13, as one bounded statement of scope and as a choice; **(d)** the first intended reader of item 18, as a class and as a choice; **(e)** the one supported environment of item 23, by class and as a choice — a naming, and not a claim that anything is supported there; **(f)** the route of section 6 as the shell decision route, with no shell selected and no evidence gathered, and the seven points S-1 to S-7 held as *not established from the sources* and filled by nothing; **(g)** the four crossings of item 46 as named — X-1 following from the scope as stated, X-2 to X-4 conditional — with none authorised, allocated or reserved; **(h)** that ADR-0062 decision 14 is carried open on every statement that presupposes a build, with neither answer relied on; **(i)** that the baseline record is consumed at its stated scope, each classification relied on re-grounded first, its first finding carried with the limitation the human act left and its other findings unrepaired; **(j)** that this landing is docs only, with no proof module; and **(k)** the landing scope of section 16. **No position here is a selection, a claim or a finding of fitness, and accepting them answers no open decision.**

## 16. This landing

69. **This landing is Tier J under the ceremony tiers of ADR-0003, and its census is exactly three paths:** NEW `docs/phases/W9-D3-release-scope-record.md` · MODIFY `governance/registry.json` · MODIFY `docs/phases/README.md`. It adds no proof module and no other file. The working helpers of item 9 and the records they produced are project artefacts outside the census, and are not landed.

70. **No proof succession occurs at this landing and no present-state gate is added.** The one present-state gate the runway's landing left — on the phase of every registry entry, held by `tests/test_w9_runway.py` — stands unchanged and is satisfied by this record's entry, which is of W9. The runway's other proofs read the runway's own landing and are untouched. The standing registry-consistency proofs, the exact-form proof of the invariant clause and the public-safety scan bind this landing as they bind every landing. **A green run of any of them establishes mechanics and carriage only: it states no scope, performs no human review duty, and accepts nothing.**

71. **Effective does not mean** that any capability exists; that anything is supported on any environment; that a shell is selected, or that an evidence pass is authorised or has run; that any crossing is authorised; that decision 14 is answered; that W9-D4 to W9-D7 are open; that any workflow, integration posture or criterion is selected; or that any implementation, directory, dependency or model contact is authorised.

## Public-safety note

Generic and structural wording throughout — repository, release, reader, environment, shell, class, evidence, route, crossing, dependency. No real health data, no clinical examples, no identified person, no URLs, no machine-identifying detail, no private lineage. No vendor, product or model is named, with one stated exception: the operating-system class of item 23 is named once, in the exact words of the accepted record that observed it, because a record that must name one environment by class cannot leave the class unnamed. Candidate classes are spoken of, and never candidates. Barred vocabulary appears only inside prohibitions and in exact quotation of published records, with the two scan-sensitive families carried as stems. The external side is referred to only in the fixed form and is never elaborated. **Nothing here is, or may be presented as, a safety, health, clinical, legal or regulatory claim of any kind.**

---

*The brief asked for scope stated where the sources allow it, marked as a choice where they do not, and left unselected wherever the evidence has not been observed. Most of what a release would need turned out to be of the third kind. What can be said today is what the release would be for, whom it would first address and where it would first stand — and each of those is a choice, offered as one. What cannot be said is what it would be made with. The sources hold one honest pass of evidence, about slices that showed nothing to anyone, and a route that begins by deciding what is being chosen. This record writes that route down and stops at its first step.*
