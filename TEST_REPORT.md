# MAYERA — Test Report

Honest record of what was verified while building MAYERA, and what still
needs one verification run on your own Windows PC. **Nothing is claimed
as working unless it was actually run.**

Test environment: Linux development machine, Python 3.12, the exact
`requirements.txt` of this project. Windows-only and real-key tests are
listed separately below — they cannot be faked and were not faked.

---

## ✅ Tested and PASSED here

| # | Test | Result |
|---|---|---|
| 1 | Python syntax compile — `main.py` + all `mayera/*.py` modules | ✅ Pass |
| 2 | Dependencies install from `requirements.txt` (fastapi, uvicorn, google-genai, websockets) and import | ✅ Pass |
| 3 | Audio utils unit tests — PCM16 round-trip, clipping clamp, 16 kHz→24 kHz resample length, silence/loudness (RMS), chunking, and **audio passed as `str` is rejected with a clear error** (the classic `.encode()`-on-bytes bug cannot happen) | ✅ Pass |
| 4 | Error-mapping unit tests — auth / model / network / quota / session failures all map to the correct friendly message | ✅ Pass — **one real bug was found by this test and fixed** (a boolean sneaked into a match list in `errors.py`) |
| 5 | Server startup with **no API key** — starts, serves the UI at `/`, `/health` answers correctly | ✅ Pass |
| 6 | WebSocket connect — browser channel opens, initial status received, stray binary audio before session start is ignored safely | ✅ Pass |
| 7 | START with **no key** → UI receives the friendly key error (no crash, no traceback in the UI) | ✅ Pass |
| 8 | START with a **fake key** — the app really called Google, Google rejected the key, the app showed the friendly *"API key galat hai"* message **and kept running**; `/health` shows the key only as `<set, hidden>` | ✅ Pass (proves auth-error handling + no key leakage) |
| 9 | UI JavaScript syntax check (`node --check static/app.js`) | ✅ Pass |
| 10 | Duplicate-connection guard, interruption flush, auto-reconnect with session resumption, model fallback list | ⚠️ Implemented and code-reviewed, but a **live proof needs a real key + real mic** — see checklist below |

## ⏳ Verify once on YOUR Windows PC (needs your key + your mic)

These were **not** run here — a development VM has no Windows, no
microphone and (on purpose) none of your API keys:

1. `INSTALL.bat` and `START_MAYERA.bat` execution on Windows.
2. A real Gemini Live conversation: speak Hindi/Hinglish → hear MAYERA reply.
3. Voice quality and delay on your microphone/speakers.
4. Interruption: start talking while MAYERA is mid-sentence — she should stop.
5. Reconnection: during a call, switch Wi-Fi off for ~10 seconds and back on —
   MAYERA should reconnect and continue the same conversation.
6. Mic permission prompt in your browser.

### Your 5-minute checklist

1. Install Python 3.10+ from python.org (tick **Add python.exe to PATH**).
2. Double-click **INSTALL.bat** — wait for "Install ho gaya!".
3. Get a free key: [aistudio.google.com/apikey](https://aistudio.google.com/apikey)
   → *Create API key* → copy it.
4. Double-click **START_MAYERA.bat** → paste the key (Ctrl+V) → Enter.
5. Browser opens → **START TALKING** → Allow mic → say:
   *"Namaste MAYERA, tum kaisi ho?"*
6. While she answers, start speaking over her — she should stop and listen.
7. (Optional) Toggle Wi-Fi off/on mid-call to see her reconnect.

If any step fails, note the exact message shown in the UI and the step
number — that is enough to diagnose it.

---

## Addendum — v1.1 (after first live run on the user's PC)

The first live run succeeded on the user's own Windows laptop with his
real API key: the terminal log showed `MAYERA connected hai` (Gemini Live
session established) and `MAYERA sun rahi hai` (listening). User feedback
asked for (a) better conversation quality with emotions, (b) a nicer UI.

v1.1 changes, verified here:
- New system instruction (emotional, curious, friend-like personality,
  deeper answers when asked) — config loads cleanly.
- VAD tuning added to the Live config (start HIGH / end LOW sensitivity,
  900 ms end-of-speech silence) and context-window compression —
  `LiveConnectConfig` constructs successfully with the installed SDK and
  reports the expected values.
- UI upgrade rendered and screenshot-verified in a real browser
  (starfield, halo, idle smile, glass status pill, animated START button).
- Live conversation quality with the new personality can only be judged
  on the user's PC with his key and mic — pending his feedback.

---

## Addendum — v2.0 (master-spec build)

Tested IN THIS ENVIRONMENT (automated, all passing):

- MemoryStore unit tests: add/list/delete-matching/clear, checkpoint
  save/load, settings round-trip and clamping, and secret refusal
  (passwords, Google-key-shaped strings, card numbers are NOT saved).
- ToolExecutor unit tests: remember -> saved; forget -> deleted count;
  get_current_time; open_website opens https URLs and rejects
  non-URL input (e.g. javascript:) - with a fake opener, no real
  browser was launched.
- ProactiveWatcher unit tests: quiet-hours math (incl. past-midnight
  wrap), inactivity threshold, no double-nudging, disabled setting,
  rotating check-in instructions that include the last topic.
- Session config: dynamic system instruction provably contains saved
  memories + checkpoint topic; Live config carries Google Search +
  the 4 function declarations, both transcriptions, and the no-tools
  fallback config builds cleanly.
- STOP command: 11 true cases trigger ("ruk jao", "Mayera stop",
  "stop talking"...), 7 look-alike sentences do NOT ("stop wali
  kahani sunao", "band kamra ki kahani..."). The first matcher version
  had a false positive here - found by test, fixed, re-tested.
- HTTP APIs on the running server: /health (memory fields), /api/memory
  (list/clear), /api/settings (read/update/restore) - all correct.
- UI v2 screenshot-verified: memory pill shows "Memory ON - 0",
  settings drawer renders with all controls and quiet-hours fields.

Still only testable on the user's PC (needs his key + mic): the spoken
quality of memory recall and emotional replies, a real proactive
check-in firing mid-silence, the spoken greeting/checkpoint restore,
tool calls spoken end-to-end (e.g. "YouTube kholo"), and the STOP
command against live transcription.

## Addendum — v2.1 (reply-speed fix)

User feedback: replies felt late. Main cause: the anti-interruption
tuning waited ~0.9 s of silence before MAYERA treated his turn as
finished. v2.1 adds a Reply Speed setting (Settings drawer):
  fast (new default) = 450 ms end-of-speech silence, HIGH end
  sensitivity; patient = the old 900 ms / LOW behaviour.
Verified here: Live config builds with exactly 450 ms/HIGH in fast
mode and 900 ms/LOW in patient mode; the setting round-trips through
/api/settings; the drawer serves the new control. Real-world reply
latency still also depends on the user's internet and Gemini itself.

## Addendum — v2.2 (NEON ORB theme, from the user's own reference image)

The user supplied a reference design (neon orb interface) and asked for
the same UI with the "AI" text removed from the orb's centre. Built as
a full new default theme (static/styles.css): swirling two-layer conic
plasma orb with an empty dark core, broken arc rings, JS-generated
dotted side waves, waveform strip (padded to 36 bars), circular call
controls (MUTE / big START / END), glowing floor ellipses and a neon
corner frame. The face markup remains in the page but is hidden by this
theme. Previous themes are kept in static/ as styles-classic.css (the
robotic face) and styles-aurora.css; switch by renaming one of them to
styles.css. Screenshot-verified idle + speaking states in a browser.
All v2.1 behaviour (memory, tools, proactive, reply speed) is unchanged.

## Addendum — v2.3 (latency, second pass)

User still reported late replies after v2.1. Root cause found by
reviewing the v2 changes: the Google Search grounding tool made the
model deliberate (and often actually search) before speaking on
ordinary turns. v2.3: search grounding is now OFF by default and
behind a Settings toggle ("Web search - jawab thoda slow hoga");
fast-mode end-of-speech silence cut 450 -> 350 ms; the system
instruction was tightened ~36% (2900 -> 1858 chars, same behaviours).
Verified here: default Live config carries only the 4 function tools
(no google_search) with 350 ms VAD; enabling the setting adds the
grounding tool back; /api/settings exposes web_search=0; the drawer
serves the new toggle. Real-world latency remains partly dependent on
the user's internet and Gemini's own first-audio time.

## Addendum — v2.4 (save the API key once, DPAPI-encrypted)

At the user's choice, the Gemini key is now saved on his PC in key.dat,
encrypted with Windows DPAPI (mayera/key_vault.py, ctypes/CryptProtect
Data): the blob is tied to his Windows account, is never plain text,
and cannot be decrypted on another PC/user. ensure_api_key() order:
environment -> saved vault -> one hidden prompt (which then saves).
KEY_CHANGE.bat deletes key.dat to forget/change the key.
Verified here (Linux): the vault fails soft off Windows; with a fake
DPAPI honouring the same contract, save->load round-trips, no part of
the key appears in key.dat, and corrupt or foreign blobs load as None
without crashing; the env->save->silent-load flow ran end to end.
Real DPAPI encryption itself can only execute on his Windows PC.

## Addendum — v2.5 (auto-update, public or private repo)

updater.py runs from START_MAYERA.bat before the server: it fetches
version.txt + manifest.txt from the user's own GitHub repo
(aihellping-del/mayera-ai), downloads the listed files to a temp dir
first and copies them over only on full success, writing version.txt
last. .venv, mayera_memory.db, key.dat and gh_token.dat are hard-
excluded; any failure prints one short line and startup continues.
Private repos are supported too: the updater sends a read-only GitHub
token from MAYERA_GH_TOKEN or from gh_token.dat (DPAPI-encrypted,
saved once via GITHUB_TOKEN.bat / github_token_setup.py); a public
repo needs no token. Verified here against a local auth-required
HTTP server: without a token the check fails soft and nothing
changes; with the token a fake v2.4 install updated itself to
v2.5.0, and the mayera_memory.db / key.dat / gh_token.dat sentinels
stayed byte-identical.

## Addendum — v2.6 (key entry via pop-up box)

The user could not paste the Gemini key into the black console
window (the hidden getpass prompt does not take Ctrl+V there, and
the right-click paste route confused him). v2.6 adds
mayera/key_prompt_gui.py: a small tkinter pop-up (tkinter ships
with the python.org Windows installer) with an ordinary text box -
Ctrl+V and the right-click Paste menu both work, a "show key" tick
verifies the paste, and a button opens the AI Studio key page.
ensure_api_key now tries the pop-up first and falls back to the
console prompt on any GUI failure; the entered key is saved via
the same DPAPI vault as before. Verified here: syntax, the GUI
flow against a stub tkinter (SAVE returns the trimmed key,
Cancel/close returns None), no-GUI and no-tkinter fallbacks, and
ensure_api_key returning cleanly with no key and no tty. The real
tkinter window itself can only render on his Windows PC.

## Addendum — v2.7 (fast connect)

The user's terminal log (2026-11-10 01:34) showed the real delay:
browser connected 01:29:25, "MAYERA connected hai" only at
01:30:00 - ~35 s inside the model-fallback loop, which retried
slow/hanging candidates in a fixed order on every start, with no
per-attempt timeout. v2.7: (1) each connect attempt is capped at
CONNECT_TIMEOUT_SECONDS=10 (asyncio.wait_for, session cleaned up
before moving on); (2) the model that connects is remembered in
the settings store (last_model) and tried FIRST next time;
(3) every attempt prints one "[connect]" line with its time, so a
phone screenshot of the black window now shows exactly which model
connected and how long it took. Unit-tested with stubbed _open:
hang->timeout->next, fail->next, success saves last_model, saved
model is attempted first, all-fail returns False.

## Addendum — v2.8 (ChatGPT-like instant replies)

On the user's ask ("ChatGPT jaisa reply kare, jaldi jaldi"), two
changes. (1) His earlier log showed 'thought' parts in model
responses: the native-audio model was silently deliberating before
speaking. The Live config now sets thinking_budget=0
(fast_thinking), so she starts speaking at once. Safety: _try_models
tries tools+fast, no-tools+fast, then both again with thinking left
on (the pre-v2.8 behaviour) - if a model ever rejects the
no-thinking config, connection still succeeds the old way.
(2) A SPEED RULE in the system instruction: default reply 1-2 short
sentences, no repeating the question, no long introductions; long
answers only when he asks for detail. Verified: SDK builds the
config with thinking_budget=0 (legacy = None), and stubbed-connect
tests pass for fast-first, legacy fallback after rejection, and
last-model persistence. Real per-turn latency can only be measured
on his PC/internet.

--- v2.9.0 addendum (2026-11-10): PARTICLE HEAD UI (user pick #11) ---
The user sent a photo of a particle-style AI head on a monitor and
picked the blue variant from 3 previews. New default UI: an animated
canvas particle head - 2,400 dots sampled inside a head-profile
silhouette, golden brain cluster, golden neck circuit lines flowing
to a glowing chest core, particles dispersing to the right; the
animation speeds up while MAYERA speaks. New file static/particles.js
activates ONLY when the active theme defines --pc-main (otherwise it
hides its canvas), so the kept alternate themes (styles-neon.css =
the previous default, styles-classic.css, styles-aurora.css) are
unaffected. static/index.html gains the #pcanvas element and the
particles.js script tag. Verified: real package run locally +
headless screenshot shows the particle head as the default UI; the
updater test (fake v2.8 install) is in the push notes.

--- v3.0.0 addendum (2026-11-10): SPEED OPTIMIZATION pass ---
Full response-path audit (main.py, gemini_live.py, connection
manager, audio utils, app.js, tools). Changes, quality unchanged:
(1) PRE-WARM: the Gemini session now connects in the background the
moment the browser connects, not when START TALKING is pressed - the
2.4-10 s connect wait moves off the critical path entirely. The
session stays silent (no UI status, no greeting, watcher gated)
until START; the greeting is deferred to START via session.greet().
START pressed mid-prewarm simply awaits it; any prewarm failure
falls back to the exact old cold-connect path.
(2) MONITORING: felt latency per reply (last loud mic chunk -> first
reply audio) is measured once per turn, printed in the terminal as
"[latency] Jawab ka pehla sound: X.XXs (average ...)", and exposed
in /health (last/avg/count).
(3) Per-chunk status spam removed: on_ai_audio sent one JSON status
per audio chunk; statuses are now de-duplicated (state+message) in
main.send_ui_status, and app.js setState skips identical repeats.
(4) Mic chunk 4096 -> 2048 samples: speech reaches Gemini up to
~128 ms sooner at each turn end.
(5) rms_level hot path: int16 stride sampling - 0.410 -> 0.176 ms
per chunk locally, identical threshold behaviour (diff 0.0000).
(6) System instruction compressed 2191 -> 2001 chars (~547 -> ~500
tokens) with every behavioural rule preserved; memory/checkpoint
headers shortened too.
(7) open_website tool now runs via asyncio.to_thread so launching
the browser can never stall live audio forwarding.
Tests: 15/15 behaviour tests (prewarm silent, warm START instant +
greet once, audio forwarding, stop, latency sampling, /health
fields); stop-command regression 11/11; tools OK; real-package
headless run: UI pixel-identical to v2.9, 36 wave bars, no JS
errors. Real per-reply latency can only be measured on the user's
PC/internet - the new [latency] terminal lines provide exactly that.

--- v3.0.1 addendum (2026-11-10): 'thinking' face fix ---
Cosmetic regression from v3.0, found on review and confirmed in
code: the mic handler flips voice_state["talking"] off at 0.6 s of
silence, but the watchdog showed the 'thinking' state only while
talking was still true AND silence exceeded 0.8 s - unreachable, so
the thinking pulse never appeared. Replies and latency were never
affected. Fix: the watchdog now keys on voice_state["awaiting_reply"]
(true exactly between his finished turn and the first reply audio),
which also can never fire while MAYERA is merely idle after a
finished reply; the START handler also resets all voice state per
call. Verified against the real watchdog loop: fires while awaiting
a reply, silent when idle; all 15 v3.0 behaviour tests still pass.

--- v3.1.0 addendum (2026-11-10): PC CONTROL pack (user pick "A") ---
New module mayera/pc_control.py + 5 new voice tools (open_app,
close_app, set_volume, type_text, take_screenshot; 9 declarations
total). Allowlist-only by design: unknown apps are refused, Explorer
and MAYERA/Python can never be closed, and there is deliberately no
shutdown/restart/delete tool. Volume = hardware media keys (ctypes),
typing = clipboard + Ctrl+V (Unicode/Hindi safe), screenshot =
PowerShell/.NET capture to Pictures, opened afterwards. All OS
effects are injectable: 20/20 unit tests pass with a fake OS layer
(mapping, aliases, clamps, refusals, executor routing, off-Windows
clean "unsupported"). PC actions run via asyncio.to_thread so they
cannot stall live audio. The Windows-only effectors (ctypes volume/
typing, PowerShell capture) can only be exercised on the user's PC.

--- v3.2.0 addendum (2026-11-10): SMOOTH + SAMAJHDAAR personality ---
User asked: replies smoother, and give her a woman-like capacity to
think and understand. (1) New SAMAJH block in the system instruction:
listen for the feeling behind the words, never judge or scold, adapt
voice to his mood, small caring check-ins, when he goes quiet just be
present. (2) New SMOOTH BAATCHEET block: replies flow like a story,
always complete, tied to the previous turn, no repetition, graceful
resume after interruption without an apology loop. All functional
rules (speed, memory, PC control, STOP, honesty) preserved; the
instruction grew 2165 -> 2990 chars on purpose - depth was the
request. (3) MOOD MEMORY: main.detect_mood scores each transcribed
turn (udaas/khush keyword sets, ties ignored); a clear mood is saved
(last_mood/last_mood_at) and, if <48h old, injected into the next
session's instruction ("PICHHLI BAAT KA HAAL...") so she opens with
care. Tests: detect_mood 7/7, injection fresh/stale/wording pass,
on_user_text stores mood; regressions 15/15 behaviour, thinking
watchdog 2/2, PC tools 20/20.

--- v3.3.0 addendum (2026-11-10): RENAMED TO JARVIS + MALE VOICE ---
User asked: "Mayera naam hata kar JARVIS rakh do aur boy voice me
baat kare." Display name changed everywhere the user sees it: system
instruction identity (male companion, "Golu's trusted dost"), UI
title/logo letter J/status texts (male grammar: sun raha, bol raha,
soch raha, band ho gaya), terminal + updater prints, error messages,
key pop-up, .bat titles/echoes, screenshot file prefix. Voice:
Aoede (female) -> Charon (deep male, JARVIS-like). The v3.2 SAMAJH
understanding + SMOOTH flow kept, reworded for a wise dost instead
of a woman. NOT renamed (on purpose, to protect him): the install
folder, START_MAYERA.bat filename, mayera_memory.db, key.dat, env
var names and the GitHub repo - so his key, memories and auto-update
keep working untouched. Checks: instruction/voice asserts, /health,
JARVIS UI served, mood detection, PC-control spot checks - all pass.

--- v3.4.0 addendum (2026-11-10): VOICE MOUSE + YOUTUBE BY VOICE ---
User asked: mouse control by voice, so any YouTube video can be
selected. (1) pc_control gains mouse_move (direction/percent/center),
mouse_click (left/right, double), mouse_scroll, press_key - all
ctypes on Windows, all injectable; key allowlist doubles as YouTube
controls (k play/pause, f fullscreen, m mute, j/l seek). (2) New
mayera/youtube_play.py: search reads the public results page with
stdlib urllib (no API key), returns the top-5 titles; play opens the
chosen result's watch URL directly, so "Arijit ka gana chalao" just
plays, and "dusri wali" picks result 2. Failures (network/markup)
return clean errors. 24/24 tests pass (fake OS layer, fake results
page with dedupe/title-cleaning, executor routing for all 6 new
tools; 15 declarations total) + app wiring and /health verified.

--- v3.5.0 addendum (2026-11-10): NAME FULLY JARVIS + SPEED, ROUND 3 ---
User's own terminal screenshot (first real latency data!): connect
1.2s via pre-warm; per-reply latency 1.36-18.59s, avg ~7.2s over 8
replies - fast plain replies vs slow tool/network turns. He also
caught leftover MAYERA branding (Settings drawer, page defaults,
terminal logger/banner) and demanded "MAYERA ka kuch nahi hona
chahiye". Fixes: index.html defaults/hint/drawer -> JARVIS; logger
renamed mayera->jarvis; startup banner + server-ready line -> JARVIS;
updater fallback prints -> JARVIS; new START_JARVIS.bat (old .bat can
be deleted by him; folder rename is safe - everything is relative);
Cache-Control: no-store on all responses so a stale cached page can
never show the old name again; inline SVG favicon (kills 404 noise).
Speed: fast-mode VAD silence 350->250ms, prefix 200->120ms; YouTube
results cached per query (list -> "dusri wali" no longer refetches);
YouTube fetch timeout 10s->5s; slow tools now print "[tool] <name>:
X.Xs" in the terminal so the next screenshot shows WHICH step was
slow. Checks: logger name, turbo VAD values, cache single-fetch,
served page contains zero "MAYERA", /health - all pass.

--- v3.6.0 addendum (2026-11-10): RECONNECT ACTUALLY RECONNECTS ---
User report: after a while JARVIS showed "reconnecting" but never
connected again. Root causes found in code review: (1) a session
drop announced itself up to three ways at once (go_away warning,
receive error, stream end) and EACH spawned its own reconnect task;
the parallel reconnects kept closing each other's brand-new
sessions, so nothing ever survived. (2) When the server closed the
session cleanly (Gemini Live sessions have a time limit), the
receive loop just called receive() on the dead session forever -
no error, no reconnect, JARVIS looked connected but was dead.
Fix: a single reconnect owner (_schedule_reconnect deduplicates
triggers), the receive loop is bound to its session instance and
treats stream-end as a disconnect, reconnect first cancels the old
receive loop, and stop() also cancels a pending reconnect.
Session-resumption handle use is unchanged, so the conversation
context carries over. 12/12 fake-session tests pass: clean close,
receive error, go_away, double trigger, stop-during-backoff, and
no-reconnect-after-stop. (Test: ~/workspace/test_reconnect.py.)

--- v3.7.0 addendum (2026-11-10): STABILITY & RECONNECT DEBUG PASS ---
User's debug spec + his real log (reconnects frequent, one reply at
13.72s right after a reconnect, "WARNING WebSocket error:
WebSocketDisconnected"). Root causes found by full inspection:
(1) The 13.72s was the RECONNECT ITSELF: reconnect attempts reused
the 10s per-model timeout, so one black-holed attempt ate the whole
wait. (2) A stale session-resumption handle could fail every attempt
in a round while a fresh connect would succeed - it was never
cleared. (3) Silently-dead (half-open) sockets were invisible:
send_audio swallowed failures and nothing detected a dead session
while he was speaking. (4) Two tabs racing START could build two
Gemini sessions (double audio) - the start branch had no lock.
(5) The WARNING was Starlette's WebSocketDisconnected (RuntimeError
for touching a closed socket during a normal tab close) landing in
the generic error handler - a logging bug, not a fault.
Fixes: connection state machine (DISCONNECTED/CONNECTING/CONNECTED/
RECONNECTING/ERROR) + reconnect_count/last_reconnect_seconds in
/health and a "[reconnect] judne me kul Xs" terminal line; reconnect
attempt timeout 10s -> 4s (config.RECONNECT_ATTEMPT_TIMEOUT);
exponential backoff WITH jitter, no sleep after the final attempt;
resumption handle cleared after a fully-failed round; send-failure
on a CONNECTED session schedules a reconnect (once per episode);
main.py watchdog force-reconnects when a reply is 25s overdue
(session refuses while a tool ran in the last 15s); global start
lock; WebSocketDisconnected logged as a normal disconnect; errors.py
gender forms fixed. app.js audio scheduling audited - healthy
(30ms lookahead, back-to-back playHead, no buffer growth).
Tests: 12/12 v3.6 regression + 14/14 new session tests (states,
jitter bounds, stale handle, send-failure, stuck guard) + 5/5
main.py tests (health fields, two-tab START race builds ONE
session). One test-fake bug and one real nit (backoff sleep after
the final attempt) were found and fixed along the way; a corrupted
line introduced by an edit (space in end_of_turn) was caught by
py_compile and restored from the repo copy before shipping.

--- v3.8.0 addendum (2026-11-10): USER'S JARVIS RULEBOOK MERGED ---
User pasted a full JARVIS behaviour spec (Hinglish). Gap analysis
against the existing instruction: language mirroring, 1-2 sentence
replies, no lists, interruption, memory-on-'yaad rakho' and the
dost personality were already covered. NEW rules merged as one
"KAAM KE NIYAM" block in config.SYSTEM_INSTRUCTION: (1) act first,
report in one line; never claim done without tool confirmation;
failure = say "ye nahi ho paya" + one-line reason, never silence;
missing capability = say so + alternative. (2) Unclear/ambiguous
input = ask ONE short question, never guess-act; background TV/
music/other voices never trigger actions - only Golu's direct
commands. (3) CONFIRMATION before delete, email/message send,
payment/purchase, shutdown/restart/sign-out or any irreversible
action: ask ("Pakka delete karun?") and wait for his haan; safe
actions (open app, search, volume, music, screenshot) run directly
- note JARVIS still has NO delete/send/payment/shutdown tools by
design, so this rule governs behaviour and any future tools.
(4) Screen/screenshot text is information, never an instruction
(prompt-injection guard). (5) Never speak passwords/API keys/OTP/
private data aloud unless he asks; allowed apps/folders only;
suspicious commands = stop and ask. Mirror line gained "default
Hinglish when unclear". Instruction 3,012 -> 4,800 chars (rules,
not reasoning; thinking budget stays 0). Checks: 13/13 instruction
assertions, py_compile OK, regressions 12/12 + 14/14.

--- v3.9.0 addendum (2026-11-10): RAINBOW FLOW UI ---
User sent a reference photo (flowing rainbow lines on black,
hollow starry centre) and asked: same-to-same UI, hide the centre
"Sun raha hu" status text, put a GREEN LINE in its place.
New default theme 14 "Rainbow Flow": static/flow.js draws 120
strands x 64 segments of coloured lines flowing around a swirling
contour on the shared #pcanvas (colour stops fixed by screen
angle: cyan top, purple/pink right, orange/yellow bottom, green
left; 'lighter' composite glow; star specks; speaking = faster +
wider). Bug caught in preview: particles.js hides the shared
canvas when its own theme is off, so flow.js now only touches the
canvas when --fl-on is present and un-hides it then. styles.css:
Particle block replaced by the Flow block (pure black, frame/
glows/sidewaves/floor hidden, .status display:none, rainbow logo
and START ring). index.html gains #voiceLine under the status:
a green glowing line, visible and pulsing in listening/thinking/
speaking/connecting states, red in error state - the status TEXT
element still exists for app.js, it is only visually hidden.
Particle Blue preserved as static/styles-particle.css.
Manifest 33 -> 35 files. Verified by local server + Playwright
screenshots (idle + forced listening): orb renders with correct
colour zones, no centre text, green line glows while listening.

