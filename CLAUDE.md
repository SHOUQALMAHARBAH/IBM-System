@AGENTS.md

# CLAUDE.md — ibms-brain

Workspace instructions. Loaded into every Claude Code session in this repo and in every engineering repo that syncs the brain, once those repos exist.

<!-- The @AGENTS.md line above is an import, not a link. Claude Code reads CLAUDE.md and
     NOT AGENTS.md, so without that import the AGENTS.md file is dead weight for Claude
     while still being read by other agent tools. Keep the import on line 1.
     Target for this file: under 200 lines. Longer files reduce adherence. -->

---

## What's New

| Date | Change | Action required |
|------|--------|-----------------|
| 2026-12-10 | **THE INDEX IS 123 ROWS: DECISION 195 ORDERS MESSAGE 70 — EVERY SCREEN IS REBUILT ON FOUR APPROVED TEMPLATES, THE WALK'S DEFECTS ARE FIXED, BOTH DEMO OFFICES ARE SEEDED ACROSS EVERY STAGE, MODULE B LANDS WITH IT, AND THE ENGINEER DOES NOT STOP.** **(1) SEVEN RULINGS, AND RULING 1 IS THE ONE THAT CHANGES THE SIZE OF THE WORK.** Four boards she approved — قائمة · ملف سجل · لوحة · إعدادات — plus an animated sign-in, are «شكل كل شاشة», and ⛔ «لا شاشة تُترَك على شكلها القديم». The boards are working HTML pages, now committed byte-identically in the engineering repo at `docs/design-system/templates/`. **(2) 🔴 AND IT LIFTS THE INSTRUCTION THAT MADE THE PROBLEM.** Messages 65–66 built the pieces and the frame under «change how screens look, never what they do», so the screens themselves were never re-laid out. Ruling 1 withdraws that: behaviour changes where a template requires it — a form moving into a side panel, a page becoming tabs, a list becoming a pipeline. ⟶ **A standing instruction is named as the cause rather than defended**, which is the second time in three papers that reading what was actually built moved a rule. **(3) RULING 2 IS A CHECKABLE LIST RATHER THAN A TASTE.** Information before the create form · the create button above, on the edge, opening a side panel · **its name says its act** («+ مطالبة جديدة» not «+ جديد»), and the engineer writes that word from the act (191) · filters on one grid line at one level · «عرض ١–٢٥ من …» above the table · a row opens its detail beside it · a long page becomes tabs and ⛔ no page is longer than a screen and a half · every stage and every card is pressable · 320ms, stopping under «تقليل الحركة». **(4) 🔴 RULING 6 IS AN INSTRUCTION ABOUT AUTHORITY, NOT ABOUT CODE.** «اذا شاف شي بالطريق وهو بيشتغل يعدله ما يطلب موافقتي، يعدل بنفس المبدأ» — anything met on the way that breaks the same principle is fixed WITHOUT asking. ⛔ And the three things that still stop him are named exactly: a credential or an access scope, legal text, or granting a permission to a role in a REAL office — so decision 131 survives ruling 6 untouched. **(5) RULING 7 EXTENDS 180/٦-ب AND 180's own «ما يوقف» TO A WHOLE MESSAGE.** Sections in order, each merged when it goes green, and ⛔ no report before the last one: «بدي يعمل كلشي برسالة لو حتى طلع كبير يقسمه و يشتغل بالترتيب… بديش كل شوي يوقف». **(6) ⚠️ AND RULING 3 AMENDS 194/4 FOR THE DEMO OFFICES ALONE.** A sample consent text and a sample privacy notice, **marked «تجريبي»**, so consent capture and the notices screen show real content — and ⛔ in the two demo offices only. The rest of ruling 3 is «بيانات لكل مرحلة وحالة … كأن موظفين حقيقيين يعملون», which is her own answer to the screens that «بتستنى انا اعمل اشي عشان تتعبى». **(7) RULING 5 BRINGS MODULE B FORWARD** — every field whose value is known becomes a searchable pick-list, its values written by the engineer from official sources under 191 and registered. Her reason is scheduling: «بيزبط ندمج شغل مديول (ب) مع بعض مهو مش شغل كبير بينعمل مع التصميم». **(8) THE FILE HAS A `## القرار بجملة` SECTION**, so the gate needed no widening for the eighteenth batch running, and the index row was SLICED by script from the paper's own sentence (316 characters) and verified on disk to land exactly once. ⚠️ **Its rulings carry TWO WINDOWS PATHS**, so it was written with `Write` — the recorded heredoc fault, twelfth instance. **Verification**: `npm run check:decision-index` reads **123 cited / 123 files / 123 rows**, self-test 24/24. | **READ `meta/decision-index.md` — 123 ROWS NOW.** **🔴 EVERY SCREEN IS ONE OF FOUR APPROVED TEMPLATES (195/1)** — the boards are in the engineering repo at `docs/design-system/templates/` and are working pages, not pictures; ⛔ no screen keeps its old shape, and ⛔ «change how screens look, never what they do» is WITHDRAWN where a template needs the behaviour to change. **⛔ AND A CREATE BUTTON NAMES ITS OBJECT (195/2)** — «+ مطالبة جديدة», never «+ جديد»; the word comes from the act and the engineer writes it (191). **🔴 AND THE DATA COMES BEFORE THE FORM** — the create form opens in a side panel from a button at the top edge; a page longer than a screen and a half becomes tabs. **🔴 AND THE ENGINEER FIXES WHAT HE MEETS ON THE WAY WITHOUT ASKING (195/6)** — stopping ONLY for a credential or an access scope, legal text, or a grant to a role in a real office, so decision 131 stands. **AND A MESSAGE RUNS TO ITS END, SECTION BY SECTION (195/7)** — each merged on green, ⛔ no report before the last. **⚠️ AND 194/4 IS AMENDED FOR THE DEMO OFFICES ONLY (195/3)** — a sample consent text and privacy notice marked «تجريبي»; ⛔ nowhere else. |
| 2026-12-05 | **THE INDEX IS 118 ROWS: DECISION 190 ORDERS MESSAGE 67-B — MERGE 67, FINISH CLOSURE B IN EVERY MEASURED SITE, BUILD THE PER-BRANCH SUSPENSION, AND ANSWER THREE SMALL THINGS MESSAGE 67 PUT BACK TO HER.** **(1) SIX RULINGS, AND RULING 2 IS THE ONE THAT CHANGES THE SIZE OF THE WORK.** Items 7, 10, 14 and 41 are to be done **«في كل المواضع التي قيست»** — in every site measured, not in a subset she names: the four dash sites, the twenty legal-name sites, the seventy-three date sites, every old screen in the dark theme. ⟶ That removes the «which subset is hers» blocker the engineer's own census had recorded against those four rows. **(2) AND RULING 3 CLOSES THE OTHER BLOCKER BY PUTTING THE LIST IN THE REPOSITORY** — «قائمة الـ٤١ تُحفَظ في المستودع بنصّ كل بند، فلا يضيع نصّ بند مرّة أخرى». The engineer had reported that `closure-b-41-text-items-measured.md` carried each item's number, state and evidence and **not its wording**, and that the outstanding rows turned on sentences living in her message and nowhere in the repository. Her answer is to commit the list. **(3) 🔴 RULING 4 TAKES A MEASUREMENT AS THE ANSWER AND WITHDRAWS A SPLIT SHE HAD ORDERED.** The readiness indicator **is not split**: the screen already describes checker concentration as an OBSERVATION and never as a breach (measured in message 67 §2.6b), so «الضرر الذي وُضع التقسيم لمنعه ممنوع» — and «ولا تُخترَع كلمة», which is her own rule meeting the engineer's report that «تركُّز» has ZERO occurrences in every dictionary. ⛔ **The prohibition survives the withdrawal**, restated in her own words: no screen may call concentration a segregation breach. **This is the second time in six papers that a measurement has moved a ruling rather than the reverse**, which is what the measure-first order is for. **(4) RULING 5 ANSWERS AN EMPTY CELL THE ENGINEER REFUSED TO FILL.** Her decision 173 row 29 carried a «{نقطة التماس}» slot, and decision 189 ruling 3 had since made the consent text one-per-office, so there was no touchpoint to name; message 67 shipped an engineer sentence and reported the cell. ⟶ Ruling 5 gives the slot-free clause «لا يوجد نصّ موافقة منشور لمكتبك» — **and the shipped value already starts with it**, so the engineer's reading was ratified rather than replaced and the sentence moves out of his register into hers. **(5) RULING 6 CLOSES THE CERTIFICATE QUESTION WITH NOTHING TO BUILD.** The branch stamp on four records is enough; the certificate is a FILE of the policy (decision 142) so the fact is already stored with the record the paper derives from, and ⛔ no branch is printed on its page (decision 153's content stands). **(6) THE FILE HAS A `## القرار بجملة` SECTION**, so the gate needed no widening for the seventeenth batch running, and the index row was SLICED by script from the paper's own sentence (229 characters) and verified on disk to land exactly once. ⚠️ **And its source line carries a WINDOWS PATH**, so it was written with `Write` — the recorded heredoc fault, eleventh instance. **Verification**: `npm run check:decision-index` reads **118 cited / 118 files / 118 rows**, self-test 24/24. | **READ `meta/decision-index.md` — 118 ROWS NOW.** **🔴 CLOSURE B ITEMS 7, 10, 14 AND 41 ARE DONE IN EVERY MEASURED SITE (190/2)** — ⛔ there is no subset of hers to wait for, and «which ones is hers» is answered «all of them». **AND HER 41-ITEM LIST IS `docs/closure-b-41-items-text.md` (190/3)** — slice an item's wording from there; ⛔ do not re-derive it from a message. **🔴 AND THE READINESS INDICATOR IS DECIDED NOT TO BE SPLIT (190/4)** — ⛔ do not re-propose it, and ⛔ **it stays forbidden for any screen to call checker concentration a breach of segregation of duties**. The measurement that settled it is message 67 §2.6b's: the three shipped sentences already describe a single holder as an observation. **AND THE ADMIN NOTICE IS «لا يوجد نصّ موافقة منشور لمكتبك» (190/5)** — ⛔ no «{نقطة التماس}» slot, because the text is one per office (189/3); the sentence is HERS now and must not be claimed by `docs/arabic-written-by-engineer.md`. **⛔ AND NO BRANCH IS PRINTED ON THE INSURANCE CERTIFICATE (190/6)** — the stamp on four records is enough and the certificate is a file of the policy (142); its content is decision 153's. |
| 2026-12-02 | **THE INDEX IS 117 ROWS: DECISION 173 GIVES THE SIX CLOSURE-A SCREENS THEIR WORDS, 188 CLOSES THREE THINGS MESSAGE 66 REPORTED RATHER THAN DECIDED, AND 189 MOVES CONSENT OUT OF MODULE 11 AND LIFTS A STANDING RULE TO DO IT.** **(1) DECISION 173 — TWENTY-NINE ROWS, AND THE ONE QUESTION IN IT IS ANSWERED «ب».** The six screens closure A owes (the instrument's figures · the office's own three · the declarations register · the suspension state · the branch stamp · taking consent) get their Arabic in one paper, and consent box 1 carries **the office's own name** rather than «الشركة» — «اسم المكتب نفسه (مثلاً «قيام مكتب ناصر للتأمينات»)». ⚠️ **And two of its items have no words on purpose**: the audit-record link needs none, and the readiness indicator's two names are left for the engineer to measure and slice from shipping text, «وإذا ما لقى، بيرجعولك». **(2) ⚠️ AND IT DOES NOT NAME THE THIRTEEN FIGURES THEMSELVES**, which is an empty cell the build reports rather than fills: measured on 2 ك١, decision 123's own reading table names FIVE in Arabic, one of those covers FIVE codes, and FOUR have none anywhere. ⟶ A row is identified by its ARTICLE, which is her own framing — her column list is «الرقم · المادة · …» with no name column, and her row 1 quotes `legal-value.read`'s shipped «ومع كل رقم مادته». **(3) DECISION 188 — THREE RULINGS, ALL CLOSING SOMETHING MESSAGE 66 PUT BACK TO HER.** The ten-character floor on a transfer reason **stays as the engineer built it**; there is **no standalone quotation screen** and the nine dead links were the right half to fix; and the «راكد» mark on claims **goes to the claims module**, because it needs an office-owned follow-up threshold and «لا يُخترَع رقم قبل ذلك». **(4) 🔴 AND THE THIRD IS THE ONE WORTH READING TWICE.** Message 66 measured that `Claim.followUpAlertThresholdDays` is per-CLAIM, snapshotted at notification, and measures INSURER NON-RESPONSE from `REGISTERED` — a different question from time in the current stage. Her ruling takes that measurement as the answer rather than overriding it, which is what the measure-first order is for. **(5) DECISION 189 — CONSENT MOVES TO CLOSURE A, AND THE TEXT IS EACH OFFICE'S TO WRITE.** «الموافقة بفضل تنعمل في اقفال أ احسن ما تضل لمديول 11» · «لازم يكون يتعدل ما بدي اشي ستاتيك كل مكتب بيكتب الي بده اياه زي النموذج». Every edit is a new immutable version and every consent points at the version that was SHOWN. **(6) 🔴 AND IT LIFTS A STANDING RULE, FOR ONE BUILD ONLY.** «خانة إصدار نصّ الموافقة وبطاقتها لا تُمَسّ حتى مديول ١١» — held since decision 163 ruling 2 was amended and restated by decisions 165 and 167 — is suspended for this build by her own word. ⛔ Outside §3 the field and the card stay as they are. **(7) ⚠️ AND SHE READ A SOURCE BEFORE RULING**, which the paper records: the privacy standard's §6.3, whose six requirements the ruling then follows — a positive act, the three things the text must state, what each consent record carries, withdrawal as easy as giving, and ⛔ no bundling of contract consent with marketing consent in one box. **(8) ALL THREE FILES HAVE A `## القرار بجملة` SECTION**, so the gate needed no widening for the sixteenth batch running, and all three index rows were SLICED by script from each paper's own sentence and verified on disk to land exactly once. ⚠️ **And all three carry a WINDOWS PATH in their source lines**, so all three were written with `Write` — the recorded heredoc fault, tenth instance. **Verification**: `npm run check:decision-index` reads **117 cited / 117 files / 117 rows**, self-test 24/24. | **READ `meta/decision-index.md` — 117 ROWS NOW.** **THE SIX CLOSURE-A SCREENS TAKE THEIR WORDS FROM DECISION 173, BYTE FOR BYTE** — slice them from the paper at test time; ⛔ and its row 9 sends the three office-value names to decision 123's paper, not to its own parenthetical gloss. **⚠️ AND IT NAMES NO FIGURE** — a legal value is identified by its ARTICLE, and the thirteen Arabic names are a REPORTED empty cell: five exist, one covers five codes, four do not exist. ⛔ Do not invent one and ⛔ do not put the catalogue's English into an Arabic column. **AND THE TRANSFER REASON'S TEN-CHARACTER FLOOR STAYS (188/1)** · **THERE IS NO QUOTATION SCREEN AND THERE WILL NOT BE (188/2)** — a quotation is read inside the RFQ and opportunity files; ⛔ a quotation href is a dead link to FIX, never a screen to build. **AND «راكد» ON CLAIMS IS THE CLAIMS MODULE'S (188/3)** — it needs an office-owned follow-up threshold; ⛔ `Claim.followUpAlertThresholdDays` is NOT it (per-claim, snapshotted, and about insurer non-response). **🔴 AND CONSENT IS BUILT IN CLOSURE A, WITH THE TEXT WRITTEN PER OFFICE (decision 189)** — sections for purpose, data categories and sharing parties; every edit a new immutable version; every consent pointing at the version SHOWN; all channels including the phone, where the system records the CHANNEL and never a call. **⛔ AND THE LIFTED RULE IS LIFTED FOR §3 ALONE** — outside it the consent-text-version field and the consent card are still untouched. |
| 2026-11-30 | **THE INDEX IS 105 ROWS: DECISION 180 HANDS THE 455 REFUSAL SENTENCES TO THE ENGINEER AND REMOVES THE ANSWER SHEET 178 ORDERED, AND IT AMENDS THE OLDEST STANDING RULE IN THIS BRAIN.** **(1) 🔴 THE RULE AGAINST INVENTING AN ARABIC WORD IS AMENDED, NARROWLY AND BY NAME.** For REFUSAL and ERROR sentences, and for empty cells of that kind, the engineer now writes the Arabic himself — per site, from what the refusal actually is: «الترجمة ع المهندس ع حسب الموضع الي فيه الخطأ، لانو 455 رفض كثار و مش هقدر اقررهم كلهم». ⛔ **And the amendment is bounded by ruling 3**: legal article text is still transcribed, decided terms are still used as they are, customer-facing printed paper is untouched, and nothing ratified is changed. **(2) 🔴 AND IT REMOVES DECISION 178's RULING 3 FIVE DAYS AFTER GIVING IT.** 178 ordered an answer sheet before any build; the engineer measured the sheet's size and reported **455 refusals in 413 groups, 386 of them a SINGLE site, the hundred largest covering only 31%** — a long flat list rather than a short one. ⟶ The owner read that and withdrew her own step. **A measurement changed a ruling, which is what the measure-first order is for.** **(3) AND RULING 4 IS WHAT KEEPS IT HERS:** every sentence the engineer writes goes into one table, `docs/arabic-written-by-engineer.md` (site · cause · sentence), which she reads in her final walk and edits at will. **An amendment that moved the authorship without the register would have moved the authority too.** **(4) ⚠️ AND RULING ٦-ب IS A NEW INSTRUCTION ABOUT HOW A MESSAGE IS RUN, NOT ABOUT WHAT IS BUILT.** «ما يوقف الا تيخلص كل أقسام الرسالة بالزبط» (١٢:٥٧): a red test is fixed and retried rather than reported; there is no report between sections; no section is left half-built; and the engineer stops ONLY for something that genuinely needs her — a credential, a ruling no decision covers, or a standing rule. It extends 177's one-verification rule to all four remaining messages and suspends 152's three-section rule for the rest of module 1. **(5) RULING 7 ANSWERS A QUESTION 167/16 LEFT OPEN** — the office-deactivation code is held by the PLATFORM-OPERATOR role, because platform staff have no real office; ⛔ it stays unheld in every brokerage office, so decision 131 is untouched. **(6) THE FILE HAS A `## القرار بجملة` SECTION**, so the gate needed no widening for the fifteenth batch running, and the index row was SLICED by script from the paper's own sentence and verified on disk to land exactly once. **Verification**: `npm run check:decision-index` reads **105 cited / 105 files / 105 rows**, self-test 24/24. | **READ `meta/decision-index.md` — 105 ROWS NOW.** **🔴 THE ENGINEER WRITES THE ARABIC FOR A REFUSAL OR AN ERROR, PER SITE (decision 180 ruling 1)** — read when and where it fires and say what happened and what the broker does next; ⛔ never a filler sentence, ⛔ never an id or a field name, and where a sentence from 172 fits, USE IT rather than writing a second one. **⛔ AND THE AMENDMENT STOPS THERE (ruling 3)** — legal article text, decided terms, customer-facing paper and anything ratified are outside it. **AND EVERY SENTENCE HE WRITES IS RECORDED IN `docs/arabic-written-by-engineer.md` (ruling 4)** — site · cause · sentence; that register is what keeps the words hers, so a sentence built and not recorded is the one failure this amendment cannot survive. **🔴 AND DECISION 178's ANSWER SHEET IS WITHDRAWN** — do not wait for one, and do not re-propose it: she withdrew it after reading the engineer's own measurement of its size. **⚠️ AND A MESSAGE RUNS TO ITS END (ruling ٦-ب)** — fix and retry a failure, no report between sections, never a half-built section, and stop only for a credential, an uncovered ruling, or a standing rule. **AND THE OFFICE-DEACTIVATION CODE IS THE PLATFORM OPERATOR'S (ruling 7)** — ⛔ no brokerage-office role holds it. |
| 2026-11-29 | **THE INDEX IS 97 ROWS: DECISION 169 CLOSES TWO OF THE INVOICE SCREEN'S EMPTY CELLS AND RATIFIES ONE COMPOSITION, AND DECISION 170 IS A STANDING RULE THAT TURNS A LOCAL CONVENTION INTO A CITABLE ONE.** **(1) DECISION 169 — THREE ANSWERS, AND TWO OF THEM CLOSE CELLS RATHER THAN FILLING THEM.** The invoice screen's refusal act becomes «عرض الفواتير» instead of the sibling ageing report's phrase; the screen has NO intro paragraph, so that cell is **taken away rather than filled**; and `client-accounting.read`'s ratified name **stays as it is** although it now opens two screens, because the invoice screen shows the collected and the uncollected too. **(2) 🔴 AND IT VINDICATES THE REFUSAL TO GUESS, FOR THE SECOND TIME IN FIVE PAPERS.** Message 57 declined to compose «عرض الفواتير» out of «عرض» and «الفواتير» — decision 125's rule against making a third word out of two shipped ones — and reported it as an empty cell, noting that ratifying ONE composition (decision 152 §١'s «عرض الفرص») is not ratifying the pattern. **She has now ratified this one by name, and her ruling row states its two halves explicitly**, so the engineer's composition is checkable against her own reasoning rather than merely matched. The same shape as decision 164 closing decision 163 ruling 5. **(3) ⚠️ AND RULING 3 SETTLES A FINDING RATHER THAN ORDERING A CHANGE.** The engineer reported that `client-accounting.read`'s name describes the ageing report and now gates a second screen. That is a real observation and the answer is «يبقى كما هو» — **so the register records a question asked and closed, which is worth as much as one that moved code.** **(4) DECISION 170 — A STANDING RULE FOR EVERY MODULE, AND IT WAS ALREADY TRUE IN ONE FILE.** Whoever holds a screen's permission gets every picker or list that screen needs to do its job; where a picker's route refuses that holder, the ROUTE's any-of set is widened. **⛔ Ruling 2 is the half that keeps decision 131 intact: this is a route widening and never a grant** — no role receives a code, and the engineer must assert BY NAME which roles the widened route admits. Ruling 3 bounds what a widened route may return to what the picker displays. **(5) 🔴 AND THE RULE HAD ALREADY BEEN ARRIVED AT TWICE, BY DEFECT.** `apps/api/src/common/picker-search.config.ts` states it in its own header, with both failures recorded: `GET /employees/search` gated on the narrowest code in the family, so an Executive could not find an employee on a screen built for them; and `GET /customers/search` gated on `customer.read`, which refused the DATA PROTECTION OFFICER on `/dsr`, the screen whose whole purpose is theirs. ⟶ **So 170 does not introduce a rule — it promotes one the code had learned the hard way into something a session can cite.** **(6) ⚠️ AND ITS FIRST APPLICATION IS WIDER THAN THE MESSAGE THAT ORDERED IT.** Message 58 §2 frames the gap as «a custom role holding `complaint.log` alone». Measured on the seeded grid: true of the user picker, where all five `complaint.log` holders already arrive by five different codes — **and false of the claim picker, where COMPLIANCE_OFFICER and FINANCE_COLLECTIONS_OFFICER hold neither claim read code and are refused.** **(7) BOTH FILES HAVE A `## القرار بجملة` SECTION**, so the gate needed no widening for the fourteenth batch running, and both index rows were SLICED by script from each paper's own sentence and verified on disk to land exactly once. **Verification**: both copied byte-identically (`sha256 03a9fb06` / `293c1fe7`); `npm run check:decision-index` reads **97 cited / 97 files / 97 rows**, self-test 24/24. | **READ `meta/decision-index.md` — 97 ROWS NOW.** **A SCREEN'S REFUSAL NAMES ITS OWN ACT, NEVER A SIBLING'S (decision 169 ruling 1)** — ⛔ and the borrowed key is not reworded to match: one key serving two screens is one key that cannot move. **AND AN EMPTY ARABIC CELL CAN BE CLOSED BY REMOVAL (ruling 2)** — «لا فقرة. الخانة تُشال، لا تُملأ»; ⛔ an absence every sibling screen fills is not automatically a debt, so do not compose one and do not carry it forward. **AND A RATIFIED NAME SURVIVES ITS SCREEN GAINING A SECOND ONE (ruling 3)** — ⛔ `client-accounting.read` is unchanged; a reported finding answered «it stays» is settled, not outstanding. **🔴 AND A SCREEN'S PERMISSION OPENS EVERY PICKER THAT SCREEN NEEDS (decision 170)** — the route's any-of set takes the screen's code; **⛔ it is a ROUTE widening and NEVER a grant (ruling 2), so decision 131 stands untouched** and the admitted role set is asserted BY NAME in a real new office and in the demo seed; ⚠️ and ruling 3 bounds the result to what the picker displays, which matters most where the record can carry medical detail. **⚠️ AND THE RULE WAS ALREADY IN `picker-search.config.ts`'s HEADER, LEARNED FROM TWO SHIPPED DEFECTS** — cite 170 there rather than restating it. |

