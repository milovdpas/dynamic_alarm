# Progress

Living status for the Smart Dynamic Alarm build. Architecture lives in [PLAN.md](./PLAN.md);
code style and structure in [CONVENTIONS.md](./CONVENTIONS.md).

**Legend:** `[ ]` not started · `[~]` in progress · `[x]` done · `[!]` blocked

_Last updated: 2026-08-09_

---

## Resolved: the alarm is now fully native

The finding below was real and has been fixed by rewriting the alarm in Kotlin.
Nothing on the path from "the alarm is due" to "the phone makes noise" touches
JavaScript any more. **Awaiting device re-verification.**

```
AlarmManager.setAlarmClock          exempt from Doze, shows in the status bar
  -> AlarmReceiver (broadcast)      minimal work, system holds a wake lock
    -> AlarmService (foreground)    plays USAGE_ALARM audio, looping
                                    holds its own wake lock
                                    posts the full-screen-intent notification
                                    Dismiss / Snooze broadcast back to the receiver
BootReceiver                        re-arms from AlarmStore after a restart
AlarmStore (SharedPreferences)      durable, readable with no JS and no DB
```

`react-native-notify-kit` is removed entirely. `AlarmScheduler` kept its
interface, so the ring screen, engine, routing and tests were unaffected; only
the implementation behind it changed. The ring screen no longer starts or stops
audio, it only asks the service to stop or snooze, which means the alarm rings
correctly even if that screen never appears.

Foreground service type is `specialUse` with subtype `alarm`. `mediaPlayback`
would also work and is what several alarm apps declare, but it is meant for
user-initiated media and would be a misdeclaration on a Play listing.

---

## Original finding: the alarm cannot ring while the app is killed

Confirmed on device 2026-08-09, after a reboot and after a force-quit: the
notification appears at the right moment, but **no sound plays until the app is
opened by hand.**

The cause is architectural, not a bug. Audio is started from JavaScript, in the
notifee background event handler. When the process is dead there is no JS running,
and Android does not boot a JS context just to deliver a scheduled notification.
The `AlarmManager` part works fine, since that lives in the system. The sound does
not, because it lives in our bundle.

The cheap workaround does not hold either. Moving the sound onto the notification
channel would make Android play it natively, but notify-kit hardcodes
`USAGE_NOTIFICATION` when it sets a channel sound
(`ChannelManager.java:78`), so the alarm would play at *notification* volume on the
notification stream. For an alarm clock that is the wrong stream: a user with
notifications turned down and alarm volume up would not be woken.

**The alarm has to be fully native**, the way the system Clock app does it:
`AlarmManager` to a `BroadcastReceiver`, which starts a foreground `Service` that
plays the tone with `USAGE_ALARM` and posts the full-screen-intent notification.
JavaScript then only schedules and reads state, and is never on the path between
the alarm firing and the phone making noise. `docs/PLAN.md` already listed this as
the fallback if notify-kit proved insufficient.

Everything else built so far survives: `AlarmScheduler` keeps its interface, the
ring screen, actions, routing and engine are unaffected.

## M0 is complete

Every failure mode that would make this untrustworthy as an alarm has been
exercised on hardware (LineageOS, Android 36, preview build) and passes:

| Verified | |
|---|---|
| Sound on the alarm stream, user's own system tone | pass |
| Ring screen over the lock screen | pass |
| Through Focus / Do Not Disturb | pass |
| With battery saver on | pass |
| After force-quit from recents | pass |
| After a device reboot | pass |
| Notification Dismiss with the app killed | pass |
| Dismiss returns to the lock screen | pass |
| Two alarms armed at once | pass |
| Missed alarm recorded and notified, app never opened | pass |

The alarm is entirely native. Nothing between "the alarm is due" and "the phone
makes noise" touches JavaScript.

**Next:** M1. `apps/api` still does not exist.

---

## Current state

**Where things are, 2026-09-08, evening.** M0 through M3 are done and verified on
a phone: the alarm rings natively, follows NS and TomTom, moves under the anchor
rule, and the app has an Alarms tab, reminder alarms, a lock, and previews for its
hard states. M2.8 below is built, deployed, and walked through on the phone over
adb; the device round is written up at the end of that section. It found four
bugs in the push path, fixed the same evening and verified on a second local
build. The fixes are **not yet committed**. Nothing is waiting on hardware except
letting a real alarm ring, and the API needs a deploy for the service-name fix.

The milestone in progress is below. Everything else that is agreed but not
scheduled is under "Agreed, not yet scheduled" near the end.

### Now: M2.8, the week the app can see

The arc that follows the fix of 2026-09-07. Ordered by what unlocks what; stages 0,
1 and 5 ship in one build, 2 to 4 are one arc, 6 whenever.

- [x] **0. Retire rung mornings.** Tick retires passed rows, reads exclude them,
      the phone drops them before arming, dismissal is reported. Mutation-tested.
      *Verified on the phone: a fresh install plans and arms the week with no
      banner, and on 2026-09-09 the owner let an alarm ring and dismissed it;
      Today afterwards showed the next morning armed, no banner, no stale card.
      The first schedule morning to ring for real is the remaining proof, and it
      needs no action: open the app after it rings and expect the day after.*
- [x] **1. One-off alarms ring once; the time picker opens itself on a new alarm.**
- [x] **5. Support link in Settings.**
- [x] **2. Plan the whole week.** Every matching morning inside seven days has a
      row and a plan, `PENDING` beyond the eight hour window, looked at once a day
      until then. The sweep reads announced works and matches them to a morning by
      their window. *Cost: one call per morning once, then one new morning a day,
      plus at most seven far checks per morning; asserted in `packages/core`.*
      *Verified on the phone: three mornings, nine OS alarms held.*
- [x] **3. Calendar tab.** A fourth tab with agenda, day and week views, mirroring
      the structure of `marathon_schema/components/calendar`. Each day shows every
      ring: schedule mornings, hand-set alarms, reminders. Day detail for a
      schedule morning: wake time, skip this morning, and the routine steps as a
      checklist for that date. Per-date step overrides live on the occurrence
      (`disabledStepIds`), recompute the wake time from the stored journey with no
      NS call, reason `USER_EDITED`, and re-anchor that morning.
- [x] **4. Notifications when a future morning changes.** Pushes for `PENDING`
      mornings with the day named in the copy; the tap lands on the journey page.
      Same opt-in switches as today.
- [x] **6. Donate prompt, rate prompt plumbed but off.** Thirty days after the
      device registered, then monthly, stopped by "I already donated" (stored on
      the device, replaced by Stripe later). Rate prompt behind a constant until a
      store listing exists. Debug panel triggers for both.

Design decisions for 3 and 4 are recorded under M2.7 and in the decisions log as
they are made.

**What building 3 taught.** A per-date step override has to be read by *every*
place that measures the routine for that morning: the tick's recompute, the
soonest-morning re-plan on refresh, and the replacement chooser, or the next one
of them quietly puts the shower back. The tick case hid from its first test: the
monotonic rule refuses the earlier move the regression would cause, so
`currentWakeAt` survived by accident while the stored plan, which the screen shows
and "move it anyway" applies, regained the shower. The test asserts on the plan.
Month view is deliberately absent: the data reaches a week, and a grid of empty
cells is a picture of that gap.

**What building 4 taught.** Every push was data only and silent, so the phone
never showed anybody anything: it re-armed the alarm and stopped. That was right
for tonight's morning, which the ring screen explains, and wrong for Thursday's,
which nothing else would ever mention. The phone now posts a notification itself,
in the reader's language with the day first, for any push about a morning beyond
the arming window, and stays silent inside it. Tapping it opens that morning's
journey page. Pushes carry the morning's date and wake time so the phone can
decide and word this without a lookup at 22:00 in a background task.

The held-alarm baseline was a single record, overwritten by whichever morning was
armed last. Harmless with one morning; with a week of them a push about Thursday
was judged against Friday. It is keyed by morning now, and forgotten when the
orphan sweep cancels one.

**6 in one paragraph.** The device response carries when it registered, and the
prompts count from that rather than from a date on the phone, so clearing storage
does not restart them. A rating after a fortnight, once, behind `RATE_ENABLED:
false` until a store listing exists; a coffee after a month, then monthly, stopped
for good by "I already did", which is self-reported because a donation page has no
callback, and is the field Stripe will write to. `Alert.alert`, one per session,
on Today. The debug panel shows either on demand with the real buttons.

**What building 6 found.** The API test harness called `AppDataSource.initialize()`
directly, bypassing `connectDatabase()` and its `SET time_zone`, so every
`created_at` the tests ever read was the database's Amsterdam wall clock. Nothing
asserted on one until the registration date reached the wire, and the first test
that did found a device registered two hours in the future. The harness goes
through the connector now, as production does.

**A second agent's review, 2026-09-08.** Nine findings, every one confirmed against
the code and fixed:

- A pull to refresh armed only the soonest morning per schedule, and the orphan
  sweep then cancelled the rest of the week's OS alarms and forgot their
  baselines. The list is read again after arming.
- Nothing rolled the horizon: only `arm` created rows and the phone only armed
  when it had nothing listed. The tick tops the week up hourly, beside the tick
  rather than inside it so a test driving one tick over one morning is not also
  planning a week for every schedule in the table.
- Skipping a morning or leaving a step out refreshed the list and stopped; the
  phone rang at the old time until Today was next focused. Both screens now make
  the OS follow the change through `syncOsAlarms`.
- A new one-off pinned to tomorrow kept that date when its time was changed
  minutes later. A changed time re-pins.
- The provider limiter was sized for one call per request; arming and reset plan
  eight. They have a limiter of their own.
- An outside tap on Android dismissed the donate dialog without any button, so
  it came back every cold start. Asked is marked before the dialog is shown.
- Held baselines were never pruned for fired mornings and sorted as text. Pruned
  on write, sorted as instants.
- Editing a rung morning re-anchored it to the past and armed it again. Refused.
- A ternary with identical branches, and an unused import.

Two things the review round found about the tests themselves: the fixture's
"wake time's own date" rule failed every day after 05:30 local, because a re-plan
for today found today's 08:30 already gone; it now picks the next morning whose
arrival is ahead. And a mutation test for the top-up passed when it should not
have, because the clock had moved a day and the assertion looked at the wrong
"soonest". It asserts on exactly one planning call now.

A second pass found three more, all minor and all fixed: the week top-up loop
had no per-schedule guard, so one device's provider exception cost every later
schedule an hour of horizon; the screens' `.catch` sat on the OS sync rather than
on the list read inside it, so a failed read after a landed skip reported the skip
as failed; and the OS sweep existed twice. The load path now uses the same
`syncOsAlarms` the screens do, so exactly one place decides what the OS holds.

That one place now has direct coverage: `syncOsAlarms.test.ts` drives it against a
fake scheduler and asserts on the set of alarms the OS ends up holding, including
that a skipped morning is cancelled rather than armed, an orphan is swept, a
hand-set alarm is left alone, and one refusal costs one morning. Both the skip
filter and the orphan sweep are mutation-tested. It was untested while it lived
inside the hook; the refactor is what made the test possible.

**On the phone, 2026-09-08 evening.** API deployed, release APK built locally and
driven over adb, with `dumpsys alarm` as the source of truth for what the OS holds.
Each row is its own pass or fail.

| Checked | |
|---|---|
| Fresh install plans the week: Thursday, Friday, Tuesday, nine OS alarms, no banner | pass |
| Today names the first of three rings, ten minutes before the wake time | pass |
| Alarms tab lists the week; Calendar week view renders | pass |
| Unticking Shower for Thursday moves its three OS alarms ten minutes later, Friday untouched; ticking it back restores them | pass |
| Skipping Thursday removes its three OS alarms; unskipping restores all nine | pass |
| A simulated cancellation on Thursday, two days out, moves the alarm 07:44 to 07:29 within a minute, banner names the service | pass |
| The move is announced as a notification while the app is in the background | pass |
| The move is announced while the app is on screen | **fail**, fixed, passes on the second build |
| Reminder rings follow a pushed move | **fail**, fixed, passes on the second build: a cancellation pulled 07:34, 07:39, 07:44 to 07:19, 07:24, 07:29 with the app in the background |
| One notification per change; tapping it opens the morning | **fail**, fixed, passes on the second build |
| Every armed morning is on the held baseline, so a push about any of them can be judged | **fail**, fixed, passes on the second build |
| "Plan this morning again" puts the real journey and all nine alarms back | pass |
| Debug panel: onboarding rehearsal, banner previews, both prompts render | pass |

The failures, and what they were:

- **The push moved the last ring alone.** `applyWakeChange` re-armed
  `occurrence-<id>` at the new time and never touched `#r1` and `#r2`, so a
  cancellation that pulled 07:44 to 07:29 left the OS holding 07:29, 07:34 and
  07:39: the wake time, then two more rings after its owner was up. The move
  back left two reminders twenty minutes early. A push carries no reminder
  setting and the phone may be offline, so the setting now travels on the held
  baseline, and one helper, `armRingChain`, writes every chain for both the app
  and the push, cancelling reminder ids the new chain no longer has. Tested
  against a fake OS from both sides.
- **Nothing showed while the app was open.** Expo's default for a notification
  that arrives with the app in the foreground is to show nothing unless a
  handler says otherwise, and none was set. The first test ran with the debug
  panel on screen and produced a moved alarm and no explanation. A handler now
  lets this app's own notices through, and only those: the server's pushes are
  data with nothing to show, and letting them through would put an empty card on
  the shade.
- **Two notifications for one change, grouped, tap goes nowhere.** The server
  sends the move and the news behind it as two messages; both were announced, so
  Android grouped them under a row whose tap opens the app rather than the
  morning. The move's own sentence already carries the news. Notices now post
  under one identifier per morning, so the later card replaces the earlier, and
  a disruption notice stays quiet when a move for the same morning was announced
  inside ten minutes.
- **The held baseline kept one morning of three.** Found on the second build of
  the evening, when a cancellation push produced its notification and moved
  nothing, and the debug panel's "This device holds" named Tuesday while
  Thursday was the soonest morning. The week is armed in parallel, and each
  morning remembered itself by reading the record, adding an entry and writing
  it back; three of those overlapped and the last write won. It is the same
  lost update that made two earlier pushes read `IGNORED_UNKNOWN_HELD`, which
  had looked like ordinary ordering. Writes to the record are serialised through
  one queue, and the test arms three mornings at once.

