# HoloCAD: complete remaining task list

Updated November 22, 2026 after the first three clips, the inbox check, and the decision to buy `holocad26.com` the next day. Start with `PROJECT-CONTEXT.md` for roles and phase gates. The current focus is the website launch and frequent social videos. David is already working on the app; this repository does not establish its implementation status. Build the physical prototype only if selected for the further competition phase. Check an item only when its evidence exists.

## Current priorities and owners

| Work | Owner | Timing |
| --- | --- | --- |
| Website, source migration and release checks | Active AI assistant with David's account/domain decisions | Now |
| Content and nearly daily social-video preparation | Petre + Stefan, with David providing software captures | Now / launch |
| Application | David | Work already underway; continue after website launch |
| Real-phone checks | David/team | Closed on November 22 as a user report. The user said the phone check is all good. The checklist was not repeated from this machine |
| Physical display/hardware | Probably David + Petre + Stefan | Only if the team reaches the further competition phase |
| AI evaluation and classroom testing | Owners to confirm with David/Tulica | After launch and a usable demonstration |
| Pitch/live demonstration plan | Team + Tulica, to discuss | Later |
| Maintenance records and technical checks | Active AI assistant during work sessions | Ongoing; no unattended monitoring configured |

## Completed in the workspace

- [x] Refine the landing page while preserving the existing brand.
- [x] Add the supplied team photograph with responsive sizes, lazy loading and stripped metadata.
- [x] Prerender the page, inline the small stylesheet, defer movie/3D work and optimize media delivery.
- [x] Add readable explanations, conceptual-status disclosures and a FAQ.
- [x] Add security response-header configurations and localhost-only development defaults.
- [x] Patch the known dependency issue. The November 13 audit reported zero known vulnerabilities. On November 18, `npm audit` reports picomatch 4.0.7 inside Vite. The newest published picomatch is still 4.0.7, so there is no patched release to install. The library is not in the published site, and the audit's forced fix would downgrade Vite.
- [x] Add a build/artifact check that compares the output against local secrets without printing their values.
- [x] Add one-command release verification, browser regression coverage and an upload-package generator.
- [x] Add GitHub CI and dependency-update configuration. Both are active on `bordeadavid24-rgb/HoloCAD` as of November 17. The main-branch verify workflow passed. Dependabot opened update pull requests that still need review.
- [x] Prepare the prototype and classroom validation plan in `prototype-plan.md`.
- [x] Publish the checked static release on Cloudflare Pages at [holocad26.pages.dev](https://holocad26.pages.dev).
- [x] Verify the live site's HTTPS response, required security headers, media, immutable caching, canonical URL and sitemap.
- [x] Deploy the host-specific film playback correction and pass the full browser regression checks against the public URL on November 13.

## Competition and team: confirmed and remaining

- [x] HoloCAD is registered for Samsung Solve for Tomorrow, confirmed by David on November 13. No further registration action is currently requested.
- [ ] Keep the confirmation email/submission identifier privately and follow the organizer's next-stage notices. The public page shows registration through November 17, 2026, while the linked rules PDF still prints November 3. David confirmed registration on November 13. The email was not copied into this repository. November 22: the signed-in Gmail for `bordeadavid24@gmail.com` has no message from `publicadvisors.ro`, and spam has none for the competition words. The only Samsung message in the last 70 days is dated 18 September and titled as the 2025 registration. A separate thread sent from this account mentions the 6th-edition registration, on 23 September and 14 October. Its body was not opened. The school account is not signed in on this Chrome profile. See `competition-status.md`.
- [x] Confirm participant eligibility, team membership and coordinating teacher against the current rules. Obtain any permissions the organizer requires. On November 17 the user confirmed that Bordea David, Oprea Petre Teodor and Cheslerean Stefan are 16–19 and enrolled at the school, and that Dr. Ing. Prof. Alexandru Constantin Tulica is the teacher named on the form. That is four people, inside the printed maximum of five. The registration form itself was not opened. Parental and image consent for the organizer are requested only if the team is selected.
- [x] Record responsibilities: David/software; Petre and Stefan/content; probably all three/future hardware; Tulica/professor. See `PROJECT-CONTEXT.md`.
- [ ] Agree the next website/social checkpoint, who operates the social accounts and who approves each publication. Official platforms and hashtags are recorded for that decision. Choosing the operator is the start of Petre and Stefan's content work.
- [x] Confirm the school/project wording and permission to publish the team photograph and institutional references. Keep approvals privately; do not put personal forms in this repository. On November 17 the user confirmed that the school permission exists. The permission document was not copied here. The photograph and the school name are already on the public site.
- [x] Check the permitted use of Samsung's name and competition branding. Keep prototype claims consistent with what has actually been built. November 17: the rules allow the competition name and require three hashtags on social posts; they do not license the Samsung logo. Source copy no longer says the physical prototype is underway or that optical tests are already done. The corrected sentences were uploaded to https://holocad26.pages.dev on November 17 and confirmed live.

Registration is user-confirmed; advancing to the further phase has not been confirmed. Check the organizer's actual notices for later requirements. Do not make hardware work or purchases a current launch requirement.

## Website publication and ownership

- [x] Verify the published URL and HTTPS deployment, including the actual response headers and interactive demo, using the release runbook in `release-runbook.md`.
- [x] Open the live site on a real iPhone/Safari and a real Android phone. November 22: the user said the phone check is all good. That closes the item as a user report. The checklist was not repeated from this machine. Earlier evidence: Test scrolling past the engine, horizontal rotation, selecting parts, voice mute, narrated film, menu, team image and landscape layout. November 17: Chrome 124 on the Android emulator FlotaMea_API35, which is not a physical phone, opened https://holocad26.pages.dev. Scrolling advanced the film and moved past the engine with no horizontal overflow. Selecting the piston, the voice mute control, the narrated film and its sound mute, the team photograph, and the menu all worked. Landscape showed the page. The engine viewport stayed black, so a visible model rotation was not confirmed. No iPhone and no physical Android device was attached. November 18: the user reported that no Android phone was available and that the live site looks good on an iPhone. That is a user-reported visual impression. The checklist above was not repeated or verified from this machine.
- [ ] Send the live link in a private message to yourself and verify the social preview image/title. This requires a real crawler on the final domain. November 17: an external crawler read the live card as title “HoloCAD | Modele CAD, în aer.”, the current description, and `https://holocad26.pages.dev/og-image.png` at 1200×630. The image uses the competition name and `#SFTRomania2026`, with no Samsung logo. A private-message unfurl was not sent. November 18: the live page and an external crawler both show the corrected description, “Concept de afișaj educațional prin reflexie Pepper's Ghost. Proiect al Liceului Internațional PREMS pentru Samsung Solve for Tomorrow.”, with the same title and the 1200×630 image.
- [x] Record the latest domain decision: the website address must be free. Retain the existing `https://holocad26.pages.dev` address with HTTPS and matching production metadata. Superseded on November 22 for `holocad26.com` only.
- [x] Remove paid custom-domain selection, purchase and connection from current launch tasks. Earlier registry research remains historical context only; availability is not zero-cost registration. Superseded on November 22 for the one name below.
- [ ] The user will purchase `holocad26.com` on November 23, 2026. On November 22 Verisign RDAP still returned no record. Buy only that name, in David's account, and keep the renewal private. Then connect it to Cloudflare Pages project `holocad26`, rebuild the canonical URL with `HOLOCAD_SITE_URL=https://holocad26.com`, and verify HTTPS. Leave `https://holocad26.pages.dev` working. Do not buy another domain or a paid hosting plan.
- [x] David chose `bordeadavid24-rgb` as the GitHub repository owner.
- [x] Point local Git `origin` at `https://github.com/bordeadavid24-rgb/HoloCAD.git`.
- [x] Complete migration to `bordeadavid24-rgb/HoloCAD`, verify the destination and preserve history. Leave the old `lalachmoon` repository intact. Verified November 17: https://github.com/bordeadavid24-rgb/HoloCAD is public, and https://github.com/lalachmoon/HoloCAD remains at `1ce1164`.
- [x] Upload/push the checked source to the agreed repository and confirm CI runs successfully. Do not upload `.env.local`, `.git`, local credentials, `node_modules` or release manifests containing local paths. Push of `44d9e95` succeeded, and https://github.com/bordeadavid24-rgb/HoloCAD/actions/runs/44102153626 passed. Tracked files include `.env.example` only, with no secret values found.
- [x] Keep the remote source and deployed release in sync. The CI configuration verifies changes; it does not automatically publish the site or grant hosting access. On November 17 the corrected build was uploaded to Cloudflare Pages project `holocad26`. https://holocad26.pages.dev serves the corrected concept copy. `node scripts/verify-live.mjs` and `npm run verify:landing` passed against that public URL. The November 13 package remains at `releases/holocad-site-2026-11-13.zip` with its original checksum. The new package is `releases/holocad-site.zip`.
- [x] Keep a previous verified ZIP and checksum for rollback. Save the hosting project URL and account recovery information privately. November 18: `releases/holocad-site-2026-11-13.zip` and `releases/holocad-site.zip` both matched their checksums. The public project is Cloudflare Pages `holocad26` at https://holocad26.pages.dev. Account recovery stays in David's hosting account and is not stored in this repository.
- [ ] Use individual accounts and two-factor authentication for GitHub and hosting; give teammates only the access they need. Do not share passwords or place API tokens in public files. November 17: `bordeadavid24-rgb/HoloCAD` had one collaborator, `bordeadavid24-rgb`, with admin access, and no pending invitations. The signed-in GitHub security page showed two-factor authentication is not enabled, no password is configured, and Google sign-in is connected. It was not turned on from this session, because enabling it needs a phone authenticator and recovery codes that must stay out of the repository. November 18: the Cloudflare user API for the signed-in `bordeadavid24@gmail.com` account reported that two-factor authentication is not enabled. It was not turned on from this session. The user said they will turn on GitHub and Cloudflare two-factor authentication later. Both stay off until they do that on their phone.

The current verified upload is `releases/holocad-site.zip`; a local binary patch of the prepared source changes is saved at `releases/holocad-source-changes.patch`. Both stay local and ignored. The source itself is now on https://github.com/bordeadavid24-rgb/HoloCAD . Dependabot opened four pull requests after the push. They are not merged. The checkout, GSAP, and three.js checks passed. The TypeScript 7 bump failed its check. Review those updates separately.

## Social videos: current priority

Owners: Petre and Stefan for content; David supplies software captures and technical checks. Target: nearly daily uploads, not automatic publication. Use `social-content-plan.md` for the initial 14-video backlog, production loop and per-clip record.

- [ ] Confirm target platforms/handles, posting operator, final approver and first launch date.
- [ ] Choose and assign the next batch of short video topics from the backlog. November 18: a recommended first three, with captions, is in `social-content-plan.md`. November 22: those three were filmed from the live site into local `social-clips/` and were not published.
- [ ] Draft scripts, captions and shot lists; confirm technical claims against what actually exists.
- [ ] Prepare reusable vertical editing/caption templates and permission-cleared team/product media.
- [ ] Record real website/software captures and label renders/concept footage clearly.
- [ ] Build a small buffer of finished clips to support nearly daily uploads.
- [ ] Human-review and publish each approved clip; record the date, URL and observations.
- [ ] Use audience questions and observed response to plan the next batch without inventing metrics or learning results.

## Define the first usable prototype: only after further-phase selection

Deferred by David. The following is a future preparation checklist, not current work. See `prototype-plan.md` for the plain-language optical-rig explanation.

- [ ] Choose one lesson and learner group with the teacher. Suggested starting point: explain piston/biela/crankshaft relationships using the existing engine example.
- [ ] State the learning outcome in observable terms, such as identifying three parts and explaining how reciprocating movement becomes rotation.
- [ ] Define what the first demonstration must do: load one approved model, rotate it, select and separate parts, provide reviewed explanations, and display synchronized optical views.
- [ ] Confirm the demonstration computer/OS, available screen, classroom lighting, viewing distance, budget ceiling and deadline. These facts are needed before final hardware choices or application packaging.
- [ ] Decide what runs locally, what needs internet, and how the demo behaves offline. Treat offline AI as unproven until measured on the chosen machine.

## Physical display and hardware: same conditional phase gate

- [ ] Inventory existing screens, computers, cables, power supplies, fabrication tools and materials before purchasing anything.
- [ ] Build a low-cost adjustable optical test rig before the final enclosure. Use the calibration procedure in `prototype-plan.md`.
- [ ] Measure readable image size, brightness, viewing zone, duplicate reflections and alignment in actual classroom lighting. Save photographs and observations.
- [ ] Compare candidate reflective materials and screen orientations using the same test image. Select from measured results rather than the presentation render.
- [ ] Confirm whether the current laptop/screen arrangement works without a separate controller board. Add a Raspberry Pi or other board only for a demonstrated requirement.
- [ ] Produce dimensioned enclosure/optical drawings after the setup is measured. Plan stable mounting, protected edges, cable routing, cooling and access for adjustment with the teacher/supervisor.
- [ ] Prepare a bill of materials with supplier links, quantities, actual quotes, shipping, available stock, total and contingency. Get the budget approved, then order.
- [ ] Assemble and calibrate the prototype. Record final dimensions, materials, display settings and wiring so the team can reproduce the setup.
- [ ] Run a complete demonstration for its intended duration and verify that it remains stable, readable and easy to transport/reassemble.

## Working application and model content: David, after website launch

- [ ] Confirm a lawful source/license for every imported model, technical image and explanation. Keep attribution requirements with each asset.
- [ ] Prepare one model with distinct, consistently named components, correct scale and transforms. Verify how it behaves before promising automatic recognition.
- [ ] Implement local model import, validation, a clear loading state and a useful error for invalid/unsupported files.
- [ ] Implement rotation, zoom, component tree/selection, isolation, separation/recomposition and reset on the actual model.
- [ ] Implement output views and orientation/calibration controls matched to the measured physical display. Test them on the real screen.
- [ ] Add reviewed component metadata and explanations with references. Make the text explanation available when audio cannot play.
- [ ] Add explicit playback/mute controls, prevent overlapping clips and test offline playback.
- [ ] Package and test the application on the chosen demonstration computer, including first launch, missing files, recovery and an offline restart.
- [ ] Verify model/file handling and any desktop permissions before distributing installers. Keep service credentials outside shipped frontend/application assets.

David is already working on the app. Before resuming application work, inspect its actual checkout and update the tasks from implementation evidence; do not infer that every item above is unimplemented. Hardware-specific output/calibration waits for measured hardware. This website task does not authorize silently expanding into a separate application project.

## AI: after launch and a reviewed usable demo

Deferred by David. Revisit scope and ownership after launch.

- [ ] Decide whether AI improves the chosen lesson enough to justify its latency, hardware needs and ongoing cost.
- [ ] Define supported questions and connect answers to component identifiers and reviewed references.
- [ ] Make the assistant state uncertainty for missing information and keep component highlighting tied to actual model data.
- [ ] Prepare teacher-reviewed correct, ambiguous and out-of-scope questions. Record answer quality, latency and failures on the chosen computer.
- [ ] Test internet loss, model/service unavailability and recovery to reviewed static explanations.
- [ ] Confirm any data sent to a service and the associated budget. Keep keys in an appropriate local/server secret store; do not embed them in distributed JavaScript.
- [ ] Describe only measured capabilities publicly. Do not claim validated offline inference until it works on the demonstration hardware.

## Classroom validation: after launch, discuss with Tulica

Deferred by David. Do not arrange a pilot or collect student data as part of the current website/social work.

- [ ] Arrange a supervised test with a teacher and a small group of students through the school. Obtain the permissions the school requires before recording people or collecting personal information.
- [ ] Use the same lesson task before and after the demonstration; record anonymous responses and observed difficulties using `prototype-plan.md`.
- [ ] Check whether students can identify parts, explain their relationship and complete the interaction without coaching.
- [ ] Record technical failures, setup time, explanation errors and accessibility barriers as well as positive feedback.
- [ ] Fix the most important issues, then repeat the test. Preserve the sample size and limitations when describing results; do not infer a proven learning benefit from informal enthusiasm.

## Demonstration and competition materials: discuss later

Deferred by David. These are future reminders; dates and required deliverables must come from the actual next-stage instructions.

- [ ] Prepare a short story: learning problem, intended users, current alternatives, HoloCAD's approach, measured evidence, limitations and next milestone.
- [ ] Record a short video of the actual device and application working together. Label renders and simulated/proposed behavior clearly.
- [ ] Prepare a live demo script, an offline fallback recording, spare essential cables and a setup checklist. Rehearse using the demonstration computer.
- [ ] Prepare the requested application/pitch materials using the organizer's current format and time limits. Include the budget, team responsibilities and evidence; do not invent scores, testimonials, partnerships or readiness.
- [ ] Submit the requested materials through the organizer's official channel and retain confirmation. Keep private participant documents outside the public repository/site.

## After launch

The active AI assistant keeps the maintenance record in `PROJECT-CONTEXT.md` during relevant sessions. There is no background watcher, scheduled task or auto-publisher; do not imply otherwise.

- [ ] Check the live site after every deployment and after domain changes.
- [ ] Review dependency/security update pull requests and rerun the release check before merging.
- [ ] Review hosting usage and any AI spending; remove unused credentials and team access when no longer needed.
- [ ] Update the website's progress statements and demonstration media only when the corresponding capability has been verified.
