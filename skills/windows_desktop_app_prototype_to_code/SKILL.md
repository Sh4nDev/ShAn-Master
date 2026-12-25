# Windows Desktop App From Prototype to Code

> Credit: ♡︎ 𝗦𝗵𝗔𝗻 ♡︎ — original skill for shan-master, plain markdown, no scripts run.

## Lock the prototype before building the app

Use this when the user asks to design, build, improve or fix a Windows desktop app — especially one delivered as a source project they compile and test on their own machine.

- Study the reference they name first (an existing app, its screenshots, a design library). Say what you actually saw and copy its formation, sizes and behaviour instead of inventing a premium look from the genre.
- Iterate the design as a preview they can judge — image, then motion, then interactive prototype — moving up only when the current stage stops answering their question. Each "improve again" round names the one dimension it improves (material, context, states, gestures) rather than polishing the same surface repeatedly.
- Keep a locked specification across rounds: size, resting and expanded states, what each state shows, navigation slots, hover/click behaviour, named features. Restate what stayed unchanged with each preview; a correction (halving the size, removing a home slot) becomes the new lock.
- Audit a named panel before redesigning it: current preview open, real faults in fit, spacing, empty space and data listed, then fixed. A well-designed panel can still sit badly in its frame.
- Check every slot for exact fit at the locked size before presenting: no overflow, no clipping, no large empty half. Sample data is labelled sample wherever the real app will read live data.
- Check plan/call limits before spending design-tool calls. A free plan may cap calls per month, not per day; count planned frames against the limit and choose a local preview route before the limit stops work mid-design.
- Code starts only after prototype approval, and builds the approved design, not a fresh interpretation. If native layout cannot match it closely, say so and propose the route that can — e.g. the prototype web layer hosted in the native shell behind a bridge — instead of shipping a grey approximation.

## Prove the code as far as your machine allows

- State the compile limit honestly in every delivery. If the framework cannot compile on your machine, the user's first build is the real compile test: never claim it compiles, matches the prototype or works until their build and screenshot confirm it.
- Before each delivery, run a static compile-safety sweep over the whole project, not just the last-edited file: leftover references to removed controls, duplicated names, unresolved identifiers, bridge actions with no handler on either side.
- Verify every framework API name, enum member and method against documentation for the exact framework/SDK version targeted — not the newest docs. Invented members, or members absent in that version (backdrop support checks, presenter minimum-size properties), each cost a full build round; ship the documented fallback for that version instead.
- Confirm the entry point exists: application definition, generated or explicit main method, startup object and single project reference checked together. A missing entry point fails the whole build however correct the feature files are.
- Resolve known folders through the OS API, never a hardcoded user path. A redirected or cloud-synced pictures folder may point where the literal path does not exist; create the target directory, handle absence, report the real saved path.
- Watch name collisions with framework types and properties. A control named after a framework state/property makes later code resolve to the wrong member; ambiguous type names from two imported namespaces get fully qualified everywhere.
- Sweep scope-name reuse and numeric overload ambiguity by name. Redeclaring a local/parameter inside a nested scope that already uses the name outside is a C# compile error; mixing byte and int in Math.Min/Max is ambiguous. Rename the inner local; cast numeric arguments to one type wherever the pattern appears.
- Keep composition/interop types in one family: brush, compositor and queue types from the OS namespace and the app-framework namespace do not convert into each other, and a COM object needs the activation pattern its interface expects, not a direct cast.
- Validate the package manifest against its schema before delivery; rejected capability names, namespaces or declarations stop deployment even when code compiles.
- Guard every optional OS object (notification icon, media session, device) before use. Missing pieces degrade to a fallback or quiet no-op — never a crash, never a feature that silently never fires.
- Trace each feature end to end before claiming it: interface control, bridge message, native handler, OS call, visible effect — plus the default value of every toggle, since wired-correctly-but-defaulted-off looks exactly like broken.
- No fake or sample data in shipped code. Tasks, lyrics, weather, prayer times and system figures come from the real source the user named (such as device location) or show an honest empty state.

## Change the real OS surface, safely