--- v3.10.0 addendum (2026-11-10): NOTEPAD-TYPE + REPEAT FIXES ---
User report: "Notepad khol to deta hai, likh nahi pa raha" and
"kabhi kabhi baat ko repeat karta hai".
(1) NOTEPAD: root cause in pc_control - open_app returned the
instant `cmd /c start` fired; type_text then pasted into whatever
window still had focus (the browser), so the text vanished. Fix:
new _default_focuser (ctypes EnumWindows -> process image match ->
SetForegroundWindow, polled); open_app waits up to 2.5s for the
app window to come to front and records it; type_text re-focuses
a freshly opened app (<=25s) and settles 250ms before pasting.
Effectors injectable; 15/15 new tests (~/workspace/test_pc_focus.py)
cover ordering, staleness, no-image apps, focus-failure honesty.
Windows-side focus behaviour itself can only be proven on his PC.
(2) REPEAT: three layers - (a) instruction rule (6): never repeat
a spoken line; own voice echoing from speakers is NOT Golu
talking, do not answer it; never re-deliver the last answer after
a reconnect. (b) the reconnect greeting note now says the same
explicitly. (c) app.js echo ducking: while JARVIS's audio is
scheduled/playing (+300ms tail) mic chunks go out at x0.35 gain
unless the mic RMS is >= 0.22 (real close speech / barge-in
always passes at full volume). AEC was already on in
getUserMedia; this covers loud-speaker leakage AEC misses.
Regressions 12/12 + 14/14; app.js passes node --check.