**Older rows are in [`meta/whats-new-history.md`](meta/whats-new-history.md), oldest first,
unchanged.** `scripts/brain-doctor.sh` caps this table at five dated rows; its message says
*drop the oldest*, and the oldest is MOVED instead — the convention `ibms-app` already uses
for its own twelve-row table. A row belongs to the commit that earned it, and deleting one
to satisfy a cap destroys the only record of why something was done. **The move happens in
the SAME COMMIT as the row that displaces it.**

## What this brain is for

**IBMS — Insurance Brokerage Management System.** A system for a licensed insurance/reinsurance broker operating in Jordan, covering the full loop from lead through claims and renewal, built to CBJ insurance regulation, Jordan PDPL No. 24/2023, and ISO/IEC 27001 + 27701.

This brain is seeded **before** a line of application code exists — from the approved Business & Technical Context Document and the already-approved Privacy Compliance Management System (PCMS) toolkit (1 policy, 4 standards, 10 procedures, 10 forms, 1 SRS), not from PR review history. That is a deliberate substitution of Input 1 in `INTAKE.md`: the "rules that would block a PR" already exist as signed-off regulatory documents. Once an engineering repo exists, add PR-derived lex the normal way and this note can go.

**Broker legal name:** not yet supplied to this brain — replace throughout once known. It does not block anything below.