- System customisation applies to the real surface named — the original taskbar, say — never a duplicate or fake replacement beside it. "The original must change" means deleting the duplicate code path entirely, not defaulting it off, so it cannot reappear.
- Keep the locked project structure: one project stays one project (no helper, no second app), project files where they belong, solution file and runtime identifier as named. A rejected helper is folded into the main app or removed.
- Verify where settings are written and who reads them. A registry value in the app's private hive is invisible to the shell; check the exact key, hive and readback the OS uses before claiming a setting applied.
- Background effects stay separate from foreground content: transparency/glass changes only the bar background while icons, text and controls stay solid and readable. A preset that hides the bar shows itself briefly on apply, so the user sees it worked before it hides.
- Hide/reveal of shell surfaces uses only the official OS mechanism. Manually sliding the real taskbar can leave it stuck or broken; keep an emergency restore shortcut and startup recovery returning the surface to a working state.
- Effects you cannot see need a diagnostic readback for the user: target window, owner process, value written, value read back — so "nothing changed" can be traced to wiring, defaults, or the OS refusing.
- "No visible change" reported: stop adding features and trace that one path. Do not ask for a screenshot of a change that never happened; do not claim a root cause fixed until the trace shows where the instruction was lost.
- Stop guessing after repeated identical screenshots. Another guessed fix is not the answer; ask for the diagnostic readback first — target window and owner, region rectangle, window styles, accent/colour state, preset value at startup and at reveal — naming which hypothesis each value settles.
- Check each visual technique against the locked constraints before shipping. Layered alpha/colour-key fades icons, breaking an icons-stay-solid lock; region-only keeps icons solid but the background solid too. State that tradeoff and get the user's choice instead of shipping a lock-violating method and disclosing afterwards.
- Trace shell state across its lifecycle: apply/reapply at startup, after shell restart, on every reveal; confirm nothing clears the preset or resets the region on launch/reveal. Correct apply plus silent reset looks exactly like a fix that never worked.
- Hide and reveal are tested as one cycle: hide, cursor to edge, reveal in the locked shape, move away, hide again, reveal again. Hiding once and never returning on cursor approach is failure, however right the hidden state looks.
- A window region only clips the real surface; it cannot move OS-owned side elements (weather, tray, clock, notification controls) into the centre. Never promise them inside a smaller pill: keep them visible in their own side regions, size the centre so it clips none of them, disclose the limit before building.

## Voice and live animation that actually work

- Trace the voice path end to end before claiming voice works: microphone access, recognition session, confidence handling, command matching, spoken reply — each fails differently, and a voice button that opens is not a working voice feature.
- App consent is not OS microphone permission. An in-app Allow dialog records the user's choice but cannot override an OS privacy switch that is off; trigger the real system prompt where the platform supports it, state the limit plainly before building, never ship an Allow button that silently does nothing.
- Design recognition around the short timeout they report: keep listening through normal pauses, restart a timed-out session cleanly while voice mode stays on, show the listening state, reject low-confidence garbage instead of acting on it or displaying it as a command.
- Match a named reference formation element by element: orb, rings, dot count, equalizer bars recorded from the reference; dot/bar movement driven by live microphone level while speaking and listening; idle, listening and speaking states checked separately, so a looping idle animation is never passed off as live reaction.
- State voice-likeness limits before relaying or building a reply voice. If the exact named voice is unavailable on the device, say so, offer the closest available voice as a sample for approval, and promise no exact voice in the specification.

## Deliver so testing takes one step

- Whole fixed project as a fresh archive when they ask for the whole project — not single replacement files to place by hand. They extract to a fresh folder, so stale files cannot masquerade as current errors.
- List the archive contents before sending: project files at the archive root with no wrapper folder, only genuinely source files in the source folder, solution/project/entry files present in the listing.
- Internal app version and archive name are separate. A locked in-app version changes only in the archive filename between rounds; verify the internal version value in the project before delivery.
- Renaming is everywhere or nowhere: folder, solution, project, assembly, root namespace, window titles, user-facing strings — exact approved spelling, confirmed character for character when a spoken name could transcribe two ways.
- Build errors are answered from their exact text, fixing the whole class in the same round: search the project for the same pattern elsewhere, or one fault becomes many build rounds.
- Compare the built app against the approved prototype using their screenshot side by side: window size, spacing, radius, colour, typography, clipped content, element by element. If the build is nowhere near the prototype, admit it instead of calling it close.
- Report deliveries in evidence terms: what the static sweep checked, what remains uncompiled/unseen, their one test step, what result to report back. Progress updates stay short while they test; no nudging.
- "Wait" or "I'm testing" means stop: do not finish, improve or resend meanwhile. Resume from their test result or exact error text.

## Available connectors

- [Figma](/opt/hatch/connectors/figma/CONNECTOR.md) — design frames, when plan limits allow.
- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) — design frames and assets when that route fits better.
- `muse.connector_search` finds other connectors; `muse.skill_search` finds related skills.
- Nothing fitting? Look for a maintained API or MCP server and set it up via [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Microsoft Learn](https://learn.microsoft.com/) — current Windows app framework, composition, manifest and shell API documentation. Verify exact member names, namespaces and capability declarations there before writing code that uses them.

## Alternatives for better results

- Host the approved prototype web layer inside the native shell when native layout keeps missing the design; native code handles the OS effects the web layer cannot reach.
- Ask for one screenshot of the running app when a visual fault is reported, and compare it with the prototype frame instead of guessing from a description.