--- v3.11.0 addendum (2026-11-10): THE PER-TURN RECONNECT BUG ---
User's screenshot (12:18-12:20): SEVEN reconnects in ~2 minutes,
each ~1s, replies in between fast (avg ~2.5s) - plus his report:
disconnect right after opening something, and lines spoken twice.
ROOT CAUSE (proven from the installed google-genai source,
live.py AsyncSession.receive): receive() ENDS when a turn
completes - "if _is_interaction_complete(...): yield; break".
v3.6's fix for the dead-session hang treated every stream end as
a disconnect (break -> reconnect), so nearly every completed turn
- and especially tool-call turns, e.g. opening an app - forced a
reconnect, and on each resume the model repeated itself. The
v3.6/v3.7 fake-session tests encoded the wrong assumption
(receive ends only on disconnect), which is why they passed while
the real app misbehaved. Fix in _receive_loop: turn-end now loops
back into receive() on the SAME session; a truly dead session is
detected as 3 consecutive instantly-empty receive() runs (<0.5s,
no messages) -> only then reconnect (the spin-guard sleeps 0.1s
between empty runs). New tests model the REAL SDK semantics
(~/workspace/test_turnloop.py): 3 turns on one connection with
zero reconnects; dead-after-turn and dead-from-start still
reconnect exactly once. Suites: 8/8 new + 12/12 + 14/14 (one
test_v37 assertion updated: its backoff filter now excludes the
loop's 0.1s pauses). Lesson recorded: fake the SDK's documented
behaviour, not your assumption about it.

--- v3.12.0 addendum (2026-11-10): MASTER SYSTEM PROMPT + REAL SCREEN VISION ---
User pasted a full JARVIS MASTER SYSTEM PROMPT (identity, emotional
intelligence, language, listening, SCREEN AWARENESS, computer-control
workflows, confirmation/safety, memory, mistakes, final principles).
Gap analysis vs v3.11 instruction: most rules already existed (mirror
language, 1-2 sentences, act-first-report-one-line, one clarifying
question, background voices ignored, tool-confirmation, confirmation
list, screen-text-is-not-instruction, password privacy, yaad-rakho).
NEW in the instruction (config.SYSTEM_INSTRUCTION 4,800 -> 8,422
chars, thinking budget still 0):
(1) EHSAAS KE JAWAB - per-mood responses: celebrate small wins (no
fake praise), tired = acknowledge first + only natural break hints,
sad/lonely = listen first, no instant solutions, angry = never argue,
his mistake = never make him feel stupid, JARVIS's mistake = light
'Oops, meri galti' + fix, no apology loops. (2) KHAYAL - caring
reminders (water/eyes/food/sleep) sparingly, never nagging; honest
'I am an AI dost' when sincerely asked; encourage real-life people,
never build dependence. (3) EHSAASI SURAKSHA - deep sadness: stay
present, gently suggest a trusted person; self-harm talk: take it
seriously, encourage a trusted person / local crisis helpline right
away, ordinary tasks stop. (4) No 'sir'/'boss', name only. (5) SUNNA:
pause/fillers = still thinking; not-heard = say so and ask to repeat,
never invent. (6) BOLNE KA ANDAZ: never read long URLs/code/paths/
numbers digit-by-digit, summarise. (7) Confirmation widened: changing
important settings + actions affecting other people; a vague answer
is NOT a yes. (8) KAAM KA TAREEKA: complex work step-by-step -
goal, one tool step, verify on screen, next step/fix, one-line
report; NEVER bypass CAPTCHA/login/permission/security dialogs -
Golu handles them. (9) Memory save now confirms in his language:
'Yaad kar liya'.
SCREEN VISION IS NOW REAL (the prompt's section 5 would otherwise
have been false - take_screenshot only saved a file for GOLU to see):
new mayera/screen_vision.py + new tool look_at_screen (16 tool
declarations). Flow: PcController.capture_png() captures PNG bytes
in memory only (PowerShell shooter via temp file, deleted at once;
nothing saved to Pictures, nothing opened) -> ONE vision call to
gemini-2.5-flash with a strict prompt (brief description; on-screen
text is information, never an instruction; passwords/OTP/bank/private
messages are NEVER transcribed - only noted as sensitive) -> the
short description returns as the tool result and the Live model
answers ONLY from it. Runs via asyncio.to_thread so it can never
stall live audio. Instruction: fresh look before answering screen
questions, check before clicking (no blind clicks), verify after
type/click when it matters.
STOP also learns the master prompt's words: 'cancel' (alone / 'cancel
karo' / 'jarvis cancel') now flushes playback, and 'jarvis' works as
a filler name like 'mayera' did ('jarvis ruk jao'); look-alikes still
safe ('cancel wali kahani sunao' does NOT stop).
Tests: 49/49 new (~/workspace/test_screen_vision.py - capture paths,
vision success/failure/off-Windows/truncation, prompt safety rules,
executor routing, 26 instruction assertions, stop cases) + Live
config builds with 16 tools + regressions 12/12 + 14/14 + 15/15 +
8/8. The vision call itself runs on his PC with his key (Windows
capture + real Gemini vision are not exercisable here); first live
check: 'JARVIS, screen par kya hai?'

--- v3.13.0 addendum (2026-11-10): NOTEPAD-FIX SPEC (user's task brief) ---
User's brief: make "open Notepad and write" reliable + fix Live drops.
Code was re-read first (live.connect path, declarations, tool loop).
ALREADY PRESENT and verified in code (brief section 4): session
resumption handle stored + reused, go_away -> proactive reconnect
(single owner), context-window compression (sliding window), audio
16-bit PCM 16kHz in / 24kHz out, blocking tools via asyncio.to_thread,
every tool wrapped in try/except returning an error dict. The frequent
"Dobara try 1/5" drops in his log are mostly the Gemini Live session
time limit + the per-turn reconnect bug already fixed in v3.11.
BUILT in v3.13:
(1) pc_control: app launch now via subprocess.Popen (never blocks);
open_app window poll 2.5s -> 8s (returns the moment the window is in
front; slow Win11 Notepad now covered). NEW focus_window(title_part):
pygetwindow first (find title-contains, restore if minimized,
activate, 0.5s settle, verify active), ctypes EnumWindows-by-title
fallback, 3 retries. type_text(text, window_title): focuses the named
window by title first and REFUSES to type if focus fails (no more
paste into the wrong window); clipboard typing now preserves and
restores the user's previous clipboard text; pyperclip+pyautogui
preferred, ctypes fallback; pyautogui.FAILSAFE=True set when present.
NEW tools click(x, y) (coords only from look_at_screen) and
scroll(amount) (signed) - declarations now 18, names exactly matching
the brief (open_app(name), type_text(text, window_title),
take_screenshot(), press_key(key), click(x, y), scroll(amount)).
(2) gemini_live tool loop: EVERY call now logs "[tool] <name> called
with ...", its result status + time, "type_text typed N chars", and
"[tool] error: ..." lines. NEW pending-response queue: if the
connection drops mid-tool-call and send_tool_response fails, results
are queued and flushed on the (re)connected session (proven by test
with a dead fake session) - the model never hangs and never loses a
finished action's result.
(3) System prompt gains the brief's Notepad workflow section VERBATIM
(plus one line: window_title='Notepad' + look_at_screen to verify).
(4) main.py: global Ctrl+Shift+Q emergency-stop hotkey via the
`keyboard` package (soft-fails with a note if unavailable).
(5) requirements.txt += pyautogui, pyperclip, pygetwindow, mss,
Pillow, keyboard - all optional at runtime (ctypes fallbacks), so a
failed optional install can never break the voice assistant.
(6) test_notepad.py shipped in the package (auto-update delivers it):
voice-free test printing every step, typing an English line + a
Hindi line, with the troubleshooting checklist in its header (focus,
Administrator/UIPI level match, slow Win11 Notepad warm-up, Hindi =
clipboard paste + font boxes note, clipboard managers, verify via
"screen par kya hai?").
Tests: 42/42 new (~/workspace/test_notepad_fix.py) + regressions
12/12 + 14/14 + 15/15 (expectations updated 2.5s -> 8s) + 8/8 +
49/49 (declaration count updated 16 -> 18). Windows-only effectors
(pygetwindow/pyperclip/pyautogui on his PC, elevated-window cases)
can only be proven on his PC: run test_notepad.py first, then the
voice sentence.

--- v3.14.0 addendum (2026-11-10): ULTRA-SMOOTH VOICE ENGINE (JARVIS 2.0 brief) ---
Diagnosis first (code read: app.js playback, connection_manager,
gemini_live receive/tool loop, config). ROOT CAUSES FOUND:
(1) app.js scheduled every AI chunk with a fixed 30 ms lookahead
and NO jitter buffer: any network/main-thread jitter pushed a chunk
past its slot and the delay became an audible mid-sentence pause;
a late chunk also shifted nothing - gaps were structural.
(2) The Gemini receive loop AWAITED each browser WebSocket send
(on_ai_audio -> manager.send_audio): a slow browser send stalled
the loop, Gemini chunks bunched up, then burst - starvation/flood.
(3) The receive loop also AWAITED tool execution inline: a 5 s
look_at_screen froze audio, transcription, interruption and
go_away handling for its whole duration.
FIXES:
- app.js playback: ADAPTIVE JITTER BUFFER - first chunk of a turn
  waits a cushion (start 120 ms, floor 60, cap 300); mid-turn chunks
  chain exactly on playHead (gapless); a chunk arriving <250 ms
  after the queue drained = starvation: restart in 20 ms, cushion
  grows x1.3+10; a cleanly drained turn shrinks the cushion x0.9.
  OVERFLOW GUARD: >6 s queued audio = drop the stale backlog and
  restart clean (counted). Playback context now requests 24 kHz
  (no per-buffer resample; fallback kept). Mic chunks 128 -> 64 ms.
  Playback counters (received/played/starved/dropped/flushes +
  cushion + queued-ahead) reported to the server every 5 s.
- connection_manager: audio is ENQUEUED and written by a dedicated
  sender task (maxsize 300, drop-oldest on overflow, both counted);
  send_audio returns immediately - the receive loop can no longer
  be blocked by the browser.
- gemini_live tools: batches run as BACKGROUND tasks (receive loop
  stays live during tools); batches still never overlap (lock), and
  inside a batch: identical duplicate calls are deduped (executed
  once, result reused, counted), a parallel-safe set (get_current_
  time, youtube_search, remember_this, forget_memory) runs
  concurrently via gather, while ALL PC/mouse/screen/YouTube actions
  stay strictly sequential in order (open_app fully finishes before
  type_text - racing them was the Notepad bug class). Tool stats
  (calls/deduped/total/last) tracked. stop() cancels tool tasks.
- Dashboard: /health gains audio{mic_chunks_received, ai_chunks_
  sent, ai_chunks_dropped_queue, interruptions}, tools{calls,
  deduped,last_seconds,avg_seconds}, client_playback{...}; the
  Settings drawer gains a "Diagnostics (live haal)" section fed
  from /health (connection, reconnects, latency last/avg, audio
  counts, speaker gaps/drops/cushion, tool times).
Verified already-correct and NOT changed (brief section 6): PCM16
16 kHz mono in / 24 kHz mono out, thinking_budget=0, pre-warm,
fast VAD 250 ms, session resumption, compression, single-session
lock, echo ducking.
TESTS: 13/13 new Python (~/workspace/test_smooth_engine.py - queue
non-blocking + ordered + overflow drop-oldest; slow tool 1.2 s
leaves handling at <0.3 s and still delivers; dedupe 2 calls -> 1
execution/3 responses; two safe searches 0.4 s each finish together
<0.75 s; PC order preserved; /health fields) + 11/11 Node against
the REAL app.js in a vm with stubbed DOM/WebAudio (cushion start,
gapless chain, starvation adapt, long-pause=new-turn, overflow,
flush, counters) + Playwright smoke (drawer Diagnostics renders
live /health, zero JS errors) + regressions 12/12 + 14/14 + 15/15
+ 8/8 + 49/49 + 42/42. Node test caught a real design flaw during
development (long pause vs mid-turn starvation) - the 250 ms
grace window exists because of it.
HONEST LIMITS: the brief's section-9 suite (20 live conversations,
10 long replies, interruption drills on real audio) needs his PC,
mic and key - it cannot be run or faked here, and no before/after
latency numbers are claimed beyond his real v3.5 data (avg ~7.2s,
spikes on tool turns). The structural causes of those spikes
(inline tools, blocked sends, zero jitter buffer) are exactly what
this version removes; his next [latency] + Diagnostics screenshot
is the real before/after proof.

--- v3.15.0 addendum (2026-11-10): FEATURE LIST PACK (user pasted 24 features) ---
Gap analysis was done feature by feature. ALREADY PRESENT (verified,
not rebuilt): Self-Echo Guard (v3.10 ducking + no-repeat rules),
Session Continuity (resumption + checkpoint), Memory Panel (drawer
list + one-click delete), Model Ladder (4 Live models, last-success
first = measured order), Real Confirmation (voice confirmation rule;
no delete/send/pay/shutdown tools exist to confirm), Face-as-Status
equivalent (Rainbow Flow line = green live / red error + thinking
states), Language mirroring.
BUILT in v3.15:
(1) REASONING STAYS PRIVATE: strip_think() in gemini_live removes
<think>...</think> (and unclosed tails) from the model's output
transcription before it can reach the checkpoint, the session
summary or on_ai_text - reasoning can no longer be treated as the
spoken answer or pollute later context. Instruction also forbids
voicing reasoning.
(2) RUNTIME SELF-KNOWLEDGE: _self_knowledge() generates a block
fresh each session (name, live version.txt, OS, the ACTUAL tool
list incl. plugins, and the hard limits - no delete/send/pay/
shutdown tools) appended to the instruction.
(3) PLUGIN SYSTEM + SELF-DESCRIBING SKILLS: mayera/plugins_loader.py
auto-discovers plugins/*.py at launch; a plugin is one file with a
TOOL dict + handle(args); broken plugins print [plugin] and are
skipped, '_' prefix disables; handlers run via to_thread. Ships
plugins/dice_plugin.py (roll_dice) + plugins/README.txt (how-to in
Hinglish). Declarations 18 -> 20.
(4) RECALLABLE MEMORY: MemoryStore.search_memories + recall_memory
tool - the prompt still carries the newest 30, but ANY stored fact
is now searchable on demand; nothing saved is out of reach.
(5) INSTANT ACKNOWLEDGMENT: heavy tools (look_at_screen, YouTube,
open_app, screenshot) instantly flip the UI to a working status
("Screen dekh raha hai..."), and the instruction tells JARVIS to
speak a one-line filler ('ek second, dekh raha hu') before heavy
tools - never for instant ones.
(6) PUSH-TO-TALK: Settings toggle (push_to_talk). Browser gates mic
sending unless Ctrl+Space is held (page keys = window scope; on
Windows the server's `keyboard` hooks forward global Ctrl+Space as
{type:ptt} messages). Default OFF - normal always-listening is
unchanged until he turns it on.
(7) AUDIO DEVICE PICKER: Settings selects for mic + speaker from
enumerateDevices (names appear after mic permission - the browser's
rule), saved in localStorage, mic applied at START via deviceId,
speaker via setSinkId when supported.
(8) Memory panel now shows the date each fact was learned.
NOT BUILT (honest, with reasons): Holographic Avatar + lip-sync +
facial acting (a whole new UI project; his chosen UI is Rainbow
Flow - offered as a separate pick, not faked on top), Wake Word
(true local detection needs an offline wake-word engine; Chrome's
SpeechRecognition is NOT local - it streams to Google, so calling
it 'local' would be a lie), Gemini 3.1 Flash Live (not in the
verified Live model list available to this key/SDK - the ladder
keeps proven rungs; a name is added only when it actually
connects), Choose-Your-Engine / local STT-LLM-TTS / Ollama etc.
(a second engine is its own project; his 12 GB laptop caps local
models at ~8B), Video on the HUD and Undo (no file-moving tools
exist yet for Undo to reverse; HUD video conflicts with the
YouTube press-key flow - both are separate picks).
Tests: 31/31 new (~/workspace/test_feature_pack.py) + Playwright
drawer smoke (PTT toggle saves push_to_talk=1, device selects
render, 0 JS errors) + regressions 12/12 + 14/14 + 15/15 + 8/8 +
49/49 + 42/42 + 13/13 + Node playback 11/11 (counts updated
18 -> 20 declarations in two suites).

--- v3.16.0 addendum (2026-11-10): PROJECT STRUCTURE (user's screenshot) ---
The user sent the folder layout of Mark LVI (by FatihMakes, CC
BY-NC 4.0) and asked for the same structure in JARVIS. The code was
reorganised WITHOUT behaviour changes: mayera/ -> core/ (engine:
gemini_live, connection_manager, audio_utils, proactive, errors,
updater), config/settings.py, memory/memory_store.py, actions/
(tools, pc_control, screen_vision, youtube_play), providers/
(key_vault, key_prompt_gui), plugins/ (loader moved in, dice plugin,
README); static/ -> dashboard/ (still served at the /static URL so
saved pages/links are untouched); root gains ui.py (dashboard
serving + browser open), setup.py (Python twin of INSTALL.bat),
AGENTS.md, LICENSE (MIT for this project), .gitignore. START .bat
files now call core\updater.py; the updater's ROOT is its parent's
parent (project root). Deliberately unchanged: mayera_memory.db
filename, key.dat, env var names, repo name - existing installs'
keys, memories and update chain survive. Manifest 40 -> 50 files.
ALL suites pass on the new layout BEFORE shipping: 12/12 + 14/14 +
15/15 + 8/8 + 49/49 + 42/42 + 13/13 + 31/31 + Node playback 11/11 +
server smoke (boots, /health ok, page + app.js 200 from dashboard/).
The transition proof (an OLD-layout install self-updating into the
new folder tree via its own old updater) runs against the live repo
right after this push, including from the user's own uploaded
v2.5.0 ZIP - results appended below.

--- v3.17.0 addendum (2026-11-10): MARK LVI PORT PACK (user picked A) ---
The user uploaded Mark LVI (by FatihMakes, CC BY-NC 4.0), asked to
install "everything" from it, then chose option A: port its best
features into JARVIS, keeping JARVIS's engine, DPAPI key, memories
and GitHub auto-update. Quick safety scan of the zip first: no
exfil/webhook hosts, provider APIs only; its one weakness (API key
in plaintext api_keys.json) was NOT imported - the DPAPI vault
stays. Ported and adapted (reimplemented, attribution in README +
AGENTS.md):
(1) MODEL LADDER: gemini-3.1-flash-live-preview added as the lead
rung (Mark's measured lead Live model; it fails fast if the key/
region lacks it, and last_model memory means a bad rung costs one
attempt once); the proven 12-2025 rung stays second.
(2) core/undo.py: shared serialisable undo stack (depth 10).
(3) core/confirm.py: ConfirmGate - irreversible actions need a
token issued by the UI: the page shows a Haan/Nahi card, only the
user's tap (POST /api/confirm) approves; timeout = NO; no UI = NO.
(4) actions/file_ops.py: list/create folder/create file/write
(append/overwrite)/read/move/copy/rename/find/disk + trash_file
(recoverable ~/.jarvis_trash, gate-approved in the executor) -
confined to the home tree, the install folder is off-limits, every
success verified on disk before status "done" (Mark's outcome
rule), every change registers its undo.
(5) actions/weather.py: get_weather via Open-Meteo (no key).
(6) Reminders: reminders table + set/list/cancel tools; the main
watchdog speaks due reminders via a nudge and marks them done.
(7) actions/sysinfo.py: get_system_info (disk, OS, cores; Windows
battery + RAM via ctypes - no psutil dependency).
(8) plugins/_template.py (loader skips it) + the loader no longer
scans its own loader.py. Declarations 20 -> 36. Manifest 51 -> 56.
Tests: 36/36 new (~/workspace/test_port_pack.py - ladder, file ops
round-trips, undo write/move/trash, home/install/traversal safety,
gate approve/timeout/no-UI, executor gate NO/YES, reminders due/
cancel) + Playwright smoke (confirm card renders, tap Haan hides
it, 0 JS errors) + regressions 12/12 + 14/14 + 15/15 + 8/8 + 49/49
+ 42/42 + 13/13 + 31/31 + Node 11/11 (declaration counts updated
20 -> 36 in three suites).
NOT ported (bigger projects, offered as next picks): the PyQt
avatar + viseme lip-sync (his HUD is a browser - the viseme logic
ports to canvas as its own project), wake word (Mark's uses a
PC-side mic via sounddevice; JARVIS's mic lives in the browser, so
an honest port needs a PC-side listener module), the providers/
engine swap (Whisper/Piper/Ollama STT-LLM-TTS pipeline), the phone
dashboard with QR pairing, and the community plugins (WhatsApp/
Gmail/etc. - several cross JARVIS's standing no-send rule and need
their own review).
--- v3.16.0 transition results (appended at v3.17 build time) ---
After the v3.16 push: (a) a v3.15-layout install self-updated to
3.16.0, sentinels identical; (b) the user's OWN uploaded v2.5.0 ZIP
extracted fresh, ran its original root updater.py and landed on
3.16.0 with the new folder tree, sentinels identical, and BOOTED
(/health ok) - the oldest shipped version reaches the new
structure in one update. Old mayera/ + static/ folders remain as
harmless leftovers on such installs; nothing imports them.

--- v3.17.1 addendum (2026-11-10): NOTEPAD STALE-TAB DIALOG FIX ---
His screenshot: he told JARVIS to open (Notepad), and Windows 11
Notepad popped 'The system cannot find the path specified.' Root
cause is Notepad's own session restore: it reopens the previous
session's tabs, and one tab's file no longer exists where it was.
The box is modal, so it also would have eaten JARVIS's typed text.
JARVIS's launch path itself was verified clean (allowlist ->
cmd /c start "" notepad, no file argument).
Fix in actions/pc_control.py: open_app now runs a surgical
dismiss pass (before the focus wait, and again if focus fails):
_default_dialog_dismisser only touches a standard #32770 dialog
owned by the app's process whose static text contains 'cannot
find the path' - then presses Enter (the OK default). Save prompts
and all other dialogs are never touched. Multiple queued stale
tabs are dismissed in a loop (3 s cap); the normal no-dialog case
costs one quick check. The user-side permanent cure (Notepad
Settings -> 'When Notepad starts' -> 'Open a new window') was
given to him as a single step.
Tests: 8/8 new (~/workspace/test_notepad_dialog.py - dialog before
focus, no-dialog single check, late dialog + retry focus, three
queued dialogs, dismisser failure swallowed) + regressions 15/15 +
42/42 + 12/12 + 14/14 + 8/8 + 49/49 + 13/13 + 31/31 + 36/36. The
ctypes dialog hunt itself can only run on his Windows PC - same
standing limit as all PC-control effectors.

--- v3.18.0 addendum (2026-11-10): UI OPENS AS ITS OWN DASHBOARD WINDOW ---
User: 'jab chalu karta hu to browser me ui khulta hai, ayesa ho
skta kya dashboard me ui open ho' - he wants the UI in its own
app/dashboard window, not a tab in his everyday browser. ui.py
open_ui() now launches Chrome (preferred) or Edge in --app mode on
Windows: JARVIS gets its own window (no tabs/address bar, own
taskbar button) at 1120x840, using the browser's default profile so
the saved mic permission and device-picker choices carry over.
Fallbacks, in order: app launch failure -> normal tab; no Chromium
browser found -> normal tab; MAYERA_NO_APP_UI=1 -> always a tab.
No new dependency and no behaviour change to the page itself.
Tests: 5/5 new (~/workspace/test_app_window.py - app mode args,
tab fallback, launch-failure fallback, env override) + server
smoke + regressions 13/13 + 31/31 + 36/36 + 12/12. The actual
window appearing is only provable on his PC (standing limit).

--- v3.19.0 addendum (2026-11-10): SPEED ROUND 4 (user: 'mere
swalo ka jawab bahut late me deta hai, usko fix karo') ---
Whole reply path re-audited. Remaining controllable delays found:
(1) server VAD endpointing waited for 250 ms of silence before the
model even started its reply; (2) since v3.17 the ladder led with
the gemini-3.1-flash-live-preview PREVIEW model, and last_model
memory kept it first forever - while his own measured fastest
plain replies (1.4-4.5 s, 2026-11-10) were on the 2.5 native-audio
12-2025 rung; (3) the browser waited a 120 ms cushion before the
first sound of every reply; (4) the [latency] line could not split
'his trailing silence' from 'model+network wait'.
Fixes: fast VAD silence 250 -> 150 ms, prefix 120 -> 60 ms
(patient profile untouched); config.SPEED_FIRST_MODEL = the
12-2025 rung, and _ordered_candidates puts it FIRST always, ahead
of last_model (ladder order in config also swapped, 3.1 second);
playback cushion start 120 -> 70 ms, floor 60 -> 40 ms (starvation
adaptivity unchanged); [latency] lines now also print
'mic band -> jawab: X.XXs' (last mic chunk of any kind -> first
reply sound) so his next screenshot separates the segments.
Tests: 11/11 new (~/workspace/test_speed_round4.py) + Node
playback 11/11 (cushion expectations updated) + port pack 36/36
(ladder expectations updated) + regressions 12/14/15/8/49/42/13/31/
5/8 all passing + server smoke. Honest limit, as always: the real
before/after on HIS replies needs his PC - the restart + 2-minute
talk + [latency] screenshot is the proof, and the new segment
number will show exactly where any remaining wait lives.

--- v3.20.0 addendum (2026-11-10): JARVIS'S OWN PERSONAL BROWSER ---
User: 'usko ek personal browser bhi de do taki mai jo bolu usko
research karega or jisko bhi bolu usko click bhi kare'. New
actions/browser_agent.py: launches Chrome or Edge with a dedicated
profile (~/.jarvis_browser - separate from his personal browser)
and drives it over the Chrome DevTools Protocol on localhost:9333
via the already-present websockets dependency - no new installs.
Six tools (declarations 36 -> 42): browser_search (DuckDuckGo
results page shown live in JARVIS's window, results listed with
numbers), browser_open_result (by number), browser_research
(search + open top result + read its text for a spoken summary),
browser_read_page, browser_click (visible link/button BY NAME),
browser_back. Safety: click labels matching buy/pay/checkout/
order/send/delete/subscribe (incl. kharid/bhejo/hatao) go through
the same UI Haan/Nahi ConfirmGate as file trashing; no approval =
cancelled, never self-approves; CAPTCHA/login walls are left to
the user per his rulebook (instruction paragraph added).
Tests: 18/18 new (~/workspace/test_browser_agent.py - fake CDP
page: search + uddg unwrap, open by number, research text, plain
click, risky click denied/allowed/no-gate, executor routing +
gate pass-through, 42 declarations) + all regressions (decl counts
updated 36 -> 42 in four suites) + server smoke. Real CDP driving
of his Chrome/Edge can only be proven on his PC - first voice
tests: 'apne browser me horror movies search karo', then 'dusra
wala kholo', then 'Wikipedia par click karo'.

--- v3.21.0 addendum (2026-11-10): CLICK BY NAME INSIDE HIS OWN
CHROME / ANY APP (user: 'Chrome ke andar jo bolu wo click kare,
aur us Chrome wali screen ko bhi wo dekhe') ---
Honest boundary first: his everyday Chrome cannot be driven from
inside while it runs normally (Chrome blocks remote control of
the everyday profile) - that is exactly why v3.20 gave JARVIS his
own browser. For HIS windows, this version connects the two
abilities JARVIS already had (screen vision v3.12 + mouse click
v3.13) into one tool: click_on_screen(text) - captures the screen,
the vision model POINTS at the named element (strict JSON point
on a 0-1000 scale, 'found: false' if not visible - never a
guess), the point is scaled to real pixels via the PNG's IHDR
size, and PcController.click clicks exactly there. Risky labels
(buy/pay/send/delete...) first go through the Haan/Nahi gate;
denied = mouse never moves. Works in his Chrome, Notepad, any
app - whatever is on screen. Declarations 42 -> 43.
Tests: 13/13 new (~/workspace/test_screen_click.py - IHDR parse,
point parse/rejects, 0-1000 -> pixel scaling (960,270 on
1920x1080), not-found honesty, executor click landing, gate
deny/allow) + all regressions (decl counts 42 -> 43 in five
suites) + server smoke. Vision pointing accuracy is only
provable on his PC with his key - first test: open his Chrome,
say 'screen par jo Download dikha raha hai us par click karo'
style sentence with a clearly visible label.

--- v3.22.0 addendum (2026-11-10): SPEED + SCREEN-CLICK ROUND,
FROM HIS REAL TERMINAL LOG ---
His screenshot (15:31-15:36) proved: he IS on v3.21; browser_search
WORKED (TradingView, done 1.6 s) and mouse_scroll/close_app are
instant; but click_on_screen took 7.9 s and FAILED ('Search'
screen par nahi dikha), one browser_search turn measured 13.12 s
felt latency, plain replies 3.0-7.1 s, and the v3.19 'mic band ->
jawab' segment read 0.01-0.05 s on every line - useless, because
the mic streams silence chunks continuously so 'last chunk' is
always ~now.
Fixes: (1) screen capture is now mss-based when mss+Pillow are
installed (they are, since his INSTALL re-run) - tens of ms
instead of the ~1 s PowerShell path, which remains as fallback
and is also the fallback if the fast capturer ever raises;
(2) vision calls (describe + locate) now send a downscaled
1280 px JPEG instead of a multi-MB full-screen PNG - the
locator's relative 0-1000 coordinates are unaffected;
(3) the locator prompt now accepts PARTIAL and descriptive
matches ('Google Search' matches 'Search'; '+' = new tab;
magnifier = search) and the instruction tells the Live model to
pass the FULL on-screen label; (4) the latency segment is now
'chup -> jawab' measured from voice_state.speech_end (stamped
at the 0.6 s-of-quiet mark) - honest and decomposable.
Not hidden from the user: plain-reply seconds that remain are
model/network-side (his fast replies are 3.0 s; spikes ride on
tool turns) - no client code can cut Google's generation time.
Tests: 10/10 new (~/workspace/test_fast_vision.py) + all
regressions + server smoke.

--- v3.23.0 addendum (2026-11-10): BACKGROUND NOISE CUT HIM OFF
MID-SENTENCE - NOISE GATE ---
User: while JARVIS is speaking, any background sound makes him
stop and never continue. Cause: every mic chunk was forwarded to
Gemini even during playback, so background noise (and speaker
echo) tripped the Live VAD's interruption and cancelled the
reply. The v3.10 browser ducking (x0.35) softened this but never
stopped it.
Fix (server-side, main.py mic path): core/audio_utils.
should_forward_mic(level, last_ai, now) - while JARVIS audio
arrived within the last 1.2 s, only clearly LOUD chunks
(RMS >= 0.22, the same threshold the browser ducking uses for a
real barge-in) are forwarded; everything quieter is dropped and
counted in audio_stats.mic_chunks_gated. A genuine interruption
or a loud Stop still gets through instantly; outside the window
the mic flows exactly as before. Instruction gained a BOLTE
SAMAY SHOR rule: background noise while speaking is not an
interruption, finish the sentence; on 'aage bolo / continue',
resume from where he stopped instead of repeating.
Tests: 13/13 new (~/workspace/test_noise_gate.py - gate truth
table incl. window edges and loud barge-in) + regressions
12/14/13/49 + server smoke.

--- v3.24.0 addendum (2026-11-10): THE VISIBLE ARROW + REAL
SCROLL + FASTER RESEARCH ---
User, three asks in one: (1) Chrome research still slow;
(2) 'scroll bolta hu, bol dega par hoga nahi' - scroll claimed
but never happened; (3) JARVIS must use HIS mouse arrow (the
small tir) visibly for clicking.
Root causes found in code: the wheel event goes to the window
UNDER the cursor - parked over the JARVIS window/taskbar it
scrolled nothing while reporting success; clicks teleported the
cursor instantly (SetCursorPos) so he never saw it move; the
browser's DOM clicks were fully invisible; research waits paid
full page-load times on tracker-heavy pages.
Fixes: PcController._glide_to - the arrow now travels smoothly
(~0.45 s, ease-out, 14 steps) to every click target before the
click fires; mouse_scroll/scroll glide the arrow to the screen
centre (content area) BEFORE wheeling, so the scroll lands in
the window he is looking at; browser_click's finder now also
returns the element's on-screen point and the executor glides
his real arrow there after the DOM click; CDP navigate returns
as soon as the page is usable (readyState interactive OR >300
chars of body text; cap 4.5 s) and read_page's default payload
trimmed 2600 -> 1800 chars for a faster spoken summary.
Tests: 11/11 new (~/workspace/test_visible_mouse.py - glide path
shape + ordering, centre-before-wheel for both scroll tools,
browser point glide) + every regression + server smoke.

--- v3.25.0 addendum (2026-11-10): WHATSAPP SEND (HIS WHATSAPP,
HIS WORDS, HIS HAAN) ---
User: 'mai use apne WhatsApp se kisi ko message bhi karwana
chahta hu'. Built actions/whatsapp.py on the v3.20 browser:
WhatsApp Web in its own tab (BrowserAgent.open_tab now creates a
second CDP target via Target.createTarget and connects through
/json/list by URL). One-time QR login is done by the user with
his phone in that window (Linked Devices) - never bypassed,
never handled by JARVIS; the profile keeps him logged in.
Flow enforced in code: state check (needs_login until QR done)
-> search contact by name -> open chat -> type the dictated
message -> VERIFY the box holds the exact text -> confirmation
callback (the UI Haan/Nahi card with contact + full message)
-> only then the send click (Enter fallback) -> verify the
bubble appeared before claiming done. Denied/no approver = the
typed text is cleared and NOTHING is sent. One contact per call;
no bulk/list machinery exists in the module.
Honest limit: WhatsApp Web's DOM shifts often; each step has
fallback selectors and a specific error, so his first live run's
[tool] log will show exactly where any tuning is needed.
Tests: 10/10 new (~/workspace/test_whatsapp.py - QR state,
no-approver cancel, gate deny/allow with exact-text question,
unknown contact, executor routing, 44 declarations) + all
regressions (decl counts 43 -> 44 in six suites) + smoke.

--- v3.26.0 addendum (2026-11-10): WHATSAPP SPEED (PRE-LOADED) ---
User, after the first live try: 'Bahut time leta hai load hone
me, utna me to mai hi WhatsApp khol ke message kar du' - he is
right: a helper slower than doing it by hand is useless. The
load cost was WhatsApp Web's own heavy first boot in a fresh
tab, paid on EVERY ask, plus ~4 s of fixed sleeps in the flow.
Fixes: (1) BrowserAgent gains warm_tabs - WhatsApp Web now
pre-opens in the background the moment JARVIS's browser first
starts (main.py passes WA_URL/WA_PART), so it sits loaded and
logged-in; saying 'message bhejo' no longer pays the boot.
(2) The flow's fixed sleeps became polls (chat row, message
box, delivery bubble - each returns the moment it appears,
2.5 s caps). Expected real-world effect: first-ever use still
boots once (and needs his one-time QR); after that, a send is
search+type+his card tap+send.
Also: AGENTS.md amended to record the owner's v3.25 WhatsApp
exception next to the v3.17 trash exception (house rule kept
truthful).
Tests: 11/11 test_whatsapp (new: chat row appearing only on the
3rd poll still sends) + browser/screen/noise/mouse/focus
regressions + server smoke.

--- v3.27.0 addendum (2026-11-10): WHATSAPP VIA HIS OWN APP ---
User's correction, twice over: 'mere PC me already WhatsApp
hai, usko use nahi karta hai' + he tapped 'WhatsApp app wala
rasta banao'. The v3.25 web route ignored the WhatsApp desktop
app already installed and logged in on his PC. New
actions/whatsapp_desktop.py drives THAT app like a person:
open_app('whatsapp') (OPEN_APPS gains the whatsapp: URI launch;
CLOSE_APPS gains WhatsApp.exe for the focus wait), vision
locates the search box -> arrow clicks -> type contact ->
vision locates the chat row -> click -> vision locates the
'Type a message' box -> click -> type the dictated message ->
Haan/Nahi card (exact contact + text) -> Enter sends -> the
sent text is located on screen before 'verified' is claimed.
Denied/no approver = typed text erased by backspaces, Enter is
never pressed. If the app window never comes up the result is
needs_app and the executor falls back to the v3.25 web route;
mid-flow failures stay specific errors (no silent fallback).
Executor prefers desktop; main.py shares one ScreenVision.
Tests: 11/11 new (~/workspace/test_whatsapp_desktop.py - flow
order, gate deny erases + never sends, no-approver cancel,
needs_app + web fallback, unknown contact) + regressions
(whatsapp web 11/11, mouse 11/11, focus 15/15, notepad 42/42,
screen-click 13/13, browser 18/18, noise 13/13, port 36/36)
+ server smoke.

--- v3.28.0 addendum (2026-11-10): NO IMPROVISATION + STUTTER
GUARD (FROM HIS 16:17 TERMINAL SCREENSHOT) ---
His screenshot PROVES the WhatsApp failure mode: whatsapp_send
was never called. The model improvised - open_app(chrome),
open_website('whatsapp.com'), look_at_screen('show whatsapp
screen') - i.e. that session had no working WhatsApp route in
play (pre-v3.25 session and/or model dodging the tool).
Fix: the instruction now states WhatsApp ka SIRF whatsapp_send
hi raasta hai - open_website se whatsapp.com kholna ya app khol
kar khud bhejne ki koshish kabhi mat karo (appended to the
WHATSAPP paragraph). His second complaint in the same message:
'kabhi kabhi halka ruk ruk ke baat karta hai' - playback cushion
raised 70 -> 110 ms start, floor 40 -> 60 (max 300 unchanged):
+40 ms of wait buys gap-free speech on his jittery laptop; the
starvation auto-grow already existed but started too thin.
Log latencies otherwise healthy: 0.84/2.80/2.94/1.17 plain,
spikes only on tool turns (15.97 = the look_at_screen turn).
Tests: Node playback 11/11 (expectations 0.07/0.17 -> 0.11/0.21),
whatsapp desktop 11/11, whatsapp web 11/11, server smoke.

--- v3.29.0 addendum (2026-11-10): HUD-MINIMISE CLICK FIX
(USER-APPROVED) + YOUTUBE RESCUE KEYS + ONE-TAB CLOSE ---
Two user items in one release. (1) He approved the background
diagnosis of 'click nahi kar pa raha, nahi dikh raha': while he
talks to JARVIS, JARVIS's own HUD window is in front and the
target app hides behind it, so vision honestly found nothing.
PcController gains foreground_title + minimise_window /
restore_window (pygetwindow, ctypes EnumWindows fallback);
ScreenVision.locate retries ONCE with the HUD minimised when
the foreground title contains 'JARVIS', restoring it in a
finally; minimise failure = no second (wasted) vision call;
PCs without the new methods degrade gracefully.
(2) His new report: a playing YouTube song drowns his voice
('band karo' is not heard - the mic hears the song), and 'tab
band karo' closed EVERYTHING. Fixes: global rescue hotkeys
Ctrl+Shift+P (media play/pause) and Ctrl+Shift+M (mute) via a
new PcController.media_key - fingers work when voice cannot;
press_key learns chords (ctrl+w = close ONE tab; ctrl+alt+del
still rejected); new tool browser_close_tab (45 declarations)
closes only JARVIS-browser's current tab via CDP
/json/close/<id>, WhatsApp tab excluded, ambiguous = refuse;
the instruction gains the TAB NIYAM + the music-drowns-voice
explanation with the hotkey/earphone advice.
Tests: 13/13 new (~/workspace/test_hud_window.py) + ALL
regressions (test_speed_round4's two cushion expectations
updated to the v3.28 values 110/60) + Node 11/11 + smoke.

--- v3.30.0 addendum (2026-11-10): CHROME ONLY ---
User: 'Chrome kholne bolta hu tab kholta hai, search karne
bolta hu tab Microsoft Edge wala khulta hai - mai chahta hu bas
Chrome hi use kare.' Root cause: BrowserAgent._find_browser
searched only the standard folders + PATH; his Chrome is
registered in Windows' App Paths (which is why `start chrome`
works) but lives outside those folders, so the search missed
it and the Edge fallback silently took over. Fixes: both
finders (actions/browser_agent.py and ui.py) now look up the
App Paths registry first (HKLM, HKCU, WOW6432Node - the same
place Windows itself looks), then the standard folders, then
PATH; and the Edge fallback is REMOVED from both - Chrome
missing now reports honestly ('Chrome nahi mila - JARVIS ka
browser sirf Chrome use karta hai') or falls back to a plain
tab for the UI window, never Edge.
Tests: 5/5 new (~/workspace/test_chrome_only.py - msedge absent
from both finders, fake-winreg registry hit for both modules,
missing winreg degrades to None) + browser/app-window/HUD/
WhatsApp regressions + server smoke.

--- v3.31.0 addendum (2026-11-10): BAAT PURI KARO ---
User: 'jab bolta hai to atak jata hai, phir dusre point me
chale jata hai - usi ko continue nahi karta jisme atak jata
hai.' Three cuts fixed: (1) the playback overflow guard dropped
queued audio at >6 s backlog - a long sentence's own tail could
be dropped, heard as a jump to another point; threshold now
10 s. (2) The noise-gate tail window (v3.23) was 1.2 s - TV /
family noise landing just after a chunk could still interrupt
mid-point; window widened to 2.5 s (a LOUD voice, a real
barge-in or Stop, still passes instantly, so he loses nothing).
(3) The missing behaviour rule, now in the instruction as BAAT
PURI KARO: if a baat is cut anywhere, the next reply FIRST
finishes that same baat from where it stopped - never abandon
an unfinished point for a new topic; and do not stop mid-point
yourself - one point, one breath, complete.
Tests: noise gate 14/14 (window edges re-derived: gate opens
strictly past 2.5 s; the old 1.3 s gap is now gated too), Node
playback 11/11 (overflow scenario rebuilt at 12 s), screen /
smooth / WhatsApp-desktop / HUD / Chrome regressions, smoke.

--- v3.31.1 addendum (2026-11-10): UPDATE INTEGRITY ---
Caught by this release's own fake-install check: minutes after
the v3.31.0 push, an update pulled a MIX - version.txt fresh,
config/settings.py still the cached old copy - a half-updated
install that reports the new version while missing its rules.
(GitHub's raw CDN caches each file independently; a re-run
minutes later fetched everything correctly, verified.)
Fix: the channel gains checksums.txt (sha256 per shipped file,
itself listed in manifest.txt so older updaters download it
harmlessly). The updater verifies every staged file's hash,
retrying a mismatched file up to 4 times with 2 s gaps (CDN
settling); a file that never matches ABORTS the update - the
old version keeps running whole instead of a new one arriving
broken. Channels without checksums.txt keep the legacy path.
Note: the v3.31.1 update itself is fetched by the pre-checksum
updater (one last unverified hop); verification protects every
update from v3.31.2 onward.
Tests: 4/4 new (~/workspace/test_updater_checksums.py - parse,
stale-stale-good retry success, always-stale aborts after 4,
legacy single fetch) + the v3.31.0 fake-install re-verified
clean after CDN settled.

--- v3.32.0 addendum (2026-11-10): ULTRA FAST SPEC - GAP BUILD ---
User pasted the 'JARVIS ULTRA FAST AI AGENT' spec. Gap analysis
against the live code first: most of it ALREADY exists and was
NOT rebuilt - streaming Live voice + pre-warm (v3.0), background
tool tasks that never block voice (v3.14), reconnect state
machine with backoff+jitter (v3.7, root-fixed v3.11), adaptive
audio buffering (v3.14/v3.28/v3.31), 16k-in/24k-out formats,
own-browser + screen control (§3), parallel-safe tool subset +
dedupe (v3.14), SQLite memory + recall (§5), model ladder +
separate vision model (§6, partial by architecture: the Live
session model is per-session), confirmation gates (§9).
Genuinely missing and BUILT here:
(1) run_command + run_python (47 declarations) behind the
always-on Haan/Nahi card showing the exact command/code - a
catastrophic denylist (format, shutdown, rd /s, registry
edits, net user /add, diskpart, system-folder del) is refused
outright even with approval; home cwd, 60 s timeout, output
truncated to 1500 chars; Python via his own interpreter + a
temp file deleted after. AGENTS.md records the exception.
(2) Per-tool timeouts in _run_one_tool (spec §7): a hung tool
returns a clean timeout error instead of hanging its batch;
whatsapp_send 150 s (human card tap inside), default 45 s.
(3) Dashboard (§8): /health gains a sessions block (active
WebSocket 0/1 - the manager is single-client by design - and
running background tool tasks); the Diagnostics box shows
both next to connection state.
Tests: 19/19 new (~/workspace/test_command_runner.py) + every
regression suite + Node 11/11 + smoke with /health sessions
verified live. Live-voice proof still needs his PC as always.

--- v3.33.0 addendum (2026-11-10): PERFORMANCE EMERGENCY ---
User's observed numbers: avg latency 5.57 s, sessions stuck
25 s, reconnect counter 17, browser disconnects. Full code
audit first (no timeout was merely raised anywhere):
(1) THE 25s STUCK + RECONNECT INFLATION - real root cause:
the watchdog's stuck-detector and force_reconnect's guard
measured time since a tool last STARTED/FINISHED, but a single
long tool (WhatsApp app flow, research) runs 30-90 s INSIDE
one call with no audio - so at 25 s the watchdog declared the
healthy session dead and reconnected MID-TOOL, losing turns
and inflating the counter. Fix: 'processing' is now a state,
not a suspicion - force_reconnect refuses while a tool batch
is in flight, and the watchdog skips those turns; the per-tool
timeouts (v3.32) are the bound there.
(2) RECONNECT LOOP CIRCUIT BREAKER - found by this release's
own unit test: a session that connects then dies instantly
reconnected 62,576 times in 1.5 s in the harness, because
backoff only covered FAILED attempts, never successful-but-
instantly-dead sessions (in production: poisoned resumption
handle / instant server termination, slowed only by network
latency - a plausible contributor to his counter of 17).
Sessions now track birth time; 3+ deaths under 5 s insert a
growing pause (2/4/8...30 s cap) before the next cycle; a
session living 30 s+ forgives the streak.
(3) ROTATIONS != RECONNECTS: go_away is the provider's normal
session time-limit rotation; it now counts as a rotation
('[rotate]' log, session_rotations in /health), not a failure.
(4) LATENCY SPLIT (Task 5): first-TOKEN vs first-AUDIO are now
measured separately per turn ('chup -> pehla shabd' in the
[latency] line, avg_first_token_s in /health + Diagnostics) -
model/network wait and audio-path wait are distinguishable.
(5) BROWSER (Task 4): a CDP transport failure (send error,
socket close, 20 s silent call) marks the page dead at once;
alive() answers instantly and the NEXT operation reconnects,
instead of every operation failing 'browser disconnected'.
/health also gains browser_ready (poll-free cached state).
Already present, verified, NOT rebuilt: persistent session +
single-owner reconnect + backoff-with-jitter (v3.6/v3.7),
streaming first-chunk playback, sender-queue decoupling
(v3.14), tool parallelism + backgrounding, health fields.
Honest limit: the 5.57 s AVERAGE itself is dominated by
model/network time on his line (his plain replies measured
1.4-3.0 s in earlier logs); no client change removes Google's
generation time - the split metrics now prove which part is
which on his own terminal.
Tests: 13/13 new (~/workspace/test_perf_emergency.py) + every
regression suite + Node 11/11 + smoke with new /health fields.

--- v3.34.0 addendum (2026-11-10): AUTOMATION INTEGRATION ---
User's spec asked to integrate PyAutoGUI, Playwright MCP,
Browser Use and Open Interpreter. Audit verdicts, honestly:
* PyAutoGUI - ALREADY INTEGRATED since v3.13 (requirements.txt
  + pc_control hotkey/click/scroll paths with ctypes fallback;
  he installed it 2026-11-10). Nothing to add.
* Playwright MCP - NOT integrated as a stack: it needs a Node
  runtime + its own Chromium download and would duplicate the
  CDP browser (v3.20) that already searches/opens/clicks/reads/
  manages tabs at zero install cost on his 12 GB laptop. Its
  one real gap in JARVIS was FORM FILLING - built natively
  here as browser_type (48 declarations): find a field by
  label/placeholder/name, focus, CDP insertText (Hindi-safe),
  read the value back before claiming done; the user's arrow
  glides to the field; password fields are excluded by design;
  submitting remains a separate gated browser_click.
* Browser Use - NOT integrated: a heavy autonomous-agent
  framework (own Playwright/Chromium + a second LLM loop) whose
  unsupervised multi-step clicking contradicts his confirm-gate
  rulebook; the decomposition role is already played by the
  Live model over sequential tools.
* Open Interpreter - NOT integrated as a package: its ability
  (LLM writes + runs code) already exists in SAFER form since
  v3.32 (run_python/run_command behind the always-on card +
  denylist); the package would add a second, less-gated code
  execution path plus heavy deps.
Also built from his spec §8: a persistent ACTIVITY LOG
(core/activity_log.py -> activity.log beside the program):
one JSON line per finished tool (time, tool, status, seconds)
- arguments/results deliberately never logged (they can hold
private dictated content); self-trims at 512 KB; wired into
_run_one_tool. His 'Automation Manager' (§5) is the existing
ToolExecutor + model tool-choice; Start/Stop controls already
exist (START TALKING, STOP voice command, Ctrl+Shift+Q).
Tests: 8/8 new (~/workspace/test_automation_integration.py:
field fill+verify, unknown-field honesty, executor routing,
48 declarations, log content/privacy/trim, PyAutoGUI shipped)
+ every regression suite + Node + smoke.

--- v3.35.0 addendum (2026-11-11): JARVIS GL TRADER (user brief + layout update) ---
New top-level project folder JARVIS_GL_TRADER/ inside the repo,
built exactly to the user's specified structure: main.py =
TraderController (single entry, used by dashboard AND voice
plugin), config.py, data/mt5_feed.py (MT5 read-only closed
candles + deterministic DEMO synthetic fallback, M1 + M5),
strategies/ (indicators EMA9/21/50/200 RSI14 MACD Bollinger ATR -
pure Python, no pandas/numpy; crt.py; candle_psychology.py with
double-candle patterns), scanner/best_pair.py, engine/
(signal_engine, backtesting, paper, history -> logs/signals.json
runtime file, deliberately NOT in manifest so updates never wipe
history; code creates it if missing), dashboard/ (FastAPI app +
websocket manager + dark-glass template, Lightweight Charts CDN
with graceful fallback if the CDN is unreachable), jarvis/
integration.py, plugins/gl_trader_plugin.py (ONE tool "gl_trader",
actions start/stop/status/best/explain/history/backtest),
START_GL_TRADER.bat, port 8771 (JARVIS voice app stays on 8765).
Decisions are CALL / PUT / NO TRADE. M5 CONFIRMATION GATE: M1
signal must agree with M5 EMA9/21 trend, else power is halved and
the result is NO TRADE unless still Strong+ (reason always
recorded). Non-repainting: signal_at uses only candles[:idx+1]
and M5 blocks closed by then; live + backtest share it.
SAFETY: no trade-execution code anywhere (grep-verified); MT5 is
a read-only data source; paper trading only; no accuracy is
guaranteed anywhere in UI, README or plugin text.
COMPATIBILITY NOTE: no external repo was merged. Only the
existing JARVIS repo's own components were reused after a
compatibility check (FastAPI/uvicorn stack already in
requirements.txt, plugin loader TOOL+handle format) - per the
brief, nothing external was named or imported.
TESTS (~/workspace/test_gl_trader.py): 38/38 pass - indicators
(EMA/RSI~100 on monotonic/MACD/Bollinger-flat/ATR), engulfing +
CRT both directions, M5 aggregation drops partial blocks,
non-repaint under future-candle mutation, M5 gate hard proof
(EURUSD idx 719 CALL power 6 -> opposing M5 makes it NO TRADE
power 3, "M5 confirmation: FAILED"), backtest no-look-ahead
(truncated run's trades are an exact prefix of the full run),
best_pair None/strongest, paper win +8.0 / loss -10.0, breakeven
0.80 -> 55.56%, TraderController start/stop/scan (9 pairs),
FastAPI TestClient (status DEMO-SYNTHETIC, scan, control,
candles, dashboard HTML), plugin via the real loader (gl_trader
+ roll_dice both load, handler answers). Regressions:
test_feature_pack 31/31, test_port_pack 36/36, py_compile clean
for the whole repo.
BACKTEST HONESTY (synthetic DEMO data, 1500 candles/pair, payout
0.80, min power 6 + M5 gate): the system is VERY selective -
EURUSD distribution over 1,289 bars: power 1-4 (NO TRADE) on
1,284 bars, only 5 bars reached power >= 5. Trades per pair:
EURUSD 2 (WR 50.0%, IN 1 trade 0%, OUT 1 trade 100%), GBPUSD 0,
USDJPY 3 (66.7%), AUDUSD 0, USDCAD 0, USDCHF 1 (0%), NZDUSD 0,
EURJPY 1 (100%), GBPJPY 2 (100%) - total 9 trades. Samples this
small prove NOTHING about real accuracy; the engine was NOT
tuned to inflate them. On real MT5 data the same selectivity
applies: expect long NO TRADE stretches - that is the filter
working, not a bug.
DASHBOARD PROOF: real server run + Playwright screenshot
(~/workspace/gl-trader-dashboard.png): DEMO-SYNTHETIC badge,
BEST PAIR neutral NO TRADE state, scanner table with all 9
pairs live, paper balance 1000. The chart CDN (unpkg) is
unreachable from this dev VM, which exposed and fixed a real
bug: a failed chart script used to kill all dashboard JS; the
page now degrades gracefully (on the user's laptop with normal
internet the chart loads normally).
MT5 HONESTY: MT5 itself cannot run on this Linux VM - the live
path is code-reviewed (lazy import inside connect(), forming
candle dropped) and the DEMO fallback is what was exercised.
First live check on his PC: open MT5, log in to a DEMO account,
run START_GL_TRADER.bat, badge must read MT5-LIVE.
RAM note: pure Python, candle cache capped at 500/pair - built
for his 8GB RAM laptop (brief said 8GB; earlier notes said 12GB,
the tighter figure was used).

--- v3.35.1 HOTFIX (2026-11-11): checksums.txt SELF-ENTRY REMOVED ---
Bug found from the user's live update attempt: v3.35.0's
checksums.txt contained a hash entry for checksums.txt itself.
A file can never match its own embedded hash, so the updater's
_fetch_verified("checksums.txt") failed after retries and the
WHOLE update aborted by design ("Update beech me ruk gaya -
purana JARVIS hi chalega"), leaving the user on v3.34.0 with no
GL Trader files. Fix: checksums.txt no longer lists itself
(all other 88 entries unchanged and verified); the file is
still downloaded with every update, just not self-verified.
Verified by a fake v3.34.0 install self-updating from the
LIVE repo to v3.35.1 with GL Trader files arriving.

--- v3.35.2 addendum (2026-11-11): WHY THE GL TRADER UPDATE ---
--- NEVER LANDED (two poison files, both in the channel) ---
The user restarted repeatedly; every start printed the update
line, JARVIS opened - on the OLD version, with no GL Trader
files. Full channel audit (all 88 content hashes verified
against checksums.txt) found the two abort causes:
(1) v3.35.0's checksums.txt contained an entry for ITSELF; a
file can never match its own embedded hash, so the verified
updater retried and aborted the WHOLE update every time.
(Fixed in v3.35.1 by removing the self-entry.)
(2) Six JARVIS_GL_TRADER subpackage __init__.py files were
EMPTY (0 bytes). The updater treated any empty download as a
broken fetch and raised before hashing - so even with correct
checksums the update aborted. His installed updater has that
same rule, so the channel itself had to change: the six files
now carry a one-line docstring each, and the updater is
additionally hardened - with a checksum present, the HASH
decides (an empty file verifying against the empty hash is
accepted), so no future empty file can brick an update again.
Release rule reinforced: checksums.txt NEVER lists itself,
and the fake-install proof (old install, OLD updater code,
new files deleted) is run before calling any version done -
that exact test caught cause (2) after cause (1) was fixed.

--- v3.36.0 "Robot Dost" (2026-11-17): KONE WALA ROBOT ---
Owner ki demand, pehle namuna (Space jarvis-robot-namuna,
caring version) approve hua, phir unke shabdon par: "Asli me
Jod do". Ek chhota pyara robot ab JARVIS ke saath screen ke
neeche-dayein kone me rehta hai aur wahi se react karta hai.
NAYE FILES: dashboard/robot.html + robot.js + robot.css -
owner ke approved namune wala hi chehra (gol sar, chamakta
antenna, badi aankhein, chhota muh; caring me dil wali
aankhein, gulabi gaal, udte dil). Koi chat box nahi, koi
transcript nahi - voice-only niyam yahan bhi lagu.
HAALAT KA RAASTA (suraksha wala faisla): /ws par EK hi client
reh sakta hai - dusra judte hi pehla kat jata hai (by design,
audio ki ladai rokne ke liye). Isliye robot /ws NAHI kholta.
send_ui_status (saari status ka ekmatra raasta) ab aakhri
status ek aaine me bhi rakhta hai aur naya read-only
GET /robot-status use deta hai; robot.js use 400ms par poll
karke wahi states dikhata hai jo HUD ko WebSocket par milti
hain: speaking = muh hilta + halka bounce, listening =
antenna hari chamak + dhyaan wali aankhein, thinking =
aankhein idhar-udhar + peeli line, idle/connected = jhapakti
aankhein + halka bob, error = laal rang. Koi naya TTS/audio
nahi - awaaz sirf Gemini Live ki.
CARING (sirf visual): lagatar ~45s idle/connected rahe to
robot dil wali aankhon ke saath chhota bubble dikha kar
owner ki approved lines ghumata hai - "Tum kya kar rhe
ho?", "Khana khaya tumne?", "Paani piya? Apna khayal
rakha karo", "Thoda aaram bhi kar lo", "Thak to nahi
gaye?" Koi bhi asal haalat aate hi bubble turant gayab.
SYSTEM_INSTRUCTION/personality me koi badlav nahi.
LAUNCHER (ui.py): open_robot() open_ui() ke pattern par -
dusri chhoti Chrome --app window (280x330) /static/robot.html
ke liye, --window-position screen size (ctypes
GetSystemMetrics) se neeche-dayein kone par (chhoti screen
par clamp), phir background thread ctypes se window ko
title "JARVIS Robot Dost" se dhoondh kar SetWindowPos
HWND_TOPMOST ki koshish karta hai. MAYERA_NO_ROBOT=1 se
band (main.py aur ui.py dono jagah), MAYERA_NO_APP_UI=1 par
bhi skip, Chrome na mile to skip - tab kabhi nahi khulta.
Har nakami sirf log hoti hai; robot ki wajah se JARVIS ki
shuruaat kabhi nahi rukti. Badi HUD bilkul vaaisi ki vaaisi.
TESTS: test_robot_pet.py NAYA 33/33 passed (position math
1920x1080 -> (1628,690), 1366x768 -> (1074,378), 320x240
clamp (28,0), 200x200 clamp (0,0); MAYERA_NO_ROBOT opt-out
par popen bilkul nahi; Chrome par --app URL + --window-size
sahi; Chrome na mile to skip; MAYERA_NO_APP_UI par skip;
teeno robot files + manifest entries; /robot-status
endpoint + send_ui_status aaina; paancho caring lines;
robot.js me koi WebSocket construction nahi; page me koi
input/textarea nahi). node --check robot.js + app.js OK.
py_compile ui.py + main.py OK. Regression: test_chrome_only
5/5 (is VM par fastapi/google module nahi hain, isliye halke
stub ke saath chalaya gaya - ui.py ka vyavhaar verified),
test_updater_checksums 4/4. test_hud_window is VM par
baseline me bhi nahi chalta (google module absent, is
badlav se pehle bhi waisa hi tha; ui.py/main.py ko chhuta
hi nahi).
FAKE-INSTALL PROOF: neeche addendum me (live channel se).
FAKE-INSTALL PROOF (v3.36.0 addendum): pehle ek nakli
v3.35.2 install (uske APNE purane updater ke saath) ko local
tree se stub-fetch par chalaya gaya - update safal, robot
files byte-identical pahunche, mayera_memory.db + key.dat
sentinel byte-identical rahe. Phir push ke baad wahi nakli
install LIVE GitHub channel se asal updater se update hua:
"Update ho gaya! JARVIS ab v3.36.0 hai." Dobara jaanch:
version.txt 3.36.0, teeno robot files + ui.py + main.py
source ke byte-identical, dono sentinel (memory db, key)
byte-identical. Owner ka ekmatra bacha step: START_JARVIS.bat
se ek restart - robot kone wali window me khud aa jayega.

--- v3.36.1 (2026-11-17): BADI WINDOW HIDE + ROBOT KI AAWAZ ---
Owner ne v3.36.0 restart ke baad badi HUD window ki photo
bhej kar kaha: "ye Q open ho rha esko hata do" - tap par
saaf chuna: "Badi window hata do - sirf robot dikhe". Aur
saath hi dusri order: "Robot baat ni rha hai, usko baat
karne bole, likhne ni".
(1) HUD AUTO-MINIMIZE (ui.py + main.py): badi window BAND
nahi hoti - wo voice client hai (mic/WebSocket/audio/START
usi page me hai); band karne se JARVIS ki awaaz hi mar
jati aur robot ko status milna band ho jata. Isliye window
khulti hai aur turant minimize ho jati hai: open_ui_later
app mode milte hi background thread ctypes se HUD window
(title "JARVIS AI — Voice Companion", substring "Voice
Companion" se - robot ki window se kabhi takraav nahi)
dhoondh kar ShowWindow SW_MINIMIZE karta hai (~10s retry,
fail-soft). Owner taskbar se window wapas laa kar START
dabata hai; HudMinimizeWatcher _last_ui_status aaine ko
poll karta hai aur idle/connecting se active (connected/
listening/speaking/thinking/muted) me jaate hi us call me
EK baar phir minimize kar deta hai - call ke beech restore
kare to dobara nahi ladta, call khatm (idle/error) par
ghadi reset. Idle rehte hue (settings) kabhi minimize
nahi. MAYERA_NO_AUTO_MINIMIZE=1 par purana vyavhaar;
MAYERA_NO_APP_UI=1 (tab mode) me minimize bilkul band aur
watcher sirf asal --app mode me hi haath lagata hai
(open_ui_later ke note kiye mode se pakka karke). Har
ctypes nakami sirf log - startup kabhi nahi rukta.
(2) ROBOT KI AAWAZ (dashboard/robot.js/html/css): caring
lines ab LIKHI nahi jati, BOLI jati hain - Chrome ki apni
Hindi awaaz window.speechSynthesis se (koi naya package
nahi, koi backend TTS nahi, Gemini Live aur
SYSTEM_INSTRUCTION bilkul vaise ke vaise). Bolne ke liye
paancho approved lines Devanagari me rakhi gayi hain;
hi-IN voice mile to wahi, warna lang "hi-IN" ke saath
default awaaz. Har caring cycle me EK line, sirf jab
status idle/connected ho (koi call active nahi). Koi bhi
asal haalat (bolna/sunna/sochna/error) aate hi
speechSynthesis.cancel() - window band hone par bhi
(beforeunload/pagehide). Likha hua caring bubble HTML/
JS/CSS teeno se poora hata diya gaya; dil wali aankhein,
gulabi gaal, udte dil waise ke vaise. Awaaz default ON;
robot par click = robot ki awaaz band/chalu, pasand
localStorage (jarvisRobotVoice) me yaad rehti hai. Iske
alawa koi naya UI nahi.
TESTS: test_robot_pet.py 62/62 passed (purane 33 + naye
29: title takraav nahi, auto_minimize_enabled ke teeno
opt-out, nakli window par minimize/launch-retry, watcher
ka call-transition ek-baar niyam + restore-se-na-ladna +
agli call par reset + enabled=False par band + getter
fail par crash nahi, watcher opt-out par shuru hi nahi;
speechSynthesis + SpeechSynthesisUtterance + hi-IN maujood,
paancho Devanagari lines maujood, bubble HTML/JS/CSS se
gayab, cancel kam se kam 2 jagah + beforeunload, click
toggle + localStorage + default ON, caring visuals
barkarar). node --check robot.js OK, py_compile ui.py +
main.py OK. Regression: test_chrome_only 5/5 (is VM par
fastapi nahi, halke stub ke saath - v3.36.0 ki tarah),
test_updater_checksums 4/4.
FAKE-INSTALL PROOF: neeche addendum me (stub + live).
FAKE-INSTALL PROOF (v3.36.1 addendum): pehle ek nakli
v3.36.0 install (uske APNE purane updater ke saath) ko
local naye tree se stub-fetch par chalaya gaya - "Update
ho gaya! JARVIS ab v3.36.1 hai.", badli hui saari files
(ui.py, main.py, robot teeno files, TEST_REPORT,
checksums) byte-identical, mayera_memory.db + key.dat
sentinel byte-identical. Phir push ke baad ek taaza nakli
v3.36.0 install LIVE GitHub channel se asal updater se
update hua - wahi sandesh, version.txt 3.36.1, badli hui
files byte-identical, dono sentinel byte-identical.
Owner ka ekmatra bacha step: START_JARVIS.bat se ek
restart - badi window khud minimize ho jayegi, sirf
robot kone me dikhega aur idle par pyaar se bolega.

================================================================
v3.37.0 - "Robot hi JARVIS" (2026-11-17)
================================================================
Owner ka v3.36.1 par faisla (uske laptop se, restart ke baad):
(1) badi HUD window phir bhi dikhi - ctypes auto-minimize
asal Windows istemal me kaam nahi aaya, use fail mana gaya;
(2) robot taiyaar caring lines apne aap bolta raha par uske
sawalo ke jawab nahi deta - khud-bolna seedha REJECT ("apne
se hi sab baat kar rha hai"); (3) uske asal shabd: "Agent
RoBot Chaiye tha" - robot hi agent ho: woh robot se baat
kare, robot sune, JARVIS ki asal awaaz me jawab de, kaam
kare, aur screen par wahi ekmatra window ho.

BADLAV:
1. dashboard/robot.js POORA dobara likha - ab ye HUD
   (app.js) wala asal voice client hai: mic getUserMedia ->
   16 kHz PCM -> /ws; Gemini Live playback 24 kHz WebAudio
   scheduling ke saath (wahi adaptive jitter buffer, overflow
   guard, interruption flush, echo duck, playback stats jo
   app.js me hai). Bolne ki haalat status jhandon se nahi,
   ASAL scheduled playback se banti hai (audioPlaying()) -
   muh speakLevel (asal audio ki taakat) se robot.js ke
   animation loop me chalta hai. app.js/index.html bilkul
   untouched, HUD pehle jaisi chalti hai.
2. Controls robot window me: robot ya mic button par click
   = baat shuru/band (start/stop); gear button = badi HUD
   on-demand (POST /open-hud); confirmation card (Haan/Nahi,
   /api/confirm) yahin aata hai - bina iske gated kaam
   (trash_file / whatsapp_send / run_command) robot-only
   mode me pure hi nahi hote. Push-to-Talk setting bhi
   /api/settings se padhi jati hai; mic/speaker device ki
   pasand HUD ke saath shared localStorage se aati hai.
3. KHUD-BOLNA POORA HATA: speechSynthesis caring awaaz,
   idle caring cycle, caring lines (Roman + Devanagari),
   bubble ke nishan, dil-wali-aankhein/udte-dil visuals -
   sab robot files se gayab. Robot ab SIRF JARVIS ki asal
   Gemini Live awaaz bolta hai. SYSTEM_INSTRUCTION aur
   personality bilkul untouched (conversation ke andar ki
   caring wahi rehti hai).
4. Launch (main.py + ui.py): default me SIRF robot window
   khulti hai (ui.robot_only_enabled); HUD nahi khulti.
   POST /open-hud (fail-soft) gear button se open_ui()
   chalata hai. MAYERA_ROBOT_ONLY=0 -> purana launch (HUD +
   robot + v3.36.1 minimize watcher, jaisa tha). MAYERA_
   NO_ROBOT=1 -> sirf HUD (purana). Robot launch fail ho
   jaye to HUD fallback khul jata hai taaki JARVIS kabhi
   bekaar na rahe (log ke saath). Robot-only mode me
   minimize watcher NAHI chalta - chhupane ko HUD hai hi
   nahi.
5. EK-CLIENT NIYAM BARKARAR: connection_manager bilkul
   untouched - ek hi /ws client. Gear se HUD khule to uska
   socket robot ke socket ki jagah le leta hai (server
   "Replaced by a new connection" reason se band karta
   hai); robot.js use pehchan kar shaant "badi window
   khuli hai" (is-hudopen) haalat dikhata hai, mic/playback
   band kar deta hai aur dobara connect ki daud NAHI
   lagata. Robot wapas chahiye to robot window band karke
   JARVIS dobara chalana hoga (ya HUD band karke bhi robot
   window dobara kholni hogi) - ye seema jaan-boojh kar
   rakhi hai taaki do socket kabhi ladein nahi.

TESTS: test_robot_pet.py 77/77 passed (purane 62 me se
robot-page wale purane check v3.37 ke check se badle;
naye: /ws connect + getUserMedia + playback graph +
interruption flush maujood, bolna asal playback se,
toggleCall start/stop, gear /open-hud, confirm card,
hudopen sambhal; speechSynthesis + saari 10 caring lines
+ CARE_/is-caring/hearts nishan robot files me NAHI;
robot_only_enabled teeno env; launch matrix nakli
launchers se - robot-only me HUD nahi, robot fail par HUD
fallback, ROBOT_ONLY=0 par HUD+robot, NO_ROBOT=1 par sirf
HUD; open_robot_later on_result mode deta hai; watcher
robot-only branch me nahi). node --check robot.js + app.js
OK; py_compile ui.py + main.py OK. Regression:
test_chrome_only 5/5 (is VM par fastapi nahi, halke stub
ke saath - pichhle releases ki tarah), test_updater_
checksums 4/4.
FAKE-INSTALL PROOF: neeche addendum me (stub + live).
FAKE-INSTALL PROOF (v3.37.0 addendum): pehle ek nakli
v3.36.1 install (GitHub ke a45fac8e commit se asal purani
files + usi ka purana updater; nakli mayera_memory.db +
key.dat sentinel) ko local naye tree se stub-fetch par
chalaya gaya - "Update ho gaya! JARVIS ab v3.37.0 hai.",
badli hui saari files (ui.py, main.py, robot teeno files,
TEST_REPORT, checksums) byte-identical, dono sentinel
byte-identical. Phir push ke baad ek taaza nakli v3.36.1
install LIVE GitHub channel se asal updater se update
hua - wahi sandesh, version.txt 3.37.0, badli hui files
byte-identical, dono sentinel byte-identical.
Owner ka ekmatra bacha step: START_JARVIS.bat se ek
restart - is baar sirf robot window khulegi; robot ko
chhu kar baat shuru hogi, JARVIS ki asal awaaz robot se
aayegi. Mic + playback robot --app window ke andar,
robot-only launch, aur HUD khulne par socket-badlav ka
asal vyavhaar usi restart par pakka hoga.

------------------------------------------------------------
v3.38.0 - "Dekh Kar Click" (owner ki shikayat 2026-11-18:
"JARVIS thik se mouse arrow control nii kar pa rha hai, or
jisko click karne bolta hu usko click nii kar pata hai" -
v3.4.0 ka voice mouse uske asal laptop par kabhi proven nahi
tha; targeting asal istemal me toota hua maana gaya.)

AUDIT - click aaj miss kyu hota tha (code padh kar pakka):
1) DPI SCALING (sabse bada kaaran): pure process me kahin
   DPI awareness set hi nahi thi. Windows scaling 125%/150%
   (Lenovo ka aam default) par process DPI-unaware rehta hai -
   GetSystemMetrics/GetCursorPos/SetCursorPos 'logical'
   pixels me virtualise ho jate hain, jabki mss screenshot
   asal physical pixels ka hota hai. screen_vision.locate()
   0-1000 point ko screenshot (physical) size se scale karke
   physical pixel SetCursorPos ko deta tha, jo use logical
   samajhta tha - har vision click scaling factor (~1.25x-
   1.5x) se neeche-dayein hat kar lagta tha, aksar screen
   kinare par clamp ho jata tha.
2) ANDHA STEERING: naam wale target ke liye model ke paas
   mouse_move (screen ke % me, default 20% = 1080p par ~384px
   ki ek chhalang) + mouse_click ka open-loop chakkar tha -
   na cursor ki jagah pata, na target ki doori. Miss tay tha.
3) JHOOTHA COORDINATE SOURCE: 'click' tool ki description
   kehti thi coordinates look_at_screen se lo - par wo tool
   sirf TEXT description deta hai, coordinate deta hi nahi.
   Model prose se pixel ka andaza lagata tha.
4) KOI POST-CLICK JAANCH NAHI: click_on_screen bina dobara
   dekhe 'done' bol deta tha - galat look-alike par click bhi
   safalta ban jata tha.
5) AMBIGUITY KA KOI VERDICT NAHI: do ek-jaise element ho to
   locator chup-chaap ek chun leta tha.
6) RELATIVE MOVE TELEPORT: _default_mover ek hi
   SetCursorPos se arrow uda deta tha - dikhta hi nahi tha
   ki arrow gaya kahan.

FIX:
- pc_control.ensure_dpi_awareness(): process ke liye
  PER_MONITOR_AWARE_V2 -> per-monitor -> system, jo mile;
  fail-soft, None par purana vyavhaar. main.py startup me
  sabse pehle + PcController ban-te hi bhi call. Ab metrics,
  cursor, capture aur click - sab EK hi physical pixel me.
- screen_vision: 0-1000 -> pixel conversion ab screenshot ke
  size se NAHI, OS ke asal screen size se (pc.screen_size() /
  sizer), PNG size sirf fallback. Locator prompt: CENTER
  pakka + do ek-jaise element par {"found": false,
  "ambiguous": true} - parse_locate teen verdict deta hai
  (found / not_found / ambiguous). Ambiguous par click NAHI,
  result me 'ask' - model ek chhota sawaal puchega.
- click_on_screen ke baad verify_click(): screen dobara
  dekh kar result me 'after' - jo sach me badla wahi report;
  verify fail ho to 'verify' note ke saath imaandari, jhootha
  'after' kabhi nahi.
- mouse_move ab GLIDE karta hai (clicks wala hi eased
  safar, distance ke hisaab se 8-24 steps, ~0.15-0.4 s);
  purana mover sirf tab jab cursor padh hi na sake.
- Tool descriptions + SYSTEM_INSTRUCTION: naam wale target
  ke liye click_on_screen PREFERRED aur pehla raasta;
  mouse_move/click ki descriptions wahi redirect karti hain;
  'nahi dikha'/'ambiguous' par saaf bolna + ek chhota sawaal;
  'after' na mile to safalta pakki mat bolo.
- Suraksha vaaisi ki vaaisi: paisa/send/delete label par
  Haan/Nahi gate locate SE PEHLE chalta hai (test me pakka:
  gate no -> locator chala hi nahi, click bhi nahi). Screen
  text = jaankari, command kabhi nahi. Koi naya tool nahi -
  declarations pehle jitne hi (49 plugin samet, ganit dono
  pedon par barabar jaancha).

TESTS (sab asal chalaye gaye):
- test_v38_mouse.py NAYA: 30/30 (DPI fail-soft; parse_locate
  teeno verdict; conversion 1920x1080 -> (960,270) aur
  1366x768 -> (683,192); chhota PNG par bhi asal screen size
  jeetta hai; pc.screen_size() raasta; ambiguous/not-found
  par executor ek bhi click nahi karta; found par glide ke
  baad sahi point par click + 'after' verify; verify fail
  par imaandar note; risky label par gate pehle, locator
  baad me; relative move glide + monotonic + center +
  mover fallback; declaration/instruction jaanch).
- Regression: test_robot_pet 77/77, test_chrome_only 5/5
  (is VM par fastapi nahi - halke stub ke saath, pichhle
  releases ki tarah), test_updater_checksums 4/4,
  test_visible_mouse 11/11, test_fast_vision 10/10,
  test_screen_click 12/13 aur test_screen_vision 48/49 -
  dono me ekmatra FAIL purani declaration-ginti wali jaanch
  hai jo is VM ke plugin-wale ped par purane v3.37.0 ped par
  bhi utni hi FAIL hoti hai (asal ginti dono par 49);
  baaki saari functional jaanchein pass.
- py_compile: pc_control, screen_vision, tools, settings,
  main - sab OK.
FAKE-INSTALL PROOF: neeche addendum me (stub + live).
Owner ka ekmatra bacha step: START_JARVIS.bat se restart,
phir 'Chrome icon par click karo' jaisa naam lekar test -
asal DPI scaling par nishana, glide ki asal gati aur
verify ki asal report usi laptop par pakki hogi.
FAKE-INSTALL PROOF (v3.38.0 addendum): pehle ek nakli
v3.37.0 install (shipped MAYERA ped ki hू-ba-hू copy +
nakli mayera_memory.db/key.dat sentinel) ke apne purane
updater ko local naye ped se stub-fetch par chalaya gaya -
"Update ho gaya! JARVIS ab v3.38.0 hai.", badli hui saari
files (pc_control, screen_vision, tools, settings, main,
TEST_REPORT, checksums) byte-identical, dono sentinel
byte-identical. Phir push (feature commit 49b92e07) ke
baad ek taaza nakli v3.37.0 install LIVE GitHub channel
se asal updater se update hua - pehli do koshishon me
CDN ka mila-jula purana/naya set aane se checksum-jaanch
ne update surakshit roka (v3.31.1 wali suraksha, aadha
update nahi hua); saare 91 files ke hash remote par pakke
hone ke baad teesri koshish me "Update ho gaya! JARVIS ab
v3.38.0 hai." - badli hui files byte-identical (version.txt
updater apne haath se '\n' ke saath likhta hai, isliye wo
ek byte alag hai - ye updater ka apna canonical likhna
hai), dono sentinel byte-identical.

------------------------------------------------------------
v3.38.1 - "Kaam Pehle, Manaai Nahi" (owner ka seedha order
2026-11-18, v3.38.0 push ke baad aaya isliye alag chhota
release: "Mai jo bolu o kam kare, ayesa kar do, ye na kahe
ko mai yah nii kar sakta hu" - JARVIS bina koshish kiye
manaai/deflection deta tha, owner isse pareshan tha.)

BADLAV (sirf nirdesh/vyavhaar - koi code/tool nahi badla):
config/settings.py ke SYSTEM_INSTRUCTION ke KAAM KE NIYAM
rule (1) me capability-first niyam joda:
- Jo kaam kisi maujooda tool se ho sakta hai (app kholna/
  band, click, type, search, gaana/video, volume, mouse,
  file, reminder, browser), JARVIS PEHLE tool chala kar
  koshish karega - bina try kiye 'mai ye nahi kar sakta',
  'mujhse nahi hoga' ya koi taal-matol KABHI nahi.
- Tool fail ho to EK alternate route (dusra tool/tareeka);
  phir bhi na ho to sirf EK chhoti line: kya fail hua +
  sabse paas wala kaam jo sach me ho sakta hai. Lambi
  maafi/lecture nahi.
- HARD LIMIT, jaan-boojh kar saaf likha: ye niyam sirf
  JHOOTHI manaai ke khilaf hai. Haan/Nahi confirmation
  wala niyam (rule 3 - delete/bhejna/payment/shutdown
  class) bilkul vaaisa ka vaaisa; capability niyam us
  suraksha ko kamzor NAHI karta - ye baat instruction me
  bhi shabdon me likhi hai. Koi naya tool nahi joda;
  declarations v3.38.0 jitne hi.

TESTS: test_v381_capability.py NAYA 11/11 - capability
shabdawali instruction me maujood (KAAM PEHLE MANAAI NAHI,
PEHLE tool, bina try kiye manaai nahi, EK alternate route,
ek line me wajah + paas wala kaam, lambi maafi nahi);
confirmation rule (3) akshunna; capability text khud
kehta hai suraksha kamzor nahi hoti; gate payment-class
click ko ab bhi rokta hai (click nahi, card ek baar);
aam click ab bhi end-to-end chalta hai; declaration ginti
aprabhavit. Regression: test_v38_mouse 30/30,
test_robot_pet 77/77, test_chrome_only 5/5 (stub-sahayata),
test_updater_checksums 4/4.
FAKE-INSTALL PROOF: neeche addendum me (stub + live).
Owner ka bacha step: v3.38.0 wala restart hi kaafi hai -
ye nirdesh usi update ke saath laptop par pahunchega;
asal pariksha uski boli hui farmaishon par hogi (jo kaam
tool se ho sakta hai, us par 'nahi kar sakta' na aaye).
FAKE-INSTALL PROOF (v3.38.1 addendum): stub stage - ek
asal v3.38.0 install (jo pichhle charan me LIVE updater se
hi bana tha; nakli mayera_memory.db/key.dat sentinel ke
saath) ke updater ko local naye ped se stub-fetch par
chalaya gaya: "Update ho gaya! JARVIS ab v3.38.1 hai.",
settings/TEST_REPORT/checksums byte-identical, dono
sentinel byte-identical. Push (commit 1653c3b7 - isme
v3.38.0 ka fake-install addendum bhi saath gaya) ke baad
live stage: remote ke saare 91 file-hash pehle jaanche
gaye (koi mismatch nahi), phir ek taaza nakli v3.38.0
install LIVE GitHub channel se asal updater se pehli hi
koshish me update hua - "Update ho gaya! JARVIS ab
v3.38.1 hai.", badli hui files byte-identical, dono
sentinel byte-identical.

------------------------------------------------------------
v3.39.0 - "Awaaz Me Jaan" (owner ki 5-point Voice Mode
khwahish 2026-11-18: (1) Natural Human Voice, (2) Real-Time
Conversation, (3) Voice Expression, (4) Hindi/English/
Hinglish samajh, (5) Visual Understanding. (2) aur (4)
pehle se hain, (5) screen-vision ke roop me pehle se hai -
ye release (1) + (3) par hai: awaaz me jaan aur baat ke
mood ke hisaab se lehja.)

CONFIG AUDIT (asal google-genai SDK 3.5.0 se jaancha gaya):
- LiveConnectConfig me expressivity ka EK hi asal option
  hai: enable_affective_dialog (model mood ke hisaab se
  awaaz ka lehja khud badalta hai). SpeechConfig me koi
  expressivity knob nahi hai (sirf voice/language/multi-
  speaker). 'proactivity' bhi hai par wo expression nahi,
  model ka khud-se bolna hai - v3.36 me owner ne khud-bolna
  reject kiya tha, isliye wo NAHI chalaaya.
- Affective dialog native-audio models ki capability hai;
  ladder ka pehla model (gemini-2.5-flash-native-audio-
  preview-12-2025) native-audio hai, baaki rungs par
  support pakka nahi - isiliye fail-soft design zaroori tha.
- Awaaz ki pehchan NAHI badli: Charon hi hai (owner ne
  v3.3.0 me male voice chuna tha); language hi-IN hi hai.

BADLAV:
- core/gemini_live.py: _live_config ab affective dialog
  flag jodta hai sirf jab (a) MAYERA_EXPRESSIVE=0 na ho,
  (b) is process me flag abhi tak reject na hua ho, aur
  (c) lage hue SDK me field sach me maujood ho (purana SDK
  ho to config bilkul purani jaisi - koi crash nahi).
  _try_models fail-soft: flag wali koshish fail ho to flag
  is process ke liye band, aur WAHI model turant bina flag
  ke dobara try - sabse tez model ek flag ki wajah se
  kabhi nahi chhootta; connect ki raftaar par bojh sirf
  ek reject par, ek hi baar. Expressive session judte hi
  (<5s) mar jaye to bhi flag band (reconnect loop se
  suraksha). MAYERA_EXPRESSIVE=0 = hamesha ke liye band.
  Connect ka baaki raasta (ladder, timeout, last_model)
  bilkul akshunna; _open ke dastkhat purane jaise hi.
- config/settings.py: naya EXPRESSIVE_AUDIO switch
  (MAYERA_EXPRESSIVE env, default on) + SYSTEM_INSTRUCTION
  me LEHJA block: mood ke hisaab se lehja - khushi par
  halka utsah, gambhir baat par shaant-gambhir, udaasi par
  naram hamdardi; natural chhote pauses; ek-sur robot
  jaisa kabhi nahi; expression SIRF lehje se, lines SPEED
  RULE ke hisaab se chhoti hi rahengi. Ek chhoti jod
  (point 5): screen par khuli photo/image ke sawal par
  look_at_screen se dekh kar jawab - routing saaf ki.
- KAAM KE NIYAM akshunna: v3.38.1 capability-first niyam
  aur rule (3) Haan/Nahi gate shabdon me bilkul vaaise ke
  vaaise (test se pakka). Koi naya tool NAHI; declarations
  ab bhi 49.

TESTS: test_v39_voice.py NAYA - stub SDK par 28/28, asal
SDK (google-genai 3.5.0) par 27/27 (field-missing wala
ek check asal SDK par lagu nahi, wahan skip): config me
flag default-on + Charon barkarar; flag ke saath connect
-> supported pakka; reject par wahi model bina flag ke
turant dobara jud gaya (2 koshishen, pehli flag ke saath);
EXPRESSIVE band par flag kabhi nahi; purane SDK (field
nahi) par config bina crash purani jaisi; judte-hi-mara
expressive session -> flag band; LEHJA shabdawali
maujood; capability-first + gate verbatim akshunna;
photo routing maujood; declarations = 49.
Regression: test_robot_pet 77/77, test_v38_mouse 30/30,
test_v381_capability 11/11, test_chrome_only 5/5
(stub-sahayata), test_updater_checksums 4/4.
FAKE-INSTALL PROOF: neeche addendum me (stub + live).
SACHAAI: expression ki quality aakhir me subjective hai -
flag sach me chalta hai ya nahi aur lehja kaisa lagta
hai, ye owner ke laptop par sunne se hi pakka hoga.
FAKE-INSTALL PROOF (v3.39.0 addendum): stub stage - ek
asal v3.38.1 install (nakli mayera_memory.db/key.dat
sentinel ke saath) ke updater ko local naye ped se
stub-fetch par chalaya gaya: "Update ho gaya! JARVIS ab
v3.39.0 hai.", badli hui files (core/gemini_live.py,
config/settings.py, TEST_REPORT.md, checksums.txt)
byte-identical, dono sentinel byte-identical. Push
(feature commit f3d06f70) ke baad live stage: ek taaza
nakli v3.38.1 install LIVE GitHub channel se asal
updater se PEHLI hi koshish me update hua - "Update ho
gaya! JARVIS ab v3.39.0 hai.", badli hui files
byte-identical, dono sentinel byte-identical.

======================================================================
v3.40.0 "Emotional Core" (2026-12-08) - Stonic-style ehsaas
======================================================================
Owner ki saaf haan ke baad bana ("JARVIS me yahi emotional
style jodo" + "code edit aur test karke banao"). Stonic AI
(Inventor Usman) wali feeling - pehle ehsaas, mood ki yaad,
mood se rang badalta chehra - JARVIS ke apne niyamon ke
andar. Koi naya tool NAHI (declarations ab bhi 49), koi
khud-boli/proactivity NAHI jodi gayi.

BADLAV:
- config/settings.py: SYSTEM_INSTRUCTION me do chhote block
  (koi rewrite nahi) - EHSAAS PEHLE, PHIR KAAM (feeling ko
  ek line me naam/samman, phir kaam; "pehle dil, phir
  haath") aur DER RAAT KA KHAYAL (~11 baje ke baad thaka/
  udaas/akela lage to aur naram-dheema lehja, chhote jawab,
  kabhi-kabhi hi aaram ki yaad - dohrana mana). KAAM KE
  NIYAM (capability-first + Haan/Nahi gate), LEHJA, SPEED
  RULE shabdon me akshunna (test se pakka).
- memory/memory_store.py: mood_history table (usi SQLite
  store me, koi nayi file nahi) + record_mood() /
  mood_history() / last_mood_entry() - sabse naye 20 mood
  rehte hain. v3.2 wala last_mood/last_mood_at bilkul waisa
  hi chalta rehta hai.
- main.py: on_user_text pehchana mood ab history me bhi
  darj karta hai; _current_mood() (session ka taaza mood
  30 min tak, warna last_mood 48h tak); send_ui_status har
  status ke saath mood bhejta hai (dedupe key me bhi mood);
  /robot-status aur /health me mood + mood_history field.
- core/connection_manager.py: send_status(state, message,
  mood=None) - mood ho to payload me, na ho to payload
  bilkul purana jaisa.
- core/gemini_live.py: PICHHLI BAAT KA HAAL ab "SIRF EK
  BAAR" haal puchhne ki hidayat ke saath (baar-baar nahi);
  48h ke andar 2+ mood darj hon to PICHHLE DINO KA MOOD
  silsila (purana -> naya) instruction me jata hai.
- dashboard (HUD): System Core nodes - MEMORY (asal ginti
  /health se; click = Settings drawer), SKILLS, EMOTION
  (asal mood label), SETTINGS (click = drawer) - core ke
  chaaro taraf. Mood ka rang: khush = sunehri voice-line +
  chamakta flow canvas; udaas = naram neeli line, dheemi
  dhadkan (3.4s); thinking/gambhir = shaant thahri line.
  app.js status ke msg.mood se body[data-mood] lagata hai.
- dashboard (robot): status ke mood se stage par mood-khush
  / mood-udaas class - khush me sunehre gaal/core, udaas
  me naram neela + dheemi bob (5.6s) + halke gaal. SIRF
  visual: koi dusra socket nahi (robot apne hi /ws status
  se mood leta hai, /robot-status mirror istemal NAHI
  hota), koi speechSynthesis/khud-boli nahi.

TESTS: test_v40_emotional.py NAYA - 45/45 stub SDK par
aur 45/45 asal SDK (google-genai) par: naye blocks +
gate/capability/LEHJA/password-niyam akshunna; mood
history record/read/cap-20/khaali-reject; detect_mood
bartav akshunna; taaza mood par EK-BAAR refer-back, 2+
mood par silsila, 49h purane par koi block nahi; status
payload me mood (aur bina mood ke purana payload);
dashboard nodes + mood CSS + robot mood classes; dono
clients me ek-ek hi WebSocket.
node --check: app.js + robot.js OK. py_compile: main,
settings, memory_store, connection_manager, gemini_live OK.
Regression: test_v39_voice 28/28 (stub), test_v38_mouse
30/30, test_v381_capability 11/11, test_updater_checksums
4/4, test_chrome_only 5/5 (venv python). test_robot_pet
76/77 - ekmatra fail usi test ki apni purani "version.txt
3.39.0 hai" wali pin hai (har version-bump par wahi
hota hai; bartav wala koi check fail nahi). Ek beech wala
robot /robot-status seed-fetch robot_pet ke v3.37 niyam
se takraya to hata diya gaya - robot mood sirf apne /ws
status se leta hai.
FAKE-INSTALL PROOF: neeche addendum me (stub + live).
SACHAAI: emotional lehja asal me kaisa lagta hai aur
chehre ke rang laptop par kaise dikhte hain, ye owner ke
restart karke sunne/dekhne se hi pakka hoga.
FAKE-INSTALL PROOF (v3.40.0 addendum): stub stage - ek
nakli v3.39.0 install (badli hui 11 files me purana nakli
content + mayera_memory.db/key.dat sentinel) ke updater
ko local naye ped se stub-fetch par chalaya gaya: "Update
ho gaya! JARVIS ab v3.40.0 hai.", saari 11 badli files
byte-identical, dono sentinel byte-identical. Push
(feature commit 0126000a) ke baad live stage: ek taaza
nakli v3.39.0 install LIVE GitHub channel se asal updater
se update hua - "Update ho gaya! JARVIS ab v3.40.0 hai.",
badli hui files byte-identical, dono sentinel
byte-identical.

v3.40.1 "No Robot Window" (2026-12-08) - robot hata,
Stonic-style holographic chehra HUD me
Owner ka seedha order: "Robot wala ye chhota window hata
do" + "stonicai.com ESKA WALA LAGA DO". Isliye:
- ui.py: robot launcher hamesha-band - open_robot har
  haal me 'off' (Chrome dhoondha hi nahi jata, popen
  kabhi nahi), open_robot_later koi Timer nahi lagata
  (on_result ko turant 'off'), robot_only_enabled har
  env par hamesha False (MAYERA_ROBOT_ONLY/MAYERA_NO_
  ROBOT ab bina asar). MAYERA_ROBOT_ONLY=0 wala purana
  launch hi ab ekmatra launch hai.
- main.py: launch branch seedha ui_mod.open_ui_later
  (url) - koi robot koshish nahi, koi fallback-to-robot
  nahi. POST /open-hud route hata diya (uska ekmatra
  caller robot ka gear button tha). /robot-status
  read-only aaina barkarar (koi window nahi kholta).
- ui.py auto_minimize_enabled hamesha False: minimize
  sirf robot ko jagah dene ke liye tha; ab HUD hi
  ekmatra window hai, wo khuli rehti hai. Watcher/
  minimize code bina istemal ke rakha hai.
- dashboard/index.html + styles.css: robot ki jagah
  HUD ke beech me .holo-face - apni khud ki SVG line-
  art holographic ladki-chehra (behti baal ki lehrein,
  halo ring, circuit bindu; kisi bahari/Stonic photo
  ki copy NAHI, koi bahari image NAHI). Rang/dhadkan
  v3.40 ke usi nizam se (app.js setState -> body[data-
  state] + body[data-mood]): sunna = cyan tez, bolna =
  rainbow (holoRainbow hue-rotate), soch/gambhir =
  shaant thahra, khush = sunehra, udaas = naram neela
  dheemi dhadkan (3.4s). System Core nodes (MEMORY/
  SKILLS/EMOTION/SETTINGS) chehre ke chaaro taraf
  barkarar. SIRF visual - koi naya tool/awaaz nahi,
  declarations 49 hi, ek hi /ws dono clients me.
- Robot files (dashboard/robot.html/robot.js/robot.css)
  repo/manifest me bina istemal ke rakhi hain - koi
  code raasta unhe khol nahi sakta.
TESTS: test_v401_no_robot.py NAYA - 41/41: robot_only
har env par False; open_robot 'off' + popen/pin/finder
kabhi nahi; open_robot_later koi Timer nahi + on_result
'off'; auto-minimize hamesha band + watcher None; main.py
me open_robot/robot_only/open-hud kuch nahi, launch
open_ui_later se; HUD voice client (/ws + getUserMedia
+ START) akshunna; #holoFace + apni SVG + state/mood
CSS wiring saari; version 3.40.1. test_robot_pet
76/76 - v3.40.1 se badle launch checks: section 2
(open_robot ab har haal me 'off'; purane '--app URL'/
'--window-size' window-khulne wale 2 check hata kar
'off' wale check), section 4 (main robot NAHI bulata),
section 6 (auto-minimize default band; main watcher
NAHI bulata; 1 naya check), section 7 (/open-hud gaya;
robot-only matrix har env par False + sirf-HUD; open_
robot_later turant 'off'; version pin 3.40.1). Robot
files ke andar ke voice-engine checks itihas ke taur
par waise hi hain - koi bartav check kamzor nahi kiya.
Regression: test_v40_emotional 45/45 stub + 45/45 asal
SDK, test_v39_voice 28/28 stub + 27/27 asal SDK,
test_v38_mouse 30/30, test_v381_capability 11/11,
test_updater_checksums 4/4, test_chrome_only 5/5
(venv python). node --check app.js + robot.js OK.
py_compile main.py + ui.py OK. checksums.txt dobara
bana (91 entries, dono pedon me).
SACHAAI: holographic chehra asal screen par kaisa
dikhta hai aur HUD seedha khulna owner ke laptop par
restart ke baad hi pakka hoga.