One thing seen and left alone, for its owner to judge: a delay simulated and
then a cancellation on the same morning had the replacement chooser search from
the *delayed* departure, so it picked the 08:40 Sprinter that arrives eighteen
minutes late and moved the alarm later, while the 08:10 that arrives on time was
still there. A train that is first late and then cancelled is a real sequence.

**A review of the device fixes, 2026-09-08, late.** All four confirmed correct;
three findings, all fixed: the disruption notes and the announced-notices record
did the same unserialised read-modify-write the held record had just been cured
of, and both now go through a write queue with a concurrent-write test on the
notes; the blank service name was still let through by the ring screen and the
Today banner, so it is normalised once on the way into the notes rather than at
each reader; and the API half of the service-name fix had no test, so the
monitor check suite now delays every leg of a journey and asserts the notice
names the train, says nothing when only the ride and the walk are late, and reads
a blank train name as no name.

A second pass found the mirror of that last fix: the phone's own reading of a
delay, which the ring screen and the Today banner compute live from the plan,
walked every leg with no type filter while the server had just started skipping
the walk, the ride and the car. The two readings had stopped agreeing, which the
function's own comment says they must. The phone skips the same three legs now,
with the same three cases as the API test.

**Found by its owner, 2026-09-09.** A one-off set for 00:36 rang, was dismissed,
and the Alarms tab still showed it switched on with "No time yet" under it. The
switching off lived in the OS reconciliation alone, and the tab read the list
before reconciling, so the row was one visit behind. Reading the list now
switches off any one-off whose moment has passed and writes that back, the
dismissal itself triggers a reconciliation for a hand-set alarm, and a one-off
that is off reads "Once" rather than "No time yet".

Two things noticed. "Take it back" after a simulated **cancellation** cannot
restore the original train, because the monitor refreshes the itinerary it holds,
which is by then the replacement; "Plan this morning again" is the way back, and
the panel's status line now says so. And the notice title "something about your
journey" is a placeholder for a better sentence, left for its owner to word.

---

## M0: prove the alarm works

The whole product is worthless if this fails, so it comes first. No transport APIs
and no UI polish until an alarm has actually woken someone up.

### Scaffolding
- [x] Root workspace (`package.json`, `tsconfig.base.json`, `tsconfig.json`, `.gitignore`)
- [x] `apps/mobile`: Expo SDK 57 via `create-expo-app`
- [x] `apps/mobile` cleaned of template demo content
- [x] `packages/types`: domain types, DTOs, `API_ENDPOINTS`, tuning constants
- [x] `packages/core`: engine, risk buffers, monitor cadence, fixture provider (51 tests)
- [ ] `apps/api`: Express 5 + TypeORM + Knex *(deferred; M0 does not need it)*
- [x] `docker-compose.yml`: postgres :5433 + redis :6380 (non-default ports, no clash)
- [x] Metro config for monorepo (`watchFolders`, `disableHierarchicalLookup`, src aliases)
- [x] Cross-workspace type-check passes

### Native alarm
- [x] `react-native-notify-kit` installed (10.5.0, peer range `react-native >=0.73`)
- [x] **…and compiling on RN 0.86.2.** The EAS build succeeded and the APK installed and ran.
      The biggest open risk in M0 is closed; no SDK 56 downgrade needed.
- [x] `modules/alarm-sound` local Expo module. Kotlin compiled, present in the binary
      (the Expo Go "Cannot find native module 'AlarmSound'" error is absent on the dev build)
- [x] Ringtone picker via `ACTION_RINGTONE_PICKER` + `OnActivityResult`
- [x] Playback on `USAGE_ALARM` stream, looping, with mute detection
- [x] `expo prebuild` produces an Android project with all 8 alarm permissions
- [x] `AlarmScheduler` abstraction + Android impl (`SET_ALARM_CLOCK`) + iOS fallback
- [x] Full-screen intent config + ring route + cold-start/foreground routing
- [x] `eas.json` with a `development` profile
- [x] Runs in Expo Go with alarms cleanly disabled (no crash, honest banner)
- [x] EAS dev build installs and launches on the physical Android device
- [ ] **Rebuild needed:** the first APK predates the AsyncStorage dependency

### House conventions adopted from the other apps
- [x] Prettier: 4-space, single quotes, 100 cols
- [x] `assets/Stylesheet.ts` tokens (`Spacing`, `FontSize`, `Radius`, `Colors`)
- [x] `ThemeContext` + `useThemeColor`, light/dark persisted
- [x] i18n with **nl** and **en**, Dutch first
- [x] `Axios` static class + `config.ts`
- [x] PascalCase components, `utils/{contexts,hooks,modules}` layout
- [x] ESLint configured; `npx expo lint` passes clean, with the native-import guard rule

### Known Android behaviour (not a bug)

**A full-screen intent does not, by itself, let an activity show over the lock
screen.** It only *launches* the activity; without `android:showWhenLocked` and
`android:turnScreenOn` on `MainActivity`, Android starts it behind the keyguard,
so the alarm rings but nothing is visible until the phone is unlocked by hand.
This is exactly what separates our alarm from the system Clock app. Applied via
`plugins/withAlarmLockScreen.js`, because `android/` is generated and a manual
manifest edit would be wiped by the next prebuild.


**A full-screen intent does not launch while the phone is unlocked and in use.**
From Android 13 on, the system deliberately shows a heads-up notification instead.
The ring screen only takes over the display when the device is locked, which is
the case that actually matters for an alarm clock.

**Test the 30-second alarm with the screen off and the phone locked.** Testing it
unlocked exercises the heads-up path and proves nothing about waking anyone.

**After a reboot, alarms are only restored once the phone has been unlocked at
least once.** Android delivers `BOOT_COMPLETED` after first unlock for apps that
are not direct-boot aware, and notify-kit's reboot receiver re-arms from there.
So a phone that reboots overnight and sits at the lock screen has no alarm armed
until someone touches it. Every mainstream alarm app has this limitation, but it
is a real hole in the promise and M1 should decide whether to say so in the UI.

Use the 10-minute button for reboot tests; 30 seconds is not enough time to
restart.

### Verify on a `preview` build, not a `development` one

A development build is a real APK containing our own native code, so it does
genuinely exercise the alarm chain. It is still the wrong thing to sign off on,
for one concrete reason: it is `assembleDebug` and **loads its JavaScript from
Metro over the network**.

After a reboot, or with the laptop asleep or off the network, there is no Metro.
The native alarm will ring, because that path is now pure Kotlin, but the ring
screen is JavaScript and cannot load, and `expo-dev-launcher` may show its own
screen instead of the app. That reads as a failure when it is not one.

It also means **the earlier reboot test was confounded.** Under the old design the
sound came from JavaScript, so "no Metro" and "no JS context" were
indistinguishable. The conclusion held anyway, since JS-dependent audio is wrong
either way, but the evidence was weaker than it looked.

```bash
npx eas build --profile preview --platform android    # release, JS bundled in
```

Same package id, so installing it replaces the development build; reinstall the
development build afterwards to go back to hot reload.

For the record, the debug-only manifest additions (`SYSTEM_ALERT_WINDOW`,
`usesCleartextTraffic`) live in `android/app/src/debug/AndroidManifest.xml` and
never reach a release build. That closes an earlier open question about stray
permissions before a Play submission. One consequence worth knowing when a
preview build cannot reach the API: **a release build cannot talk to `http://`
at all**, so a LAN address baked into one fails instantly, with a message that
blames the network.

### The runtime version does not notice a native dependency

`runtimeVersion` follows `appVersion`, so adding a native module **does not**
change it. An update published afterwards is still offered to a build that has
none of that native code, and there is no version check standing in the way.

That is survivable here only because of the house rule: every native module is
loaded through `loadOptionalModule`, so a binary that lacks one shows a sentence
saying a rebuild is needed instead of failing to evaluate the module that
imported it. The rebuild banner names the missing ones, which is why every new
dependency gets an entry in `nativeDiagnostics.ts` at the same time it is added.

Worth considering before this bites somebody who is not us: the `fingerprint`
policy computes the runtime version from the native project itself, so adding a
dependency bumps it and older builds stop being offered updates they cannot run.
The cost is that a build is needed more often, which is exactly the constraint we
are working around at the moment, so it is a decision rather than an obvious win.

### JavaScript changes do not need a build. `eas update` ships them

Found on 2026-08-17, when the free plan's Android build allowance ran out with
the push path still unverified. It cost nothing, because none of it needed a
build.

`expo-updates` is installed and configured: `runtimeVersion` follows the app
version, and each profile publishes to a channel of its own name. So an installed
preview build can be given new JavaScript over the air, unlimited and free, for
as long as its **native** code still matches:

```bash
npx eas update --branch preview --message "what changed"
```

The line that decides whether this is allowed is in the git history, not in a
config file: **no native dependency has changed since `c1f50d8` (2026-08-13)**,
the commit that added `expo-task-manager`. Everything since is JavaScript. Check
before assuming:

```bash
git log -p <last-build-commit>..HEAD -- apps/mobile/package.json | grep "^[+-].*\"expo\|^[+-].*react-native"
```

Empty output means an update is enough. Any line at all means a build, and a
build the store of installed apps will not accept as an update until it exists.

Two things an update carries that are easy to forget it carries:

- **`EXPO_PUBLIC_*` values are inlined into the bundle**, so an update can fix a
  wrong API address in an already-installed build. Pass `--environment preview`
  so it takes them from EAS rather than from the local `.env`, which holds a LAN
  address a release build cannot use.
- **Nothing native.** New permissions, new Kotlin, a new Expo module: none of it
  travels this way, and an update that assumes otherwise produces a JavaScript
  error on a phone rather than a build failure on a machine.

### Device verification (each is a separate pass/fail, do not collapse)
- [x] **Makes a sound** (verified on LineageOS, system alarm tone via the picker)
- [x] **Ring screen appears over the lock screen** (needs `USE_FULL_SCREEN_INTENT`
      granted by hand on a sideloaded build; the harness shows its state)
- [x] **Rings with the app backgrounded** (heads-up notification, Dismiss works from it)
- [ ] Dismiss returns to the lock screen rather than the app home screen
- [x] Rings with the screen locked (app alive)
- [x] **Rings after force-quit from recents** (preview build, LineageOS). The
      ring screen appears over the lock screen and the alarm sounds. This is the
      test the JS design failed and the native rewrite exists for.
- [x] **Rings after a device reboot**, when the phone is unlocked before the
      alarm is due. Sound plays, the notification opens the app.
- [x] **Notification Dismiss works with the app killed**, both from the lock
      screen and the home screen. It broadcasts straight to the native receiver,
      so no JS is involved.
- [x] **Dismiss leaves the ring screen** and hands back the lock screen
- [x] **A missed alarm is recorded and surfaced**, both as a notification and in
      the app
- [x] **The missed notification arrives at boot with the app never opened.**
      Confirmed 2026-08-09.

### `BOOT_COMPLETED` arrives 100 to 175 seconds after boot

Measured on device across two restarts: 100s and 174s. Not immediate, and not
tied to app launch.

That delay caused a wrong diagnosis earlier. Opening the app within the first
couple of minutes lets the app-start re-arm run first, which looks exactly like
"the boot receiver never fires". Two separate mistakes fed it: the readout
initially lumped `MY_PACKAGE_REPLACED` in with `BOOT_COMPLETED` under one "boot"
label, so installing a build was indistinguishable from restarting the phone; and
it recorded when the receiver ran without recording when the device booted, which
made the timestamp uninterpretable.

Both fixed. The diagnostic now records the real intent action and stamps each
boot re-arm with the boot it belonged to, so a stale timestamp cannot be read as
a current one.

**Product consequence:** an alarm due within roughly three minutes of a restart
completing may be missed, because nothing re-arms it until the broadcast lands.
Irrelevant for a phone that reboots overnight ahead of an 06:53 alarm, and the
missed notice covers it honestly when it does happen. Worth remembering rather
than fixing.

- [x] **Two alarms armed at once.** Confirmed working, which is what the
      `PendingIntent` identity keyed on alarm id was for.

### Not yet exercised at all
- An alarm surviving an app update rather than a reboot (`MY_PACKAGE_REPLACED`)
- Snooze end to end (disabled behind `SNOOZE_ENABLED`)
- Anything on iOS

### Deliberate behaviour: an alarm that expires while the phone is off does not fire

Observed and expected. `AlarmStore.pruneExpired` drops alarms whose time has
already passed before the boot receiver re-arms the rest. Firing a 06:53 alarm at
09:40 is not a recovery, it is a second problem.

The consequence is that a phone which reboots overnight and is not unlocked has
no alarm at all that morning. `BOOT_COMPLETED` only arrives after the first
unlock, so nothing can run before then either way.

**Now handled.** `pruneExpired` moves expired alarms onto a missed list instead of
deleting them, and `MissedAlarmNotifier` posts a notification from the boot
receiver. Natively, so it works with no JS running.

The notification matters more than the in-app notice: someone who overslept
because their phone rebooted will look at their phone, not open an alarm app they
have no reason to open. The in-app banner is a backstop for a dismissed
notification, with an acknowledge button that clears the list.

Its wording rides on the stored alarm (`missedTitle`, `missedBody`), resolved
through i18n at schedule time, for the same reason the Dismiss label does: the
boot receiver has no React tree to translate anything. `{time}` is substituted
natively so it honours the device's 12 or 24 hour setting.

Deliberately a **separate, quieter channel** at `IMPORTANCE_DEFAULT`, not the
alarm channel. It does not bypass Do Not Disturb and does not use the alarm
stream. The moment for waking someone has passed; a second klaxon would be worse
than useless.
- [x] **Rings with battery saver enabled**
- [x] **Audible through Focus / Do Not Disturb**

### Keys
- [x] NS `Ns-App` subscription obtained
- [x] TomTom API key obtained
- [x] `apps/api/tools/smokeTransport.ts`: one live call each to NS and TomTom, then a real wake time from the result

```
Arrive by Wednesday 12 Aug 08:30 (Europe/Amsterdam)
  WALK   07:42 Origin -> Utrecht Centraal
  TRAIN  07:56 Utrecht Centraal -> Amsterdam Zuid
  WALK   08:19 Amsterdam Zuid -> Destination
  wake at 06:58, leave at 07:33, 4m risk buffer, feasible: true
```

---

## M1: static smart alarm

Real alarm driven by the engine. The API turned out to reach further than planned:
the transport providers were built early to de-risk them, so `/plan/preview` runs
against live NS and TomTom rather than a hand-entered duration.