---

## Staying current

Sync at session start — fetch, and pull only if behind **and** clean **and** on `main`. If dirty or on a feature branch, notify instead of pulling. Rule: `meta/lex/brain-freshness.md`.

---

## Repo map

```
meta/lex/         Mandatory rules. Read before non-trivial work.
meta/context/     How things actually work here. Read before touching an area.
meta/designs/     Why things are the way they are. Read before changing a decision.
meta/agents/      Agent definitions (source of truth).
meta/guides/      Advisory. Setup, onboarding, contributing.
meta/templates/   PR, ticket, and doc templates.
.claude/agents/   Mirror of meta/agents/ — what Claude Code actually loads.
.claude/hooks/    Enforcement scripts.
.claude/commands/ Slash commands.
```

---

## Modules (business view — not yet mapped to repos)

`ibms-app` is a single web+api monorepo, **organised by module inside one service**: `apps/api/src/modules/` holds **45 modules** (measured 2026-11-06, `ls -d apps/api/src/modules/*/ | wc -l`) — `claim`, `policy`, `endorsement`, `pdpl`, `compliance-risk`, `management-reporting`, `supporting-operations` and the rest. **Corrected 2026-11-06: this said "it is not yet split by module or service boundary", which was false in the first half** — a reader was told to expect an undifferentiated codebase and would not have gone looking for `modules/`.