**Backend**

- [x] `packages/core` wake-time engine + vitest table tests (51 tests)
- [x] Anonymous device registration (`POST /api/v1/devices`, expo-secure-store)
- [x] Entities: Device, Place, Routine, RoutineStep, Schedule
- [x] Places CRUD + `GET /places/autosuggest` proxying NS Places
- [x] Routines CRUD, steps replaced as a unit
- [x] Schedules CRUD with cross-resource ownership checks
- [x] `POST /plan/preview` for all three modes (fixed, public transport, car)
- [x] `CarJourneyService` + `TransportProviderFactory`, so the engine reads one shape
- [x] `tools/smokeApi.ts`: 16 live checks against real NS and TomTom, including the refusals
- [x] 53 integration tests over the real app, database and middleware (`npm test -w @alarm/api`)
- [x] `.env.dist` for envsubst-based deployment
- [x] Postman collections in `docs/postman/`, split app-facing and backend-only

**App**

- [x] Settings screen: three opt-in disruption settings, filtered by travel mode, diagnostics behind the version
- [x] Reach the API from a physical device (base URL resolution, cleartext on preview builds)
- [x] Typed API client over the M1 endpoints, device registered on first launch
- [x] Onboarding flow (places, routine, schedule, train choice, adjustments)
- [x] Routine editor
- [x] Schedule screen: arrival time, days of week, fixed travel duration
- [x] Engine result drives a real scheduled alarm
- [x] Offline mirror, though not with SQLite. The API cache already holds the
      schedules, the routines and the last known occurrences, so a second store
      would have been a second copy of the same rows. `computeLocalPlans` works
      the next morning out on the device with `@alarm/core`, which is the claim
      that package was created for and the last one that had never been true:
      until now only the server ever computed a wake time. Used **only** when
      the API cannot be reached and nothing is armed, never over the top of a
      server plan, and always labelled on screen. Pessimistic by a flat ten
      minutes, because the padding stands in for "nobody has checked" rather
      than for anything about the journey. Eleven tests
- [ ] Language selector in settings (see PLAN.md). The storage key and the language
      list already exist; what is missing is the row that writes them

The offline mirror is the only M1 item left, and it is deliberately last. Its
point is recomputing the anchor with no connectivity, which only matters once the
monitor is moving times around; today the device arms from a single API call and
says plainly that it does not update while you sleep.

Push token registration landed with the first M2 chunk: the app requests
notification permission, fetches an Expo token and sends it, only when it has
changed. Every failure is a named reason shown in the debug panel rather than an
exception, because a device without a token still wakes on its anchor.
- [x] Move the M0 harness off the home screen into a hidden debug panel


## M2: NS live

Where the product actually becomes itself.

- [ ] `TransportProvider` interface + `FixtureProvider`
- [x] `NsModule`: `/api/v3/trips` station to station, `searchForArrival`, `addChangeTime`
- [x] `JourneyPlannerService`: door-to-door composed from NS rail + TomTom walking legs, since the `Ns-App` key refuses coordinate planning (`API_KEY_NOT_ALLOWED_TO_PLAN_DOOR_TO_DOOR`)
- [x] `ctxRecon` refresh path (walks re-attached from the stored journey, so a refresh stays one NS call)
- [x] Places autosuggest proxy for address entry
- [x] `ScheduleOccurrence` + `AlarmEvent` entities, with the unique (schedule, date) key and the (state, next_check_at) index the loop claims on
- [x] Monitor loop: minute tick, `nextCheckAt`, `FOR UPDATE SKIP LOCKED` with a five minute lease
- [x] Cadence ladder (30m / 10m / 3m bands), verified against the live database: five armed occurrences claimed, refreshed and pushed out 30 minutes in 1.1s
- [x] The tick is a route driven by the VPS scheduler, not a timer inside the process (see below)
- [x] Global disruption sweep promoting affected occurrences, one NS call per tick for everyone
- [x] Anchor vs live split, with the monotonic-later rule now where it belongs: on the device, applied to what the OS actually holds
- [~] High-priority push → device reschedules. Written and wired both ends; unverified on a phone, see below
- [x] NS call-count instrumentation and loud 429 logging. Every tick reports what
      it spent and what the process has spent in the last five minutes, and a
      warning fires at two thirds of the budget rather than waiting for the
      refusal. Measured: a sweep-only tick costs 1 NS call, a re-check 1, and a
      cancellation re-plan 4 NS plus 2 TomTom
- [x] Audited the call sites afterwards. One saving: the sweep now asks the
      database whether anything is armed before asking NS anything, which stops
      roughly a thousand requests a day during the hours no alarm exists. The
      rest were already minimal, and PLAN.md records why so it is not
      re-litigated monthly
- [ ] The "you can sleep 12 minutes longer" moment works end to end

### What the M2 tests assert, and what they deliberately do not

31 new assertions, chosen by one question: what breaks without anything failing?

- **The sweep's suppression rule** (`releaseTime` vs `lastCheckedAt`). Losing it
  breaks nothing visible: alarms still move, nothing errors. The only symptom is
  the per-night call count going from about 35 to 360 and a 429 in the middle of
  someone's night. Mutation checked: removing the comparison fails the test.
- **Push bookkeeping.** A failed send must write nothing, so it is
  indistinguishable from one that never happened and the next tick retries it. A
  successful one must record what it sent, so the same time is not sent twice.
  This branch is unreachable in development, where no device has a push token,
  so a test is the only thing that has ever exercised it.
- **Two workers, one database.** Four due occurrences, two concurrent claims,
  and every id claimed exactly once. This is the property that makes running a
  second API instance safe rather than merely tempting.
- **The monotonic rule, both halves**, in `packages/core` beside the cadence
  tests: whether the server should send, and whether the device should apply.
  Including the case that only appears in production, a retried push arriving
  after the device has already moved on.

Two things moved to make that possible, and both are better for it. The rule now
lives in `@alarm/core` as `shouldSendWakePush` and `resolvePushedWake`, so the
server and the app cannot drift apart; a disagreement between two copies would
have surfaced as somebody waking at the wrong time rather than as a failing
build. And delivery moved out of `MonitorService` into `PushDeliveryService`,
which takes its `PushService` through the constructor, so the bookkeeping can be
asserted without a live Expo call.

**Not tested, and said plainly rather than implied:** the payload reader in
`apps/mobile/src/push/wakeChangePush.ts`. `apps/mobile` has no test runner at
all, and adding one for a single function is not worth it yet. The decision it
feeds is tested in core; the parsing itself is verified the only way that
actually counts, by a push arriving on a real phone.

### The disruption sweep closes the gap the cadence leaves

The ladder is slow far from the alarm on purpose: an occurrence six hours out is
checked every thirty minutes. That leaves a real gap, a cancellation announced at
04:10 for an alarm checked at 04:00 and 04:30, and it is exactly the case the
product exists for.

One NS call per tick closes it for everybody at once: a flat 1440 a day whether
there is one occurrence or ten thousand. Anything touching a station an armed
occurrence travels through is pulled forward to be checked immediately, so a
cancellation is noticed within about a minute even in the widest band.

The part worth remembering is when it stops. A six hour disruption would
otherwise promote the same occurrence every minute, turning 35 calls a night into
360 for one alarm. Promotion is therefore tied to the disruption's own
`releaseTime`: an occurrence is promoted only if it has not been checked since
that disruption was last published. An announcement costs one extra check, an
update to it costs one more, and a disruption that merely continues costs
nothing.

Verified against the live feed, which had 14 active disruptions at the time: an
occurrence whose stations were unaffected was left alone, the same occurrence
pointed at a disrupted Utrecht station was promoted and its `nextCheckAt` pulled
to now, and the third pass left it alone once it had been checked since
publication.

### The push path, and what is not yet proven about it

The monitor sends a **data-only** push the moment a wake time moves: no title, no
body, so nothing is displayed. A visible notification at 03:00 would wake the
person it is trying to let sleep longer. Expo's TTL is set to the wake time
itself, so a message that arrives after the alarm has already rung is dropped by
the delivery service rather than by the app.

The device applies it under the rule that keeps this safe: **later is applied,
earlier is refused unless the server marked it an emergency.** The comparison is
against what this phone actually holds, recorded after the OS confirms the alarm
rather than when it was asked, since a device that missed a message would
otherwise judge the next one against a time nothing is holding.

Delivery is best effort and nothing pretends otherwise. `pushedWakeAt` is written
only on a successful send, so a failed push is indistinguishable from one that
never happened and the next tick retries it; a push not acknowledged within ten
minutes is assumed lost and sent again. There is no queue and no delivery
receipt, because the phone is already holding an OS alarm at the anchor time and
the worst case is waking early.

**Verified so far:** Expo rejects a dead token with `DeviceNotRegistered` and the
row's push token is cleared, so a stale token stops costing a request per tick; a
device with no token is a recorded outcome rather than an exception; the retry
window suppresses a second push of the same time.

**Registration works, confirmed 2026-08-17 from the `devices` table.** Two
Android rows carry an `ExponentPushToken`, the older since 2026-08-13, both on
`0.1.0` and both seen the same afternoon. This paragraph previously said no
device had ever registered one, which was true when it was written and had
quietly stopped being true; a claim about production state is only worth what its
date is worth. The server therefore has somewhere to push, and the last unproven
step is delivery rather than registration.

**Not verified, and it needs the phone:**

- No push has been seen to arrive and move an alarm on a locked device. That is
  now testable with what is already installed: stage a simulation from the debug
  panel, run a tick, and watch the time change without touching the phone.
- The same phone appears twice, because clearing the app's data registers a new
  device rather than reclaiming the old one. The older row still holds a token
  and still owns its schedules, so its occurrences are still monitored and still
  pushed to. Expo answers `DeviceNotRegistered` for a token that install no
  longer holds and the row is cleared, which is the designed outcome, but a
  tidier answer is worth having before anyone else installs this.
- `expo-task-manager` was added for background delivery, which **desynchronises
  every installed build until it is rebuilt**. The harness banner names it.
- The exact shape Android hands the background task is documented loosely, so
  the payload reader tries the known shapes and validates the result rather than
  assuming one. The debug panel keeps the last ten handled pushes, because a
  background task's console output is visible to nobody.

Until a push is seen to move an alarm on a locked phone, the home screen keeps
saying the alarm does not update while you sleep. That copy changes when the
device proves it, not when the code is written.

### The tick runs from outside the process

`POST /api/v1/monitor/tick`, called every minute by the VPS's Ofelia scheduler,
which reads the job from labels on this app's own compose file. That is the
server's convention: app jobs deploy through the app's CI, never as host cron.
PLAN.md said `node-cron` in the API process; this replaces that, and no
dependency was added.

`job-exec` rather than a fresh container: the tick needs the database pool and
the NS response caches the running process already holds, and a new process each
minute would reconnect to an external MySQL across the internet to find, most
minutes, that nothing is due.

Three things the loop does that are easy to get wrong:

- **It re-plans rather than adding the delay to the stored time.** A delay that
  breaks a connection changes the whole journey, and arithmetic on the old one
  would not notice.
- **It re-reads the routine.** The stored breakdown would keep waking someone for
  a morning they have since edited.
- **It refuses to move an alarm the device did not ask it to.** All three
  disruption settings are opt in, so a device that never answered keeps its time.
  Moving somebody's alarm because nobody objected is the wrong way round.

Nothing here pushes yet. This pass recomputes and records; delivery is next, and
separating them means a bug in one cannot silently corrupt the other. Until the
push path exists, a moved time is picked up when the app next opens.

## M2.5: the app becomes usable

Decided 2026-08-14 after the first real morning. The alarm rang correctly; the
app around it could not show what was armed, which train it had chosen, or let a
schedule be changed. See the information architecture section in PLAN.md.

- [x] Tab shell: Today, Schedules, Settings
- [x] Schedules tab: list with each schedule's next armed time
- [x] Schedule editor: name, deadline, days and the morning routine, then a
      recalculate that shows the departures those edits produce and lets one be
      chosen before saving. Pause and delete live on the list
- [x] Changing where a schedule travels, its travel mode, and how the station is
      reached at either end
- [x] The editor lives at `/schedules/[id]/overview`, not `/schedule/[id]`. Route
      groups are invisible in URLs, so onboarding's schedule step already owned
      `/schedule`, and expo-router does not strip `/index` from a pushed href.
      Both surfaced only on the device, as an unmatched route. See CONVENTIONS.md
- [x] Arm every active schedule rather than only the first, and cancel OS alarms
      for occurrences that no longer exist
- [x] `GET /api/v1/occurrences` for this device's armed occurrences
- [x] Journey detail: leg-by-leg timeline with platforms and delays, the buffer
      breakdown that answers "why this time", and the `alarm_events` trail, which
      had existed in the database since M2 and had never been shown to anyone.
      Today is a summary again: wake time, leave-home time, which train, and a
      way in
- [x] Tapping a train leg lists the stations it calls at, the way the NS app
      does. `JourneyLeg.stops` is new: NS returns them per leg and nothing was
      reading them. Stations the train only passes through are dropped at the
      mapping layer, because a list naming a stop the train runs past is worse
      than a short one. About 1.8 KB per stored journey, measured
- [x] Simulated delay and cancellation, so the interesting path can be tested on
      demand rather than twice a month. `POST /occurrences/:id/simulate`, device
      authenticated and limited to that device's own morning, staged for the next
      check and consumed by it, expiring after an hour. Only the timetable is
      invented: the engine, the opt-in settings, the push and the phone's
      monotonic rule are all the real ones. Proved end to end against a live
      occurrence, which moved 07:10 to 07:30 and recorded
      `SIMULATED: A service is delayed, so the alarm moved to 07:30.`
- [~] Show disruption on screen. Done: the journey screen strikes the planned
      time through and prints the delayed one in red, a cancelled leg carries a
      pill, and the cancelled train is listed above the one that replaced it
      (`replacedJourney`, new column). The ring screen names the delay or
      cancellation whatever the disruption settings say, since those decide
      whether the alarm may move and were never meant to decide whether somebody
      is told their train is gone
- [x] The server pushes a disruption notice even when the alarm does not move,
      so the phone holds the news before the alarm rings rather than needing a
      request at 06:00. Deduplicated by state (`DELAY:12`, `CANCELLATION`), so a
      delay that persists is silent and one that grows pushes again
- [x] Cancellations re-plan. The monitor never did: a trip that could not be
      reconstructed produced a wake time computed from no journey at all, which
      is why a simulated cancellation showed a vanished train and no replacement
- [x] The emergency-earlier path, which PLAN.md has described since day one and
      nothing implemented. A cancellation that forces an earlier start now moves
      the alarm regardless of the opt-in switches, since not moving is a
      guaranteed failure rather than a risk
- [x] Which replacement is acceptable: a direction and a travel window per
      schedule, set on the travel screen. The rule lives in `@alarm/core` with
      eight tests, and the replacement path now asks the planner for late
      arrivals too, since a list that by construction contains only on-time
      departures can never satisfy "I would rather take a later train". Proven
      against live NS: preferring later moved 08:10 to 08:24, preferring earlier
      moved 08:24 to 08:10, and a 09:30 window left the alarm alone
- [x] Today says what happened: the delay or cancellation, the minutes gained
      rather than only a new time, and, when nothing moved, whether that was a
      switch being off or the journey's own spare time absorbing it. Measured
      against the anchor, which is the time the morning was armed with and never
      moves, so it is the honest baseline for "compared to what you expected"
- [x] Reachable from the debug panel, which is how it is meant to be used on a
      phone: it targets the soonest armed morning, shows what is staged, and says
      that the next check applies it

## M3: car

- [x] `TomTomProvider`: `arriveAt`, through `CarJourneyService`, which expresses
      a drive as a one-leg `Journey` so the engine cannot tell the modes apart
- [x] Predictive → live traffic switch inside the departure window. TomTom
      answers any *future* departure with historic and predictive data, and live
      conditions only for a departure of now, so an alarm armed at 22:00 is
      running on what that road usually does and would never learn about the
      lorry that jackknifed at 06:20. The forecast is planned first, because it
      is the only way to learn when departure actually is; if that lands inside
      the window the route is asked again as a departure of now and the live
      duration wins. Two TomTom calls, only ever in the last hour before leaving
- [x] The live request is deliberately sent with **no** `departAt` at all. A
      literal timestamp of now is a future departure to TomTom and silently
      falls back to predictive data, which would look identical in the response
      and be wrong in exactly the case the switch exists for
- [x] Departure stays where the plan put it and only the duration is taken from
      the live answer. Adopting the live route's own departure would move the
      whole morning by however long the request happened to take
- [x] A failed or empty live request keeps the forecast. Worse than live
      conditions, far better than nothing, and it keeps the alarm working through
      a TomTom outage
- [x] Continuous risk buffer, `max(5m, 0.15 x travelTime)`, relaxed by a quarter
      once inside the same window. The engine and the provider now agree about
      when the estimate stops being a forecast, which they have to: relaxing the
      padding while still planning on historic data would be the one combination
      that loses a morning
- [x] Nine tests, with TomTom stubbed, since "an hour before departure" and "a
      provider outage" cannot be arranged on demand against a live API

### Two things a cleared cache found

Both fixed 2026-08-17, both invisible with an app that had already registered.

- **Onboarding never appeared on a fresh install.** Screens fetch on mount and
  registration was racing them, so the first requests went out unauthenticated
  and Today showed a 401 banner where the setup prompt belongs. Registration
  moved into the request layer, so the launch order stops mattering. See
  CONVENTIONS.md.
- **Settings was a heading with nothing under it.** The disruption switches are
  chosen by how the user's schedules travel, and a device with no schedules has
  none to show. It now says so.

### Deleting a device used to be impossible

2026-08-17. A device owns its places, routines and schedules, and all three
cascade from `devices`, but `schedules` pointed at places and routines with
`RESTRICT`. So deleting a device asked MySQL to remove a place while a schedule
still referenced it, and the statement failed:

```
Cannot delete or update a parent row: a foreign key constraint fails
(`schedules`, CONSTRAINT `schedules_destination_place_id_foreign`)
```

No order of operations fixes that, since MySQL does not promise to cascade the
schedules before it tries the places. The three keys are `CASCADE` now.

**The guard moved rather than disappeared.** `RESTRICT` was there so that
deleting a place a schedule still needs would fail loudly instead of silently
breaking tomorrow's alarm. `PlaceService.remove` already refused first and
returned the names of the schedules in the way, which is a sentence rather than a
driver error, and that check is now the only guard. It has to stay.

Verified against a real MySQL, not just read off the migration: the constraints
report `CASCADE` on all ten foreign keys, and deleting the busiest device removes
its 2 places, 1 routine, 1 step, 1 schedule and 1 occurrence in one statement.
`tools/fkcheck.ts` runs that inside a transaction it always rolls back, so the
check can be repeated without destroying anything.

### A third, from the first preview build on a phone

2026-08-17. The app showed "could not reach the server" against an API that was
demonstrably up: healthy from three networks, valid certificate, correct address
in the build's own diagnostics. Clearing the app's data fixed it, and the cause
was never proven. What the hunt did prove is that the app cannot report this
class of failure honestly, which is why it took a morning:

- **Every unrecognised error was reported as a network failure.** The fallback in
  `ApiRequestError.from` turned anything that was not an `AxiosError` into
  `NETWORK_UNREACHABLE`, so a bug inside the app told the user to check their
  wifi and sent the search to the router, the DNS and the certificate chain.
  Unclassified failures now say they are unclassified.
- **Nothing ever recovered from a rejected token.** `clearToken()` existed with
  no callers, and the copy on screen said "it will register again" while nothing
  did. A phone that ran a development build against the laptop keeps that token
  when a preview build replaces it, since the package id is the same and secure
  storage survives the install, and the production API has never heard of it. The
  only cure was clearing app data by hand. A 401 now discards that token,
  registers again and retries once, comparing before it clears so a burst of
  simultaneous 401s cannot each delete the replacement the last one just wrote.

### The ring screen keeps a note per morning, not one note

Checked on 2026-08-17, because "does the alarm actually say the train is
cancelled" is the question the whole disruption path exists to answer.

It does, and it does not need the network to: the note is written by all three
things that learn anything, the overnight push, the Today screen and the ring
screen itself, and read from the device before any request is made. It is shown
whatever the disruption settings say, since those decide whether the alarm may
move and were never meant to decide whether somebody is told.

The check found one real hole. The note was a **single** stored entry, and every
active schedule arms an occurrence of its own, so two armed mornings shared one
slot. A cancellation pushed for Thursday was erased the moment Today refreshed
and found Wednesday running normally, because clearing was unconditional and
keyed on nothing. Thursday's alarm then rang with an empty screen, which is the
exact failure the note exists to prevent. It is now a map keyed by occurrence,
capped at five, and clearing one morning cannot touch another. The old shape is
still read, so a phone that updates overnight keeps the note it already had.

**Still true until a push token registers:** with no push, the only writers left
are the app being opened and the ring screen's own request at 06:00. A
cancellation that happens after the last time the app was opened is therefore
only shown if the network answers while the alarm is ringing.

### Three things simulating a disruption on a phone found

- **Arming pushed a staged simulation out of reach.** Staging makes an occurrence
  due now; arming recomputes the cadence, which for a morning still beyond the
  eight hour window means "look again in seven hours". Arming now leaves a staged
  simulation due immediately.
- **An occurrence checked too early was never checked again.** The monitor had
  its own copy of the next-check calculation without the arming-window fallback,
  so anything examined more than eight hours out was stored with no next check at
  all. One calculation now, in `OccurrenceService`.
- **Arming erased an applied simulation seconds after the tick produced it**, by
  re-planning against live data where nothing is actually delayed. A simulation
  now stays on the row until it expires, marked applied rather than deleted, and
  arming leaves the plan alone while it is in force.

Plus a timezone bug behind all of it: `created_at` defaulted to the database
server's `CURRENT_TIMESTAMP`, which is local, while everything else is UTC. See
CONVENTIONS.md.

## M2.6: the alarm answers to its owner, 2026-08-20

Four related pieces, all circling one gap: the app decided when to wake you and
you had almost no way to overrule it.

### The alarm could get stuck early, and now returns to its anchor

Every comparison in `MonitorService.check` was against `held`, wherever the alarm
is *now*. The emergency-earlier path overrides every opt-in to drag somebody
earlier, and nothing could move them back: returning to 07:43 from 07:29 read as a
*later* move and was refused by the very setting that had just been overridden.
With the opt-ins off, which is the default, that alarm stayed fourteen minutes
early every morning until the row was re-armed by hand.

**The rule: the alarm may always move back towards the anchor, never past it.**
The opt-in was never a promise about `currentWakeAt`; it is a promise about the
anchor, and anything at or below the anchor is ground its owner accepted when the
morning was armed.

Clamped rather than gated. A `target <= anchor` test is brittle in the common
case: the anchor is a pessimistic estimate, so a recompute landing a minute past
it is ordinary, and a gate would leave the alarm stuck over that minute. Clamping
to `min(target, anchor)` reproduces the counterfactual, the time they would have
had if the cancellation had never happened.

The property that made it safe to add: in the steady state `held` **is** the
anchor, so the clamp equals `held` and nothing moves. The branch is unreachable
unless the server has itself pulled the alarm below its anchor, so it cannot
change any behaviour that was already right. `RETURNED_TO_ANCHOR` names it in the
trail rather than borrowing `DELAY_RESOLVED`, which is about the timetable.

### A declined move can be applied by hand

With the opt-ins off, a delay that would buy twelve minutes in bed was noticed,
explained on screen, and then deliberately not acted on. `POST
/occurrences/:id/apply-plan` is how its owner says go on: it writes the stored
plan, which costs no provider call because the last check already computed it.

Both directions, because it is an explicit request, the same position the home
screen's refresh already took. The monotonic rule guards against silent moves,
not against people.

### Schedules became alarms

The Schedules tab listed the things that *produce* alarms, so "what is set for
tomorrow" was assembled by the reader out of a schedule, whether it was active,
and whichever morning it had armed. It is one list of times now, with hand-set
one-off alarms in it.

- **The switch is the standing alarm**, on or off. Skipping one morning is a
  separate control, because it expires by itself and no switch can say that, and
  because a switch meaning "off for good" on one row and "off for tomorrow" on the
  next is one nobody can predict.
- `OccurrenceState.SKIPPED` already existed, unused, commented "User skipped this
  day". The trap was that the app re-arms every active schedule on focus, and
  `arm` set `state = ARMED` on whatever row it found, so opening the app would
  have undone the skip. The guard runs **before** planning, using
  `nextOccurrenceDate`, so a skipped morning also costs no NS request.
- **One-off alarms are stored on the device only.** They have no journey, no
  monitor and no push, so the server would hold a row it could do nothing with,
  and it would buy no durability either: the device token lives in SecureStore,
  which Android clears on uninstall.

### Reminder alarms, which is what this app has instead of snooze

Snooze is dishonest on a journey-derived alarm: the wake time is already the
latest that still gets you there, so every snoozed minute comes out of the safety
margin. Reminders invert it. The rings are chosen in advance, the **last** one is
the real wake time, and the earlier ones are pulled back before it, so nothing
touches the margin and the extra time is paid for by getting up sooner.

Derived on the device from the wake time it already has. Nothing on the server
reads the two new columns beyond storing them, and `reminders` is deliberately
absent from `affectsPlanning`.

The lock defaults to every ring, with `appliesTo: 'LAST'` for anyone who finds
three sums at 07:35 more punishment than help.

**A schedule's reminders are their own section**, not part of "your morning". The
reason is the data model rather than taste: a routine belongs to the device and
more than one schedule can share it, which is why deleting one reports the
schedules standing in the way. Reminders belong to a single schedule, so a
control for them on the routine screen would change one schedule while everything
around it changed several, with nothing on screen saying so. It is also a
different kind of question: the deadline, the journey and the routine are stages
of the calculation that produces a wake time, and this is what happens when that
time arrives.

Onboarding asks too, on the last step, for a different reason than everything
else on that page. The disruption switches and the replacement preference have no
safe default: somebody never asked gets behaviour they did not choose, which is
how a 06:50 replaced a 07:52 for a user who had never seen the setting. One ring
is an ordinary alarm, so reminders are asked purely so the feature is discovered
rather than left four taps inside an editor nobody has opened. That step is now
called "your alarm" rather than "when things go wrong", since it no longer only
covers things going wrong.

### The setup flow can be looked at without wiping the app

Onboarding was the hardest screen set here to inspect deliberately: it runs once,
and the only way back was to clear storage, which costs the schedules, places and
routine along with it. So the flow nobody sees twice was also the flow nobody
could check, which is how the replacement question went missing from it for as
long as it did.

The debug panel now walks it as a **rehearsal**. The four screens before the end
were always harmless, since they only edit a draft that lives as long as the
provider does; `commit` is the single step that creates anything, so it is the
only one that knows. It returns null rather than an invented schedule, because
there is no schedule and the type should say so.

The flag is module scope and consumed once when the provider mounts, the same
shape `useNextAlarm` uses for a forced refresh. A route param would have had to
survive four pushes, which means every future step remembering to pass it along,
and the one that forgot would quietly start saving. It is in memory only: a
rehearsal that outlived the app being killed would be a setup flow that silently
saves nothing.

Every screen carries a banner saying so, for the reason this project keeps
repeating: a test that looks exactly like the real thing ends with somebody
pressing the last button, watching it succeed, and finding no alarm set. The real
flow is still where it was, behind "add a schedule" on the alarms tab.

### The Today banner can be previewed too, and it found two bugs

The ring screen had previews; the banner it pairs with did not, so the sentence
the whole product exists for was still only readable when a train was actually
late. Five states now, and the two worth having are the declined ones, which are
the only states that offer the move button.

The banner no longer calls the API itself. It takes the action as a prop, so
Today hands it the endpoint plus a re-arm and the preview hands it something that
reports. A component that knows what to offer and not how to do it is what made
it previewable at all.

Two real bugs fell straight out of looking at it:

- **`NO_REPLACEMENT` claimed the buffers had absorbed it.** With the cancellation
  opt-in on, that state fell through to "your journey had enough spare time in
  it", for a cancelled train with nothing left to take. It also counted as a
  declined move, so it offered a button to apply a plan that does not exist and
  blamed a switch for an outcome it had no part in.
- **That state is unreachable from Today at all.** `readDisruption` derives from
  the occurrence, which records "cancelled, no replacement" and "cancelled, not
  allowed to move" identically, so it can never return `NO_REPLACEMENT`. Only the
  push carries the distinction, which means only the ring screen can show it.
  Worth knowing, because `useNextAlarm` writes `readDisruption`'s answer over the
  remembered note on every refresh, so opening the app downgrades a pushed
  `NO_REPLACEMENT` to a plain cancellation before the alarm ever rings. **Not
  fixed.** The honest fix is either a field on the occurrence saying no
  replacement was acceptable, or a rule that a weaker reading never overwrites a
  stronger remembered one.