It is **not** split by SERVICE boundary, and that part stands: one deployable api, one deployable web. The table below is still a business view rather than a services table, and no service-boundary decision has been taken.

| Module | Governs |
|---|---|
| Core IBMS (Sales/CRM, Policy, Claims, Finance, Compliance) | The 74 business processes — see `meta/context/policy-lifecycle.md` and `meta/context/claims-lifecycle.md`. **`Compliance` added 2026-11-06: this row omitted it while `README.md` § Modules included it.** README was right — Domain F (Compliance & Risk, #47–57) is one of the eight domains and is built. |
| M01–M12 (PCMS) | Privacy/compliance modules — see `meta/context/pcms-privacy-modules.md` |

## Architecture relationships

**IBMS and the PCMS (Privacy Compliance Management System) are one system, not two.** PCMS is the source of truth for every privacy/consent/retention/breach/DSR rule; IBMS's compliance module consumes PCMS decisions and feeds it data (customers, policies, claims) — it must never re-derive or duplicate a privacy rule. See `meta/designs/2026-08-pcms-source-of-truth.md`.

`ibms-app` is a Next.js (web) + NestJS (api) + PostgreSQL/Prisma monorepo. See `meta/designs/2026-08-ibms-app-stack-and-repo-split.md` for why, including the Prisma 6-vs-7 and repo-split calls.

**The authentication boundary HAS been decided. Corrected 2026-11-06 (ibms-app module 0-c batch 5): this said "No call-direction / auth-boundary / system-of-record decision beyond 'web calls api' has been made yet. Do not invent one."** That order was right and is kept below for the decisions it still governs — but the auth boundary is not one of them. It was taken in the multi-tenancy specification (Part II §4.1–§4.10) and built; what follows is **transcribed** from `ibms-app/docs/auth-mfa-session.md`, which is the authority and was walked against a running stack:

- **The api is the boundary.** Every employee sign-in goes through it; the web calls it and holds no authority of its own.
- **Every step runs inside an Organization resolved from the subdomain.** `GET /orgs/resolve?subdomain=…` is public by necessity — it runs before there is anyone to authenticate — and returns only what a sign-in screen needs. **There is no route that lists offices**, because §4.10.4 says one office administrator must not learn that another office exists.
- **The session row is the system of record, not the token.** Every access token carries an `org` claim (§4.10.2), but `validateAndTouch` resolves the Organization from the session row and `JwtStrategy` rejects a token whose claim disagrees with its own session.
- **`TenantMatchGuard`** enforces §4.10.3 — the subdomain's office must match the session's. It deliberately does nothing when the host names no office (`localhost`, an IP, the apex, `api.`), and skips an unknown-but-well-formed subdomain rather than refusing, which would turn the guard into a way to probe which labels are registered.
- **Two session ceilings**: `idleExpiresAt` moves forward on each authenticated request; `absoluteExpiresAt` never moves (12h). Either elapsing **revokes** the session — a termination, not a screen lock.
- **MFA** is TOTP plus a 30-day `TrustedDevice` for standard roles only; `SYSTEM_SECURITY_ADMINISTRATOR`, `COMPLIANCE_OFFICER` and `DATA_PROTECTION_OFFICER` always step up and may not trust a device.

No **call-direction** or **service-boundary** decision beyond "web calls api" has been made. **Do not invent one.** Record it here the day it is decided.

`ibms-app` vendors this repo as a pinned git submodule (`ibms-app/ibms-brain/`) rather than restating any rule — see `meta/designs/2026-08-ibms-app-brain-submodule-sync.md`. This repo has no reverse dependency on `ibms-app` and does not need one.

---

## Common commands

**This repo (`ibms-brain`) has none — it stays documentation-only.** For `ibms-app` (the engineering repo): `npm install`, `npm run dev`, `npm run test`, `npm run e2e` — see its own `README.md`/`CLAUDE.md`, not this file, for the full list and any changes to it.

## Environment

**This repo needs none.** `ibms-app` pins Node `20.13.0` (`.nvmrc`) and requires Docker — see its `README.md`. Record changes there, not here.

---

## Agents

| Agent | Use for |
|---|---|
| `@code-reviewer` | Review before push. **Mandatory** for any workflow/approval logic, financial (premium/commission/claim) calculation, or code touching Confidential/Highly Confidential data. |
| `@software-developer` | Implementation, bug fixes, refactoring. |

Definitions are source-of-truth in `meta/agents/` and mirrored to `.claude/agents/` by `.claude/hooks/mirror-agents.sh`. **Never hand-copy.**

---

## Mandatory rules

Loaded from `meta/lex/`. Enforcement level is stated in each file.

| Lex | Governs |
|---|---|
| `money-decimal-jod.md` | Decimal only for premium/commission/claim amounts |
| `workflow-state-transitions.md` | Never assign a workflow `status` directly — always through a transition function |
| `race-safe-invariants.md` | A "one of these / only once" invariant is a DB constraint or a status-conditional write, never a `findMany().find()` check-then-act |
| `maker-checker-segregation.md` | No self-approval on KYC, policy checking, refunds, disposal, DSR closure |
| `sensitive-data-handling.md` | Highly Confidential data (medical, financial, national ID, UBO) never logged/exported/shared unencrypted |
| `pdpl-sla-timers.md` | Every statutory SLA (consent withdrawal, DSR, breach containment, disposal) is a tracked deadline, not documentation |
| `backup-rpo-rto.md` | Encrypted backups + an actually-tested restore drill, not backup-only assurance |
| `kyc-aml-sla-timers.md` | KYC compliance-review turnaround + periodic re-KYC cadence are tracked deadlines (CBJ AML domain, not PDPL) — values currently draft/unsourced |
| `code-review.md` | Review format and severity levels |
| `definition-of-done.md` | No push without evidence from the verification contract |
| `workspace-updates.md` | Keeping this file and README current |
| `brain-freshness.md` | Session-start sync |

---

## What "working" means

`meta/context/verification-contract.md` defines the gates every change must pass and the evidence each produces. Run them with `bash scripts/verify.sh`. Claims are not evidence — exit codes and screenshots are. **In this repo, the only real gate is `bash scripts/brain-doctor.sh`** — it stays documentation-only. For `ibms-app` changes, real gates now exist: `npm run typecheck|lint|test|build|test:e2e|e2e` — see `meta/context/verification-contract.md` § Backend/frontend gate commands. Do not deploy to production; open a PR with evidence attached and let a human merge.

Path-scoped rules live in `.claude/rules/` and load themselves when you touch matching files — none exist in **this** repo, which stays documentation-only. **Corrected 2026-11-06: this said "none exist yet because there is no code to scope them to", which stopped being the reason once `ibms-app` existed.** The code to scope them to is in `ibms-app`; `.claude/rules/` there is the place for them, and `ibms-app/README.md` § `.claude/` records which hooks are and are not wired.

## Domain glossary

See `meta/context/glossary.md`. Terms that mean something specific here — **account**, **customer**, **policy**, **loss ratio**, **maker/checker** — go there, not in this file.

---

## MR standards

**CORRECTED 2026-11-06 (ibms-app module 0-c batch 5). This said "Not yet decided — there is no engineering repo."** The engineering repo is `ibms-app` and it has conventions in use:

- **Branch naming** — `<module>/<batch>-<slug>`, e.g. `module-0c/batch-2-measure-first`.
- **Open the draft PR on commit one.** `ci.yml` triggers on `push: branches: [main]` and `pull_request` only, so **pushing a feature branch runs NOTHING** — the PR is the event that makes the verification contract real. 24 commits once sat on one laptop with no copy anywhere.
- **No push without evidence** from `meta/context/verification-contract.md`; `meta/lex/definition-of-done.md` is the rule.
- **A dated `## What's New` row belongs in the commit that earns it**, not batched at the end of a branch. `ibms-app/CLAUDE.md`'s table is capped at 12 rows (`npm run check:whats-new-cap`).

`meta/templates/pr-description.md` is still the description format.

---

## meta/ structure rules

1. Agent definitions are source-of-truth in `meta/agents/`. The mirror to `.claude/agents/` is automated — do not hand-copy.
2. Designs go in `meta/designs/<area>/` with a descriptive filename. No free-form naming.
3. A file belongs in `lex/` only if it has a filled "How it is enforced" section. Otherwise it goes in `guides/`.
4. Do not create a folder before it has content.
5. All cross-document links point to **this repo**. The PCMS documents (`PRIV-STD-*`, `PRIV-SOP-*`, `PRIV-FRM-*`, `PRIV-SRS-*`) are the canonical location for privacy/compliance detail — this brain cross-references them, it never restates them as a second source of truth.

---

## Mindset

Research before architecture. Architecture before execution.

`context/` exists so nothing has to be explained twice — to a human or to an agent.

The brain grows by use. When an agent asks something this repo should have answered, that gap is the next file. Run `/brain-gap`.