### Two bugs found while building it

- **Every schedule edit was discarding the armed morning.** `.partial()` makes a
  key optional but does **not** stop a `.default()` inside it from firing, so
  every update arrived carrying `originAccess`, `destinationAccess` and
  `journeyOffset` whether or not anybody sent them. All three are on the planning
  list, so renaming a schedule threw away its occurrence and spent an NS request
  rebuilding an identical plan. The list exists precisely to prevent that, and its
  own comment said so. Defaults are right for creation, where a field is genuinely
  absent; on an update an absent key means "leave it alone", which is not a value.
- **Reminder ids keyed on the wrong moment.** Identifying each ring by the day's
  wake time left every id unchanged when the interval changed, so the
  reconciliation saw them as already held and the OS kept the old times for ever.
  Each ring carries its own moment now.

### Not verified on hardware

Everything here passes locally: 170 API tests, 144 app tests, 76 engine tests,
types and lint clean, with the anchor clamp, the skip guard, the schedule-edit
scope and the reminder ids each mutation-tested. **None of it has rung on a
phone.** Reminders firing in sequence on a locked device, a skipped morning
staying silent, and a one-off alarm surviving a reboot all need a `preview` build.

## M2.7: a morning that never ended, 2026-09-07

The alarm rang. Today then said *"The alarm is not set. The time above was worked
out, but this device could not arm an alarm for it."* Wrong twice, and the bug
behind it was the worst kind this app can have.

**Nothing ever marked a morning as rung.** `FIRED` and `DISMISSED` sat in the enum
unused; dismissing only stopped the native sound. So the server kept the morning
`ARMED` with a wake time in the past. Opening Today then read that stale row first,
saw a non-empty list and never planned the next morning, tried to arm the stale one,
was refused by Android for a time in the past, swallowed the throw as a plain
`false`, and blamed the device. **After the first ring, no further alarm was ever
armed by opening the app.** Three confirmations: the code, `dumpsys alarm` showing
the OS holding nothing, and a production export with an `ARMED` row dated 20 August.

Three layers, because the tick has been down before and a phone is often offline at
06:00:

- The tick retires `ARMED` and `SKIPPED` rows whose wake time has passed, to
  `FIRED`, before it claims anything. `FIRED` means the moment came, not that a
  phone was heard.
- The reads exclude passed mornings on their own, so a stale row cannot reach the
  phone even when no tick is running.
- The phone drops passed mornings **before** deciding whether to arm the schedules,
  and reports the final ring's dismissal to the server for the trail.

And the banner now says which of three failures it saw. `PAST` should be
unreachable; that is exactly why it keeps its own sentence.

**Also:** a one-off alarm rang every day. "No days" meant "the next occurrence of
this time", so after it rang the sync armed it again for tomorrow. A one-off is now
pinned to a date when saved and switches itself off once that date has passed. The
request to "turn it off the following day" was a bug report.

**Also:** the test factory's hardcoded `date: '2026-08-20'` was tomorrow when
written and eighteen days old when three unrelated tests failed on it. Computed from
the wake time now.

**Also:** a production export was sitting in `apps/api/` un-ignored, with device
tokens in it, in a public repository. `apps/api/*.sql` is ignored now.

**Also:** Settings gained a support row that opens the Buy Me a Coffee page. A link
and nothing more: the app is free and has no ads, and this is the only way the
server gets paid for. "I already donated" will be taken on trust until Stripe.

## What an API review found, 2026-08-19

Nine findings, all fixed. Two of them were silent: the code reported success and
the user heard nothing.

### `refresh` answered null for three different situations

The worst of them, and invisible because no test drove the monitor's `check`
end to end. `TransportProvider.refresh` returned `Journey | null`, and null meant
both "this trip no longer exists" and "I have no way to re-fetch one trip, plan
it again". Rail means the first. The car provider only ever meant the second, and
a fixed travel time has no journey to refresh at all.

The monitor believed the first reading in every case, so:

- **every car and fixed-travel morning was announced to its owner as a cancelled
  service** on the first check of the night, on a commute with no service in it;
- the re-plan that followed went through `chooseReplacement`, which refuses a
  candidate departing at the same moment as the one it replaces. A drive whose
  forecast had not moved produced no replacement, took the `OUTSIDE_WINDOW`
  branch, and returned **without recomputing the wake time at all**. A car alarm
  could stop following traffic, which is the only thing car mode is for.

`refresh` now answers `CURRENT`, `GONE` or `REPLAN`, the monitor resolves
`REPLAN` into a fresh journey before anything reasons about it, and `gone` is
passed explicitly rather than inferred from a null. `tests/monitorCheck.test.ts`
drives a full pass per mode, which is the coverage whose absence let this sit.

### The one notice that must never be silent, was

`notifyNoReplacement` sends `kind: 'NO_REPLACEMENT'`: the train is cancelled,
nothing runs inside the hours its owner said they would travel, the alarm is
deliberately staying put. The server calls this the case where silence is the
only wrong answer.

The app's `isDisruptionNotice` guard accepted `DELAY` and `CANCELLATION` only, so
every one of these was discarded on arrival. The server then wrote
`noticeKey = 'NO_REPLACEMENT'` and never sent it again. Nothing on either side
logged a thing. The guard now checks against the full union in `@alarm/types`,
with a `satisfies` so adding a kind there fails to compile here.

### The health check could not see a dead database

It read `AppDataSource.isInitialized`, which is set once at startup and stays
true however dead the connection becomes. The one state the endpoint exists to
report was the one state it could not. It runs a bounded `SELECT 1` now.

### Registration was the way in to the NS budget

Autosuggest sits behind `deviceAuth` because it spends from a ceiling of 300
requests per 5 minutes shared by every user. Registration is unauthenticated by
necessity, was unlimited, and hands out a device token, so that protection cost
one request to bypass. There is now a small in-memory limiter: 20 registrations
an hour per address, and 60 provider-spending requests per 5 minutes per device
across autosuggest, plan preview, plan options, schedule plan and arming.

In memory like `ProviderUsage`, and for the same reason: a second instance would
count separately, and a counter in MySQL would spend a write per request to
measure requests. NS's own 429 remains the number that binds.

### An impossible row took a claim slot every five minutes

`check` returned early for an occurrence armed with no plan, after `claim` had
already pushed its `nextCheckAt` five minutes out on a lease. So it came back due
five minutes later, and again, until its morning passed. Both dead-end branches
now cancel the row and clear `nextCheckAt`.

### Everything else

- **No graceful shutdown.** Node is PID 1 in the container and gets no default
  signal handling, so `docker stop` waited out its grace period and `SIGKILL`ed,
  possibly mid-pass with a lease written and an occurrence half updated. There is
  a `SIGTERM` handler now: stop accepting, drain for 20s, close the pool. The
  compose file adds `init: true` and a 30s `stop_grace_period` so the clean path
  finishes first.
- **Routine steps were replaced outside a transaction.** The delete has to
  precede the insert, and a failure in between left a routine with no steps,
  which makes every wake time computed from it as early as a morning with nothing
  in it. One transaction now.
- **`discardUpcoming` compared against today in the server's zone**, not the
  schedule's. Near midnight those disagree, and the failure is silent in both
  directions. `armedWithSimulation` had no date floor either, so a stale armed
  row from last week could shadow the morning being armed.
- **Smaller:** `checkReferences` did up to three sequential lookups, now one
  `In()` and a `Promise.all`. A bad `PORT` became `NaN` and bound a random port,
  now refused at startup. `lastSeenAt` was written on every authenticated request,
  now at most once a minute per device. The `!worthMoving` branch wrote the same
  row three times to record one decision, now once. `x-powered-by` is off and two
  headers are set.

### Copy stopped being written on the server

`AlarmEventDto.message` and `WakeChangedPush.message` carried finished English
sentences, rendered by the API and displayed verbatim: as the notification body
that wakes somebody at 03:00, and as the timeline in the journey screen. They
were the only user-facing strings in the product that ignored the language their
reader had chosen, and they could not be translated on arrival because by then
they were prose with a time baked into them.

Both now carry `reason` and `simulated`, and `wakeChangeCopy.ts` writes the
sentence from the app's own translations. One function serves the push and the
timeline, because a notification and its matching entry wording the same event
differently is how a screen stops being believed. `SIMULATED: ` stopped being a
prefix the phone matched with `startsWith` and became a column; the migration
backfills it from the prefix.

The event row keeps its English sentence for whoever is reading the table trying
to explain a wake time. It is no longer part of the DTO.

The API's own error strings turned out not to be user-facing at all: the app maps
`ApiRequestError.code` through `api.error.*` and never shows the server's
message. The exception was the delete conflict, whose sentence carried the names
of the schedules in the way. That is `RESOURCE_IN_USE` now with the names in
`details.blockedBy`, so the app can say which two things to change first, in
Dutch.

### What a second pass over that diff found

Nine more, all fixed. Three were regressions the first pass introduced, which is
the useful lesson: naming a thing honestly changes which branch it takes, and the
branch it now takes has to be checked too.

- **Car journeys reached the delay branch for the first time**, and it had
  nowhere to get a service name from, so it borrowed the leg's hardcoded
  `fromName` and told people who drive to work that "Origin is 12 minutes late".
  A car leg is skipped now: its `delaySeconds` is congestion against free flow,
  which is the ordinary state of a road at 07:30 and already priced into the
  plan. What a driver needs is the wake change, which is worded for a road.
- **Fixed-travel mornings moved onto the wrong opt-in, silently.** Reporting them
  as `ROUTE_CHANGED` instead of a cancellation was right, and it cost them
  `emergencyEarlier`: an alarm that had worked out it should ring sooner was
  refused and said nothing. `ROUTE_CHANGED` is exempt from the opt-ins now, and
  may move earlier. The settings govern whether a *disruption* may move an alarm,
  and this mode has none.
- **`TRUST_PROXY_HOPS` used a bare `Number()`**, in the same file as the `port()`
  validator written to prevent exactly that. A typo gives `NaN`, Express compares
  `i < NaN`, nothing is trusted, and every caller shares one bucket keyed on
  nginx. Both settings go through one `integer()` now.
- **`.env.example` shipped `TRUST_PROXY_HOPS=0`** two lines below a comment
  saying production defaults to 1. Copying the file, which is the documented
  procedure, would have made the registration limit deployment-wide. Commented
  out now, so copying leaves the default alone.
- **`satisfies readonly Kind[]` gave no exhaustiveness**, only element-type
  checking, so a fourth disruption kind would compile and be silently dropped:
  the `NO_REPLACEMENT` bug again, one release later. It is a `Record<Kind, true>`
  now, which has to name them all.
- **The wake-change guard was strict in the other direction.** It required
  `message` until the server stopped sending one; requiring what replaced it
  fails the same way next time. It asks for the id and the time now, and the
  consumers default the rest. This guard is the last place a push can be lost
  with nothing anywhere saying so, so it errs toward acting.
- **`RESOURCE_IN_USE` interpolated `{{blockedBy}}`** and no caller passed it, so
  i18next would have rendered the placeholder. There is a `_named` variant used
  only when the names arrive, and `apiErrorMessage` refuses any copy still
  carrying braces.
- **Disruption notices deduplicated on the exact minute**, which deduplicates
  nothing: a reported delay drifts a minute either way and the monitor looks
  every three. Banded to five minutes.
- **`GET /api/v1/ip` is behind `IP_DIAGNOSTIC`**, off by default. "Temporary"
  written in a comment is not a mechanism.
- **The rate limiter swept every window on every request**, so the cost of an
  unauthenticated route grew with the number of callers seen inside it, and
  registration holds an entry for a full hour. The sweep runs past a threshold
  and then not again until the map has doubled, which makes it amortised
  constant and bounds the map at roughly twice what is live. Insurance rather
  than a fix: at this scale it was microseconds.

Noted and **not** fixed, because it predates all of this: `applyWakeChange`
stores its disruption note with `minutes: 0` hardcoded, so the ring screen reads
"Your train is 0 minutes late" after any non-cancellation wake push.

### Ship the app before the API, not after

Dropping `message` from `WakeChangedPush` is the one change here with an ordering
hazard, and the relaxed guard does not remove it: a build running the old
JavaScript still demands the field, so it would reject every new push, never
acknowledge, and let its alarm stop moving. The relaxed guard protects the *next*
payload change, not this one.

The order fixes it. The new guard asks only for the occurrence and the time, so
it reads the **current** server's payload perfectly well: `message` is simply
ignored and `simulated` defaults to false. That makes the app update backward
compatible, and publishing it first leaves no window at all.

1. `npx eas update --branch preview --environment preview`. The locally built
   APK carries `expo-channel-name: preview` and `runtimeVersion` follows
   `appVersion`, so it is reachable as long as `version` in `app.json` still
   matches the installed build.
2. **Open the app twice.** `EXPO_UPDATES_LAUNCH_WAIT_MS` is 0, so the first
   launch downloads the bundle in the background and the second runs it.
   Overnight pushes are handled by a headless task using whatever bundle is
   current, so an unopened app is still on the old one.
3. Deploy the API.

Doing it the other way round costs however long it takes to remember to open the
app, during which alarms ring at their anchor time and stop tracking. Nothing is
late, but nothing moves either.

### `TRUST_PROXY_HOPS` is measured, not argued about

`addressOf` keys the rate limiters on `req.ip`, which is the real caller only
when `trust proxy` names the exact number of proxies in front. The number was a
guess: one nginx is the documented topology, but a guess in the trusting
direction means a caller picks their own rate-limit key by sending a header, and
a guess in the other means everybody behind the proxy shares one bucket.

`GET /api/v1/ip` answers it instead. It returns the socket address, the forwarded
chain split and indexed from both ends, and a `candidates` table saying what
`req.ip` would be at every possible setting, plus plain sentences about what that
implies. Unauthenticated, because the caller that matters is a phone on mobile
data; limited on the socket address, which is the one part of a request nobody
can choose; credentials stripped from the echoed headers.

Both settings are repository **variables**, not secrets, so neither needs a code
change to move. CI renders them into `.env` through `.env.dist`, and an unset
variable substitutes to an empty string, which the API reads as unset: empty
means off for the flag and the production default of 1 for the hops. A value that
is not a number refuses to start rather than becoming `NaN` and quietly trusting
nothing.

**Measured against the real deployment on 2026-08-19. The answer is one, and
the variable stays unset.** The public address below is a documentation example
standing in for the real one.

```
socket            ::ffff:172.18.0.2   private, Docker network: this is nginx
X-Forwarded-For   203.0.113.7         one entry
hops 1            203.0.113.7         public, and what resolved
envValue          ""                  unset, so the production default applied
```

Then the check that actually settles it, sending `X-Forwarded-For: test`:

```
arrived as   "test, 203.0.113.7"      nginx appended the peer it saw
resolvedIp   203.0.113.7              unchanged
candidates   [nginx, 203.0.113.7, test]
```

nginx uses `$proxy_add_x_forwarded_for`, so a caller's value lands on the left of
the chain where nothing reads it. One appending proxy means one hop, and the
production default of 1 is both correct and not spoofable, so `TRUST_PROXY_HOPS`
is deliberately left unconfigured rather than restating a value the code already
holds. `IP_DIAGNOSTIC` goes back to `false`.

That run also found the diagnostic contradicting itself. `isPrivate('test')` is
false, because it is not a private address, it is not an address at all, and the
prose counted it as a second public entry and announced that the count "cannot be
settled from this response alone" in exactly the response that settled it.
Candidates carry `valid` now, the ambiguity warning counts only real addresses,
and an entry that is not an address produces the finding that matters directly:
infrastructure appends addresses, so a caller wrote that one, and whether it is
what resolved is the whole answer in a single call.

## Agreed, not yet scheduled

### Bus legs, found by a second household member on 2026-09-09

A trip to an address in a town without a railway station. NS's own planner says
Intercity to the nearest city, then a regional bus. This app planned the train to
that city and a walk, because journeys are composed from NS station-to-station
trips plus a TomTom access leg to the nearest served station, and the town has
none. Verified against the live providers: access leg from the nearest station 100
minutes on foot or 31 by bike, and the alarm set for it without a word about the
bus.

The premise in PLAN.md that "NS already fronts 9292 data for bus, no 9292
contract needed" was true only for door-to-door planning by coordinates, which
this subscription refuses: `API_KEY_NOT_ALLOWED_TO_PLAN_DOOR_TO_DOOR`, re-tried
the same day. Door-to-door is a permission on the Reisinformatie API, not a
product in the portal.

- [ ] **Plan A.** Asked NS API support on 2026-09-09 to enable deur-tot-deur
      reisadvies on the Ns-App subscription. If granted: plan by coordinates,
      keep everything else. `LegType.BUS`, the refresh by `ctxRecon` and the
      monitor already handle it.
- [ ] **Plan B, if NS says no.** 9292 Reisadvies API. 2026 price list: EUR 501.50
      a year including 6,000 requests, EUR 0.035 per extra request, EUR 511.50
      once per token, a hard cap of 10,000 requests an hour, realtime as a free
      opt-in, one month on a test token before production. Use it for the
      itinerary only, one call per morning planned plus re-plans, and keep the
      34 near checks per morning on NS `ctxRecon`, which is free. Routing every
      check through 9292 would cost about EUR 1,300 a year for three users; the
      itinerary alone stays inside the 6,000. Any paid provider gets a code-side
      daily budget that refuses and alerts, beside the `ProviderUsage` counter,
      rather than a cap somebody hopes a dashboard offers.
- [ ] **Either way, first: refuse honestly.** Cap the composed access leg (about
      30 minutes walking, 45 cycling) and fail the plan with a sentence that says
      the destination is too far from a served station and that the bus cannot
      be planned yet, offering the fixed travel time as the way out. Today the
      100 minute walk is scheduled as readily as a 7 minute one.

### Offline reads and the M1 mirror

Both decided 2026-08-16, both written up in PLAN.md.

- [x] Cache every API read so the app stays readable when the backend does not
      answer, with cached answers labelled and dated. Lives inside `Axios.get`,
      the single place every read passes through, so no screen changed and none
      can forget it. Served only for a genuine outage: a 404, a 401 and a 400 are
      answers rather than failures and are never papered over, and a rejected
      token empties the cache because every body in it belonged to the device
      that was just refused. Writes are refused rather than queued, with their
      own `OFFLINE_WRITE` code and sentence, since a queued edit to an alarm
      lands while its owner is asleep
- [x] `useApiQuery` puts the cached copy on screen first and corrects it when the
      server answers, rather than waiting. Schedules uses it, which also stopped
      the list blanking every time somebody returns from the editor
- [x] Today too, under the rule that separates it from every other screen:
      **render the cached morning, act only on live data.** `useNextAlarm` does
      not just read, it arms alarms and cancels orphans, and doing that from a
      stored list would re-arm a schedule deleted since or cancel an alarm the OS
      rightly holds because yesterday's list did not mention it. So the read that
      feeds arming passes `{ live: true }` and fails rather than falling back,
      while the preview comes from a direct peek and touches nothing. Whether it
      is armed is read from the OS, a local question with a local answer, so a
      cached morning does not claim to be unarmed
- [x] Forty mobile tests now: the cache, the disruption note, the time helpers
      and the error mapping. Writing them found a real bug on the first run.
      Delay minutes were **rounded**, so a 31 second wobble read as "1 minute
      late" and, at 05:00, was a push that woke a radio to report nothing. The
      app and the server shared the logic exactly, which is the property that
      matters, so both floor now and both still agree
- [x] `apps/mobile` has tests. Ten of them, on the cache, and they exist because
      that feature produced three bugs in an afternoon that both the type checker
      and the linter passed. Mutation tested: making `peekCache` mark the app
      stale, and making a rewritten key keep its old position in the eviction
      queue, each fails exactly the test written for it
- [ ] The M1 offline mirror still wants doing, and should reuse this store rather
      than start a second one. What is missing is recomputing a wake time on the
      device from cached schedules and routines, which is what would let the app
      arm a morning with no backend at all
- [x] Alarm sound in settings, the system ringtone picker half. Every piece
      already existed and nothing joined them up: the picker worked,
      `AlarmRequest.soundUri` was in the interface, the Android scheduler
      forwarded it and `AlarmService` played it, but nobody stored a choice and
      nothing passed one, so every alarm rang on the system default. The URI is
      **carried with each alarm** rather than looked up when it fires, because
      after a reboot the boot receiver re-arms from native storage with no
      JavaScript running. Both arming paths set it, including the overnight push,
      so an alarm moved while somebody sleeps does not lose their tone. Previews
      play on the alarm stream at alarm volume, which is the only honest answer
      to "will this wake me"
- [~] Alarm sound: a file the user owns. **Written, and unusable until a
      build.** `expo-document-picker` and `expo-file-system` were added on
      2026-08-17 while the EAS allowance is spent, so this works on the next
      build and reports itself as needing one until then. Both are loaded
      optionally and the rebuild banner names them, so the current binary shows a
      sentence rather than crashing
- [x] The file is **copied** into app storage rather than referenced, which is
      the entire reason this needed a native dependency at all. A document
      picker's URI is a temporary grant that does not survive a reboot, and the
      alarm is played hours later by a native service with no JavaScript, no
      picker and no way to ask again: a referenced file is a tone that works when
      it is tested in the evening and is silent at 06:00. One fixed filename, so
      choosing a second tone replaces the first instead of accumulating every
      audio file somebody ever auditioned
- [x] Theme choice in settings: system, light or dark, with system staying the
      default. The context stores the preference rather than the resolved colour,
      because resolving `system` at the moment it is picked would freeze the app
      at whatever the phone was doing that evening. Applied before the first
      paint by holding the native splash until the stored value is read, so a
      light-phone user who chose dark no longer gets a white flash on every
      launch. The ring screen deliberately does not follow it: it is pinned dark
      with every text colour stated, which is the right answer for 06:00
- [x] A third palette: NS house style. Yellow fills the tab bar, the headers,
      the selected rows and the input surfaces, and never draws text: it is 1.5:1
      as a foreground on white and 7.8:1 as a surface under NS blue. The first
      attempt used it only as a pale tint behind a chosen row and the result
      looked plain blue, which is the lesson: a house style lives on the large
      surfaces. Contrast was measured rather than eyeballed, and caught two
      failures that looked fine, the shared amber at 2.69:1 and the shared red at
      4.23:1 on this palette's warm banner surface; both are darker here and
      every pair now passes AA. Adding it turned the theme types into keys of the `Colors`
      map, so a fourth is an entry there plus a label, and React Navigation's own
      theme is now derived rather than picked from its two stock ones. `danger`
      and `warning` keep their meanings in every palette
- [x] **Ask for the alarm's permissions outside the debug panel.** Was the
      largest hole in the app: `requestPermissions()` was called from exactly one
      place, behind ten taps on the version and a password, so a normal install
      could arm a morning the OS would never ring while the home screen told its
      owner to "check permissions in the debug panel". Now a final onboarding
      step, after the schedule is saved, which is the moment the request explains
      itself. `useAlarmPermissions` re-reads on every foreground, because two of
      the four are granted on a system screen that returns no result and all four
      can be revoked at any time. A refusal is a permanent honest banner on
      Today with the fix attached, never a nag, and required (notifications,
      exact alarms) is kept separate from recommended (full-screen intent,
      battery), since one means the alarm is broken and the other means it is
      imperfect. No native code: every call already existed
- [x] Optional lock on stopping the alarm: a sum at three difficulties, or a
      six character code copied off the screen. Off by default. A PIN was
      considered and dropped: it is memorised, so it is friction without any
      waking. **No escape hatch on the screen, and none is needed**, which was
      the design question that decided the shape of this. The notification's
      Dismiss action is native, stays unlocked, and is the way out if this screen
      never appears, so the settings copy says outright that the lock guards the
      alarm screen rather than pretending to be a cage. A wrong answer costs
      nothing but time: no lockouts, no penalties, no harder sum next go, since
      the alarm is still ringing and that is the entire pressure. Snooze does not
      come into it, being switched off in `APP_CONSTANTS`. Thirteen tests,
      including one that checks 600 generated sums each equal their own stated
      answer, because a puzzle with a wrong answer is an alarm nobody can stop
- [x] The alarm screen says something different depending on whether moving the
      alarm for a cancellation is switched on. Off: the train is gone and the
      wake time has not changed, which is all there is to say. On: the same news
      plus the train to take instead, with its time and the station it leaves
      from. Reading it needed `replacedJourney`, since after a re-plan the
      occurrence's own journey **is** the replacement and looks like an ordinary
      morning: the cancelled one moves aside, and anything reading only `journey`
      finds nothing wrong at all. The push carries both now, so a phone that
      slept through the whole thing still knows at 06:00 with no network
- [x] The alarm screen can be looked at on demand, from the debug panel: an
      ordinary morning, a delay, a cancellation with the alarm left where it was,
      the same cancellation with a replacement named, a cancellation with nothing
      else running, and a simulated notice. It is the hardest screen in the app to see
      deliberately, since it appears over a lock screen at an hour nobody chooses
      in states that need a train to be cancelled. The preview opens the real
      component with an invented disruption, rings nothing and dismisses nothing,
      and still applies the lock, which is the only way to find out whether a sum
      is solvable at 06:00 without waiting for one

## M4: iOS

- [ ] AlarmKit module wired behind `AlarmScheduler`
- [ ] EAS iOS build + TestFlight
- [!] Device verification blocked: no iOS 26 device

---

## Decisions log

Reversals and corrections worth remembering. Rationale lives in PLAN.md.

| Date | Decision |
|---|---|
| 2026-09-09 | **A fallback that keeps the shape and drops a mode is a silent lie.** Composing door-to-door from rail plus a walk kept every journey planning, and lost every bus without saying so; a 100 minute walk from the station was scheduled like a 7 minute one. A composed answer needs a bound on what it composes, and a refusal past it. |
| 2026-09-08 | **A read-modify-write on key-value storage is not atomic, and parallel callers will find that out.** Three mornings armed at once each rewrote the held record and two of them vanished. Anything that edits a stored record goes through a queue; a test that writes concurrently is the only thing that keeps it there. |
| 2026-09-08 | **Two writers of the same OS state will drift.** The app armed a chain of rings and the overnight push armed one ring, and the difference only showed on a phone, as reminders ringing after the wake time. Anything the OS holds for a morning is written by exactly one function, whoever calls it. |
| 2026-09-08 | **A push that changes what the phone holds must carry, or find, everything the phone needs to hold it.** The reminder setting lives on the server and in the app's list, and a headless task at 22:00 with no network has neither. It is kept on the held baseline at arming time. |
| 2026-09-08 | **Test a notification with the app in the background and in the foreground.** They are different code paths on both platforms, and the foreground one is silent by default. |
| 2026-09-08 | **A refresh that arms one morning per schedule and then sweeps orphans cancels the rest of the week.** Anything that arms must re-read the full list before reconciling the OS against it. |
| 2026-09-08 | **Periodic work belongs beside the tick, not inside it.** A top-up inside `tick()` ran for every schedule in the test database on the first tick of any test file, and broke three unrelated tests. The cron entry point calls both. |
| 2026-09-08 | **A mutation test that passes is only proof if the assertion looks at the mutated behaviour.** The top-up mutation passed because the test compared against yesterday's soonest after moving the clock a day. Assert on the exact set of calls. |
| 2026-09-08 | **A test harness that skips the production connector tests a different database.** `initialize()` without the connector's `SET time_zone` read every `created_at` two hours off, and it stayed invisible because nothing asserted on a timestamp until the registration date reached the wire. Harness connections go through the same function production uses. |
| 2026-09-08 | **A monotonic guard can mask a regression test.** The tick forgetting per-morning step overrides would move the alarm earlier, which the monotonic rule refuses, so `currentWakeAt` survived by accident while the stored plan regained the shower. Assert on the plan, not only on the alarm time. |
| 2026-09-07 | **Nothing marked a morning as rung.** `FIRED` and `DISMISSED` sat in the enum unused, so after the first ring the phone re-armed yesterday and never planned tomorrow. Every state in an enum should have the code path that sets it, or a comment saying who will. |
| 2026-08-20 | **An override that only works in one direction is half a bug.** The emergency-earlier path ignored every opt-in to pull an alarm earlier, and nothing could put it back, because the return was measured against where the alarm had been dragged rather than against what its owner agreed to. A setting is a promise about the anchor, not about the current value. |
| 2026-08-20 | **Clamp where a gate would be brittle.** Returning to the anchor only if the recomputed time is at or below it fails whenever the pessimistic estimate is beaten by a minute, which is the ordinary case. `min(target, anchor)` has no such edge, and reproduces exactly the counterfactual. |
| 2026-08-20 | **`.partial()` does not disable `.default()`.** Every schedule update arrived carrying three fields nobody sent, all of them on the list that decides whether to discard an armed morning, so every edit spent a provider call rebuilding an identical plan. A default answers "what should be stored when this is absent", which is a creation question; on an update, absent means leave it alone. |
| 2026-08-20 | **An id used for reconciliation has to encode everything that can change.** Reminder rings keyed on the day's wake time kept identical ids when the interval changed, so a set comparison found nothing to do and the phone kept the old times. |
| 2026-08-20 | **A list of the things that produce alarms is not a list of alarms.** The Schedules tab made the reader assemble "what is set for tomorrow" out of three facts. One list of times, with the switch meaning the standing alarm and skipping as its own control, answers it directly. |
| 2026-08-19 | **Renaming a reason moves it to a different branch, and that branch needs checking too.** Calling a fixed-travel recomputation `ROUTE_CHANGED` instead of a cancellation was correct and quietly cost it `emergencyEarlier`, so an alarm that knew it should ring sooner was refused. Routing the car through `REPLAN` was correct and quietly reached the delay branch, which had no service name and borrowed a hardcoded `fromName`. Both were introduced by a change whose whole purpose was to stop misreporting these modes. |
| 2026-08-19 | **`satisfies readonly Union[]` is not an exhaustiveness check.** It verifies each element belongs to the union, never that the union is covered, so the array that was supposed to prevent a dropped push kind would have permitted the next one. `Record<Union, true>` is the construct that fails to compile. |
| 2026-08-19 | **A payload guard should ask for what it needs to act, not for everything it expects.** Requiring `message` lost every wake push the day the server stopped sending prose; requiring its replacement would fail the same way. It asks for the occurrence and the time, and the consumers default the rest. This is the last place a message disappears without anything saying so. |
| 2026-08-19 | **A provider's `refresh` answers three things, not two.** `Journey \| null` collapsed "the trip is gone" and "I cannot re-fetch one trip, plan it again" into the same null, and the monitor read both as a cancellation. Every car and fixed-travel morning was announced as a cancelled service, and the re-plan went through the replacement chooser, which rejects a candidate leaving at the same moment as the one it replaces, so an unchanged forecast produced no replacement and the alarm stopped tracking traffic. `RefreshResult` is `CURRENT`, `GONE` or `REPLAN` now. The general lesson: null is not a return type when the caller has to tell two absences apart. |
| 2026-08-19 | **The server sends facts; the app writes the sentence.** `AlarmEventDto.message` and `WakeChangedPush.message` were pre-rendered English, shown as the notification body and the journey timeline, and untranslatable on arrival. Both carry `reason` and `simulated` now. The event row keeps its English line for operators and it is no longer on the wire. The rule this makes explicit: copy crossing the network as prose has already chosen a language, and that choice is the reader's. |
| 2026-08-19 | **`NO_REPLACEMENT` was declared in `@alarm/types`, sent by the server, and rejected by the app's own guard.** A shared union is only shared where something checks against it: the guard listed two of the three kinds by hand. The notice the server documents as the case where silence is the only wrong answer was dropped silently, and marked delivered. Runtime guards over a shared union now derive from it with `satisfies`. |
| 2026-08-19 | **A health check that reads its own memory is not a health check.** `isInitialized` is true from startup until the process dies, so the endpoint could not report the one state it exists for. It runs a bounded `SELECT 1`. |
| 2026-08-19 | **Authentication is not a rate limit.** Autosuggest sat behind `deviceAuth` to protect the NS budget, and registration handed out tokens to anyone, unauthenticated and unlimited. Guarding the expensive route while leaving the credential free is a lock on a door with no wall. Both are limited now, in memory, keyed on address and on device. |
| 2026-08-19 | **`connected` requires a read that refuses the cache, which took two attempts.** The first replaced "a token is stored" with "`getDevice()` resolved", and `Axios.get` answers from the cache on an unreachable server, so the false positive survived with a new source: a phone with no network and a cached `/devices/me` still reported a healthy connection. `getDevice` now takes `live`, and only `ensureDeviceRegistered` passes it, because the settings screen legitimately wants the stored copy while the connection check must not have one. The lesson is narrower than "add `live`": a claim about *now* cannot be built on any call that is allowed to answer from *before*, and this app has two such layers, the token and the cache. |
| 2026-08-19 | **The connection check costs one read per consumer, and that is accepted rather than hidden.** `useApiConnection` keeps per-component state, so Home and the debug panel each run `ensureDeviceRegistered` and each spend a `getDevice`. Sharing a result would make the second consumer read a cached judgement about reachability, which is the bug above wearing a different hat; sharing only the in-flight promise would fix nothing, since the two mount minutes apart. Today did drop its own duplicate `getDevice` for the disruption switches, which now travel on `ApiConnection`. |
| 2026-08-19 | **A failed dismiss keeps the ring screen up.** Isolating "silence the alarm" from "leave the screen" was right, but they were also made independent, so a failure to silence set the message and then left anyway: `router.replace` plus `moveAppToBackground` rendered "use Dismiss in the notification" onto a route that was gone, on a backgrounded app, while the alarm kept sounding. Leaving is now conditional on silencing having worked. An error message is only worth writing if the code lets somebody read it. |
| 2026-08-19 | **Only something that made a request may report a live connection.** `writeCache` ended with `markLive()`, so `useScheduleBundle` and `useApiQuery`, which store an answer assembled from several reads under a key of their own, published a connection those reads had not had. Offline the four reads each marked the app stale and the composite write then cleared it, so the editor showed yesterday's schedule with nothing saying so, which is exactly what ApiCache's own doc forbids. Liveness moved to `noteLiveAnswer()`, called by `Axios.get` on success; `writeCache` only writes. A test now asserts that a write cannot claim it. |
| 2026-08-19 | **Comments say what the code is, not what it used to be.** A round of fixes left several files opening with the bug they replaced, worst in `alarmSupport.ts`, which is what everything else asks whether an alarm can ring at all and led with two paragraphs about a deleted comment, naming `get` and `getEnforcing`, which are called nowhere. The rule: keep the sentence that stops the bug recurring, in the imperative and about the present ("a `useFocusEffect` callback re-runs on every focus, so consume the intent rather than test it"), and let this log hold the story. It is dated, which is where a before-and-after stays true. |
| 2026-08-18 | **A refresh is one event, not a mode.** `useNextAlarm` derived "the user asked for this" from `attempt > 0`, a counter that never returns to zero, so after a single press of Refresh every focus of Today took the forced path. That path calls `armSchedule` per active schedule, which is the one call there that spends an NS and a TomTom request, on a screen documented as free to open. The intent now lives in a ref that is cleared when it is read, because `useFocusEffect` re-runs its callback on every focus whether or not a dependency changed, so anything not consumed leaks into the next focus. |
| 2026-08-18 | **Arming is isolated per morning, like every other step around it.** `Promise.all(occurrences.map(arm))` was the only unguarded call in `useNextAlarm`. `schedule` refuses a time in the past, so a single stale occurrence rejected the whole load, dropped the screen to `failed` with no occurrence, and thereby handed over to `armLocally`, replacing a good server answer with a pessimistic local guess. |
| 2026-08-18 | **The ring screen shows translated copy, never an exception message.** It rendered `error.message`, so strings written for whoever debugs this ("The native alarm module is missing from this build.") could appear in English on the one screen a user cannot navigate away from. The raw text goes to the log and the sentence comes from `ring.stop_failed` / `ring.leave_failed`. |
| 2026-08-18 | **Onboarding names its two records from i18n.** `'Weekday'` and `'Work mornings'` were hardcoded. A schedule name is not internal: it shows on the schedules list and travels into the alarm notification body, so a Dutch user was woken by English copy, from the one place a search for strings in JSX would never find it. |
| 2026-08-18 | **The ring screen's fixed palette got names: `Night` in `Stylesheet.ts`.** It stays outside `Colors` because it is not a theme and must not be offerable as one; it is nine values that were hex literals inside `ring.tsx`, which left the preview built to exercise that screen unable to refer to them. |
| 2026-08-18 | **The diagnostics panel keeps only the alarm hardware.** Bundle, API, ring preview, simulation, push and engine each owned their own state and now live in `components/debug/`, taking the screen from 817 lines to 441. What stays is what reads and re-reads one cluster through `refresh`: permissions, native modules, the tone, and the buttons that arm a test alarm. Extracting those would have replaced shared state with a prop list per section, which is the trade that makes a split worse than the file it fixed. |
| 2026-08-13 | **The traveller picks the train, and what is stored is a position rather than a departure.** The engine takes the latest journey that still arrives on time, which buys the most sleep and is the wrong answer for anyone who wants a seat, the direct train, or some margin. `journeyOffset` counts back from the latest on-time option and is re-applied to whatever NS offers each morning, so a cancellation moves the choice along the list instead of invalidating it. Pinning a departure could not work: the alarm recurs, and an NS `ctxRecon` identifies one trip on one day rather than a standing preference. A morning with fewer options clamps to the earliest rather than refusing to plan, because leaving someone without an alarm over a comfort setting is the worse failure. |
| 2026-08-13 | **`POST /plan/options` returns a whole `WakePlan` per option, not a list of departures.** The number being chosen between is the wake-up time, and that only exists once the routine and the buffers have been applied; returning departures would make the app redo the engine's arithmetic. One provider call serves all three, so the options cost the same NS budget as a single preview. |
| 2026-08-13 | **How you reach the station is asked, per end.** Both access legs were computed as walking, silently, which is wrong for the usual Dutch commute: a bike at the home end and a walk at the other. Measured on a real commute, cycling to the local station moved the wake time from 06:58 to 07:07 for the same train, and a longer access leg moves it considerably more. Two columns rather than one, because the two ends genuinely differ and the bike is almost always at the home end only. `AccessMode` deliberately offers only WALK and BIKE: driving to a station is a real habit, but the parking time and the walk from the car park are unmodelled, so a car access leg would be optimistic in exactly the direction that makes someone miss a train. |
| 2026-08-13 | **Transport mode is asked rather than assumed.** The onboarding draft hardcoded `PUBLIC_TRANSPORT` and never showed the question, while the engine and both providers had supported car all along. The gap was in the app, not the model. |
| 2026-08-13 | **The app infers the API address from the Metro host, and refuses to guess otherwise.** The old default, `10.0.2.2:3000`, is the Android *emulator's* alias for the host machine and means nothing on a real phone. `Constants.expoConfig.hostUri` is the machine serving Metro, which during development is the machine running the API, so a development build works on a real device with nothing configured. Outside a dev build there is no Metro host, and `config.apiUrl` is null rather than `localhost`, which on a phone means the phone: every request would fail as a network error pointing at the wifi instead of at the missing configuration. The inferred port can still be wrong, because the API moves off 3000 when it is taken. |
| 2026-08-13 | **Cleartext HTTP is permitted only while `EXPO_PUBLIC_API_URL` is `http://`.** Development builds already allowed it through the debug manifest Expo generates, which never reaches a release build, so the gap was preview builds, which is where this project verifies anything that matters. `withCleartextDevApi` keys the manifest flag to the configured URL, so the permission exists exactly while it is needed and disappears when the API becomes HTTPS, with nobody having to remember to remove it. |
| 2026-08-13 | **Every API failure is one `ApiRequestError` with a `code`.** The UI branches on the code and translates it; the server's `message` is English, written for a log, and never reaches a screen. Two client-side codes join the server's: `API_URL_MISSING` and `NETWORK_UNREACHABLE`, so a screen reads one set of codes rather than a mix of codes and exception types. |
| 2026-08-13 | **Registration is allowed to fail without blocking the app.** The alarm that matters most is the one already armed on the device, which needs no network, so an unreachable API must never stop the app opening. `useApiConnection` reports the state and offers a retry, because the usual causes (API not running, wrong network, wrong address) are fixable while looking at the screen. |
| 2026-08-13 | **No response envelope.** A success is the resource itself, a failure is a flat `{ code, message, details }`. The status code already said whether it worked, so `{ success, data }` restated it and made every caller unwrap a level. Changed while nothing consumed it yet. The trade, taken deliberately: a bare array has nowhere to put pagination later, which is fine because every list is one device's own places, routines or schedules. A collection that could grow unbounded should get an object with its own `items` field rather than quietly becoming an envelope again. |
| 2026-08-13 | **A shared lint base, not a shared config.** `eslint.config.base.mjs` holds the rules that are as true on the server as in the app (`no-floating-promises`, `no-misused-promises`, `await-thenable`, no `any`). Platform rules stay in `apps/mobile`, where `eslint-config-expo` and the native-module `no-restricted-imports` rule belong. Type-aware rules are on: they are slower, and they are the only ones that catch a promise nobody awaited. Turning it on found 11 real problems in the API and 2 in `packages/core`, including a `default:` branch the compiler had narrowed to `never` while it stayed reachable from the command line. |
| 2026-08-13 | **`alarm/no-dashes` enforces the no-em-dash rule.** It scans raw source rather than the AST, because the dashes kept appearing in comments, which a node visitor would not see. Not auto-fixable on purpose: a dash separating a label from its description wants a colon and one joining two clauses wants a comma, so the substitution depends on the sentence. It found three violations in files nobody had thought to grep. |
| 2026-08-13 | **`packages/core` gained `tsconfig.check.json`.** Its build config excludes `*.test.ts` so tests stay out of `dist`, which also put them outside any program, so 51 tests were neither type-checked nor lintable. The build config is untouched; the new one covers everything and is what `type-check` and eslint use. |
| 2026-08-13 | **The dev server moves to the next free port, loudly. Production refuses to.** Another project holding port 3000 is routine on a development machine, and the useful response is to keep going and say twice which port was actually used, since the app and the Postman collections point at the configured one. In production the port is what a reverse proxy forwards to, so moving would leave the deployment running and unreachable, which looks like a healthy service and is not one. Bounded to ten ports: a machine with ten consecutive ports in use has a different problem, and scanning until something answers eventually lands on a port that means something else. |
| 2026-08-13 | **Refusals are returned, not thrown.** `ApiError` is gone. Middleware writes its own 401 and 422, services return outcomes (`Place \| null`, the names of the schedules blocking a delete, a `ScheduleProblem` union) and controllers render them. An exception now means the code is wrong, so `errorHandler` only ever produces a 500 or the upstream 429. The one deliberate exception is `NsRateLimitError`, thrown three layers down in an HTTP module, where threading a result type up through the service and controller would cost more than it explains. |
| 2026-08-13 | **No wrapper around route handlers.** Verified rather than assumed: Express 5 forwards a rejected promise from an async handler to the error middleware on its own. With `deviceAuth` guaranteeing `req.device` and `validate` guaranteeing the body, the base `Controller` had nothing left to do and was deleted. `req.device` is declared non-optional on `Express.Request`, which is a small lie for the one route without the middleware and is what removes a narrowing wrapper from every handler. |
| 2026-08-13 | **`sendSuccess<T>` cannot infer its type argument.** `sendSuccess(res, x)` with an inferred `T` can never fail, because the argument is what defines the expectation. `NoInfer<T>` plus a `never` default makes the type argument compulsory, so every endpoint names a response type declared in `@alarm/types` and the mapper's output has to satisfy it. Proven with a probe file: an unnamed type and a wrong shape both fail to compile. |
| 2026-08-13 | **Validation is route middleware, and checks every part before answering.** `validate({ params, body, query })` reports all issues at once with each path prefixed by its source. Stopping at the first failing part would report a bad id, then on the retry a bad body. Query and params go to `req.validatedQuery` / `req.validatedParams`: Express 5 made `req.query` a getter with no setter, and the router rewrites `req.params` per layer, so neither survives being written back. |
| 2026-08-13 | **The test suite refuses to run against a database whose name does not end in `_test`, or without `.env.test` present.** Both, because either alone is easy to satisfy by accident: without that file dotenv falls back to whatever `DB_*` happens to be set, which on a developer machine is the development database, and the suite truncates every table it can see before each test. Verified by pointing it at `dynamic_alarm_db` and watching it refuse. |
| 2026-08-13 | **Tests never call NS or TomTom.** The provider factory is spied and answers with `FixtureTransportProvider`. A suite that depends on a live timetable fails when a train is late, which is neither true nor fixable, and it spends a 300-per-5-minutes budget shared by the whole deployment. |
| 2026-08-11 | **Another device's resource answers 404, not 403.** The device id is part of the lookup rather than checked after it. A found-then-compare would answer 403 for a real id and 404 for an invented one, which tells anyone holding a token exactly which place ids exist. Both are indistinguishable now, because to that device they genuinely are. |
| 2026-08-11 | **Cross-resource ownership is checked on every schedule write.** A schedule names a place and a routine by id, and the foreign keys accept any valid id, so without an explicit check a device could point a schedule at another device's place and read back where that person lives through `/plan/preview`. That is the most sensitive data the app holds, and it is the only place in the API where the check is load-bearing rather than tidy. |
| 2026-08-11 | **NS Places autosuggest needs an explicit `type` filter.** The default response contains addresses only, so a user typing "Utrecht Centraal" is offered four streets and no station. Now requests `stationV2,address,poi`. |
| 2026-08-11 | **Autosuggest enforces a three-character minimum server-side.** It proxies an NS endpoint drawing on the same 300 requests per 5 minutes as journey planning, and it is the one route a user can fire per keystroke. Client debouncing is still needed, but the ceiling cannot depend on the client behaving. |
| 2026-08-11 | **Routine steps are replaced wholesale, and position in the array is the order.** The editor renames, reorders and deletes together, so reconstructing which happened from a set of ids is guesswork that gets the order wrong. `order` was removed from the create DTO: two sources for one fact means something has to break the tie when they disagree, and the user reads that as the app losing their arrangement. |
| 2026-08-11 | **The nearest station is not the nearest *useful* station.** For a home address near the Spoorwegmuseum, NS `/stations/nearest` returned Utrecht Maliebaan (755m, `heeftVertrektijden: false`), a museum halt with no scheduled service. `searchForArrival` then answered with the last train that ever left it, the previous evening, so an 08:30 deadline produced a 16:59 departure that satisfied every check and reported `feasible: true`. Nearest-station lookup now over-fetches and filters on `heeftVertrektijden`. Two days were lost to formats and timezones because the output was internally consistent, which is what made it dangerous. |
| 2026-08-11 | **The planner drops trips departing in the past.** "Arrive by" has no lower bound, so any sparsely served origin can produce a yesterday journey that passes the deadline arithmetic and yields a wake time already gone. The filter is a second line of defence: the station fix removes the known cause, this removes the failure mode. |
| 2026-08-10 | **MySQL 8, not Postgres.** The production hosting only offers MySQL. Caught before M2 was built on it. Three Postgres habits do not survive: no `gen_random_uuid()` default (TypeORM generates UUIDs app-side, since MySQL's `UUID()` is version 1 and leaks a MAC address), no array columns (`days_of_week` is JSON), and no `timestamptz` (every instant is `datetime(3)` in UTC with the connection pinned to UTC, because MySQL `timestamp` silently converts to the session zone and stops in 2038). Decimal columns need a transformer, as the driver returns them as strings and a latitude of `"52.090700"` reaches NS as nonsense. **The M2 monitor design survives:** MySQL 8.0 supports `FOR UPDATE SKIP LOCKED`. |
| 2026-08-10 | Migrations run through `tools/migrate.ts` under `tsx`, not the Knex CLI. The CLI needs a TypeScript loader registered before it can read the knexfile, and without one it fails with a syntax error pointing at the knexfile rather than at the missing loader. |
| 2026-08-10 | Device tokens are hashed with SHA-256, not bcrypt. Slow hashing exists to survive guessing; this is 256 bits of machine randomness, so guessing is not the threat and slowness would tax every authenticated request. Hashing at all is what stops a database dump handing over every device's identity. |
| 2026-08-09 | Alarm only ever moves **later** by default; earlier is best-effort emergency only. |
| 2026-08-09 | NS product is **`Ns-App`** (self-serve), not `Public-Travel-Information`, the deprecation notice there covers only the price API. |
| 2026-08-09 | No 9292 contract needed, NS `/api/v3/trips` already fronts 9292 data for bus/tram/metro. |
| 2026-08-09 | Alarm sound plays from the ring screen, **not** the notification channel, channel sounds are immutable after creation and capped at ~30s. |
| 2026-08-09 | Android uses the user's own system alarm tones via `ACTION_RINGTONE_PICKER`; iOS must bundle audio (no public API). |
| 2026-08-09 | Landed on Expo SDK **57**, not 56, that is what `create-expo-app` ships. notify-kit compat on RN 0.86.2 unverified. |
| 2026-08-09 | Dropped `expo-audio`. It cannot set Android audio usage (the reason `modules/alarm-sound` exists) and it pulled `RECORD_AUDIO` + `FOREGROUND_SERVICE_MEDIA_PLAYBACK` into the manifest. A microphone permission on an alarm clock is a Play Store review problem for zero benefit. |
| 2026-08-09 | The alarm notification channel is created **silent**; the ring screen plays audio itself. Channel sound is frozen at creation and capped at ~30s. |
| 2026-08-09 | `AlarmPermissionStatus` deliberately omits full-screen-intent state, Android exposes no way to query it, and a guessed `true` would be a lie. Only device testing can confirm it. |
| 2026-08-09 | Engine feasibility is measured against the real deadline, not the buffered target. Eating into the arrival buffer is *tight*, not *late*, flagging it would be crying wolf. |
| 2026-08-09 | The app must run in Expo Go with alarms disabled. Native modules are loaded optionally and degrade to no-ops behind an honest banner, so UI and engine work never needs a 15-minute native build. See CONVENTIONS.md. |
| 2026-08-09 | **No native module is imported at module scope anywhere.** Three separate M0 crashes (`AlarmSound`, `expo-notifications`, `AsyncStorage`) had the same shape: a throwing import cascades into "Route is missing the required default export" for unrelated screens. All access now goes through `optionalModule.ts` / `Storage.ts`, with the degrade behaviour chosen per concern. Verified: autolinking resolves all 9 RN modules correctly in this monorepo, the failures were stale binaries, not broken linking. |
| 2026-08-09 | Added `nativeDiagnostics.ts` + a "Rebuild required" banner listing missing modules and the exact rebuild command. Adding a native dependency desynchronises every installed dev client, and that needs to be diagnosable in one glance. |
| 2026-08-09 | **Enforced the rule in ESLint** after it recurred a fourth time (`expo-localization`). `no-restricted-imports` now errors on module-scope imports of every import-time-unsafe native module, with a message pointing at CONVENTIONS.md. Documentation alone demonstrably did not hold. |
| 2026-08-09 | **Alarm audio moved off the ring screen and onto the notification event.** Original design was wrong: Android does not launch a full-screen intent while the phone is unlocked, so an alarm firing during use opened no screen and therefore made no sound at all. Playback now hangs off `onBackgroundEvent`/`onForegroundEvent` and rings in every app state; the ring screen is a control surface, not the source. |
| 2026-08-09 | Added a custom `index.js` entry so the notifee background handler registers before the app does, a handler installed in a React effect misses a cold start. Uses `require('expo-router/entry')`, since an ES `import` would be hoisted above the registration and silently defeat it. |
| 2026-08-09 | Added `canUseFullScreenIntent()` / `openFullScreenIntentSettings()` to the native module. Android 14 made `USE_FULL_SCREEN_INTENT` user-revocable and it commonly starts **denied** for non-Play installs, which silently downgrades the alarm to a notification. Now shown in the harness with a button to fix it. |
| 2026-08-09 | **Dismiss hands the phone back the way the alarm found it.** When the alarm took over the lock screen the user never asked to open the app, so landing them on our home screen makes it feel like the app hijacked the phone. The ring route now carries a `takeover` flag; on takeover, dismissing steps off the route and calls a new native `moveAppToBackground()` (`moveTaskToBack`, not `finish()`, so state survives), revealing the lock screen. In-app alarms still just navigate back. |
| 2026-08-09 | Broke a require cycle (`alarmActions -> index -> AndroidAlarmScheduler -> alarmActions`) by moving the action ids into a leaf module, `alarmActionIds.ts`. Metro warns rather than errors on cycles, but whichever module it evaluates first sees the other half as `undefined`, which here meant notification actions could be built with an undefined press-action id. |
| 2026-08-09 | **Ring routing also re-checks on app resume.** The mount effect runs once; if the app was merely backgrounded when the alarm fired, no remount happens and `onForegroundEvent` does not fire for a background delivery, so nothing routed and the user unlocked to the home screen. An `AppState` listener plus a routed-alarm ref (to avoid stacking ring screens) closes it. |
| 2026-08-09 | Snooze put behind `APP_CONSTANTS.ALARM.SNOOZE_ENABLED`, defaulted **off**, gated inside `snoozeAlarm()` rather than only in the UI so a notification scheduled before the flip cannot resurrect it. |
| 2026-08-09 | **Ring screen now opens from "is an alarm notification displayed?", not `getInitialNotification()`.** A full-screen intent starts MainActivity directly, so the initial-notification API returns nothing, the user landed on the home screen with the alarm blaring and no way to stop it. Gated on `useRootNavigationState()` so the cold-start navigation is not dropped before the navigator mounts. |
| 2026-08-09 | Added **Dismiss** and **Snooze** actions to the notification, handled in both foreground and background handlers with no `launchActivity`, silencing an alarm should not require opening the app. Same buttons on the ring screen. Snooze reuses the alarm id so it replaces rather than stacks. |
| 2026-08-09 | **All copy moved into i18n; hardcoded fallbacks removed.** i18n now initialises synchronously so `t()` works inside notifee background handlers, which is what made the fallbacks seem necessary. Non-React modules return keys (`reasonKey`, `impactKey`) instead of sentences. |
| 2026-08-09 | **Alarm audio confirmed working on device** (LineageOS, user's own system alarm tone). The screen not appearing was traced to `MainActivity` lacking `showWhenLocked` / `turnScreenOn`, added via a config plugin. |
| 2026-08-09 | Build failure: a valueless `return@AsyncFunction` in the new Kotlin, Expo types those lambdas as `() -> Any?`, so it fails with `expected 'Any?', actual 'Unit'`. Rewritten as `if/else`. Rule written up in CONVENTIONS.md, since nothing local compiles Kotlin and each mistake costs a ~5-minute cloud build. |
| 2026-08-09 | Adopted the house conventions from `espressions_app` / `drinking_games_app`: 4-space Prettier, `Stylesheet.ts` tokens, `ThemeContext` + `useThemeColor`, i18n, `Axios` class. |
| 2026-08-09 | **Reviewed and kept** routes-only in `src/app/` rather than nesting everything under `app/` like the other apps. expo-router's `require.context` turns every file under the app root into a route and eagerly `loadRoute()`s each one in dev, which spams the "missing default export" warning we relied on twice during M0, and re-exposes the eager-import failure mode. Folder names are otherwise identical; route grouping comes via `(group)` dirs in M1. Full reasoning in CONVENTIONS.md. |

## Open questions

- ~~Does the native code compile on RN 0.86.2?~~ **Resolved 2026-08-09**, the EAS
  development build succeeded and ran on device. notify-kit and the Kotlin module are
  both fine on SDK 57; no downgrade needed.
- NS publishes no rate limits. Real ceiling unknown until M2 instrumentation runs.
- `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` / `SYSTEM_ALERT_WINDOW` are still
  in the manifest from a transitive dependency. Harmless for a dev build; trace and
  strip them before any Play Store submission.
- Bundled fallback alarm tone not yet chosen.
- **Freshness is one global latch, and a mixed outcome resolves by luck.**
  `markStale` settles its own races by keeping the oldest timestamp, so several
  cached reads report the worst of them. `noteLiveAnswer` clears unconditionally,
  which is fine when every endpoint agrees and wrong when they do not: inside a
  `Promise.all` of four reads, one live answer resolving after three cached ones
  wipes their marker and the screen shows stored data with nothing saying so. The
  opposite resolution order reports it correctly, which is what makes this a race
  rather than a bug with a reproduction.

  Only reachable when endpoints disagree about reachability, so it is deliberately
  not fixed yet. Two shapes to choose between when it is: let a clear be refused by
  a stale mark from the same batch, which is small and keeps the latch; or track
  freshness per key and derive the notice from what a screen is actually showing,
  which is honest for a screen reading two endpoints where exactly one is down, and
  needs a notion of "on screen" that this module does not currently have.
