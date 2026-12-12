# Changelog

## 3.1.1 – 2026-12-12

- **Controller – choose any answer**: new Contanki actions *Choice Up*, *Choice Down* and *Choice Select* for AllInOne cards. Up/Down move an orange frame through the answer rows (wrapping around, the page scrolls along), Select ticks the framed row. On a new card the first press starts at the first answer. Useful for questions with more than five options, where *Choice 1–5* run out

## 3.1.0 – 2026-11-17

Notebook and mind map are removed.

- **Removed: notebook** with its three tools: notes, to-do list with the task calendar, and the PDF viewer with the card creator (`notebook_sidebar.py`, `web_notebook/` with the bundled PDF.js, `pdf_card_types.py`, `task_schedule.py`)
- **Removed: mind map and free maps** (`mindmap_sidebar.py`, `roadmap_store.py`, the `workspace_*` modules, `web_roadmap/`, `index.html`)
- With them go their tabs in the rail, their switches and keyboard shortcuts in the settings, the "Notes and mind maps" choice in the setup wizard, their translations and the PDF.js notice. The Lucide license text moved to `LICENSE-Lucide.txt` (the artwork is still drawn from Lucide icons); the icon catalog `tools/make_assets.py` needs is now in `tools/lucide/`
- **No data is deleted**: `notebook.sqlite`, `mindmap_recovery.json`, `mindmap_web_data/` and `SmartStudy_Data/roadmaps.sqlite3` stay in the Anki profile folder. Whoever has one of these files sees a window once per profile that lists them and points to 3.0.5 (`retired_tools.py`)
- A card made from a PDF still carries its link to the PDF page. A click on it now shows a short note instead of opening the viewer
- The study plan is not affected: its PDFs open in a tab of the Smart Study browser, as before
- Saved settings of the removed tools (`notebook_enabled`, `mindmap_enabled`, `workspace_*_tab`, their shortcuts) are left in place and ignored

## 3.0.5 – 2026-11-17

A second clean-up release with a few speed-ups. Nothing visible changes.

- **Streak without the year-long scan**: `calculate_streak_from_revlog` read 370 days of the review log every time you left the reviewer (about 85 ms on the main thread with 400,000 reviews). It now reads 30, 60, 120 and 160 days, then a year at a time, and stops at the first missing day. A streak under 30 days costs about 6 ms. Old and new code were run against each other on a test collection with gaps at every window border: 46 cases, no difference
- **Today panel**: every answered card is also an "operation", so the panel's 1.5 s refresh always undercut the 4 s meant for reviewing. It now keeps 4 s while you review. Plans without an item today are no longer evaluated (that spared two card searches per topic)
- **Deck list dots**: the reviews of sub-decks are summed in one pass instead of asking Anki for the child decks of every deck on each render
- **No SoundCloud cover download**: the cover of each track was downloaded to a cache file that nothing displayed
- **Dead code removed** (about 10,000 lines, 196 files touched):
  - Python: every deck-browser command the removed classic widgets used to send, with what hung on it (plan timer, statistics info and settings dialogs, gamification reset, the HTML generators in `gamification.py`, `deadline_bar.py` and `daily_widgets.py`), the single-card PDF draft nothing called, settings defaults nothing read
  - Web: the onboarding survey screen that was already skipped, the remote news banner of the settings page that was never loaded, unused functions in the notebook, CSS rules without elements
  - Translations: 1,590 entries of removed features in `locales.py`, `web_translations.py` and the JSON catalogs (`locales.py` went from 9,480 to about 6,500 lines)
  - Files: 157 deleted, mostly controller pictures no controller maps to (`Not to add yet/`, Oculus, Vive, Wii Remote), the old toolbar icons, `statistics.html`, unused onboarding pictures
- Checked with the 15 unit tests and the GUI smoke test (18 checks), before and after

## 3.0.4 – 2026-11-15

A clean-up release. Nothing visible changes.

- **Dead code removed** (about 5,500 lines, 27 files): the hidden API chat of the assistant with its providers, streaming and the Ollama wizard (`ai_assistant.py` shrank from 1,927 to 269 lines), `chat_ui.html`, `chat_math.js` and the KaTeX library only the chat used; the HTML generators and the statistics widget of the removed classic layout; 38 unused constants, `help_dialog.py`, unused functions and 72 unused imports
- **Old API keys are deleted**: keys saved by versions before 3.0.1 (`SmartStudy_Data/ai_secrets.json` and the old entries in the collection configuration) are removed at the first start. There was no way left to delete them in the app
- **Ignored errors leave a trace**: 219 places said `except Exception: pass`. They now call `quiet.ignored()`, which behaves the same but prints the error once per place, with file and line
- **GUI smoke test**: `tests/gui/run.sh` starts Anki without a window in a throwaway profile and checks the rail, the settings page, the study plan page and the focus mode (18 checks). Against 3.0.2 it fails exactly where the settings window was broken


## 3.0.3 – 2026-11-15

- **Fix – settings window**: the settings page loads a helper script from its own folder, and Qt WebEngine refused that on some systems. The page then stopped half-way while it opened: no logo, the accent colour could not be changed, the *Browser* tab showed only its headings, the changelog was empty and *Save Settings* did nothing. The page may now load its own files, Python hands the script over if it is still missing, and one failing part no longer stops the rest. Page errors are printed instead of being swallowed
- **Focus mode while reviewing**: *Settings → General → Sidebar Visibility* has a third choice. While you review, only the card and Anki's answer bar are shown; the left rail and Anki's top bar step aside and return when you leave the review. Shortcuts, the timer, music and every tool keep working (a tool opened by shortcut still appears)
- **Review Heatmap and Life Drain are suggested, not built in**: the two modified copies are gone from the package. *Settings → Add-ons* lists them under *Suggested add-ons* with an *Install* button that downloads the original add-on from AnkiWeb. Who used the built-in heatmap (or Life Drain) is asked once after the update whether to install the original. The controller support and *Copy selections with pictures as an image* stay built in
- **Smaller package**: without the two copies and their libraries (D3, Cal-HeatMap)
- **Classic layout removed**: *Settings → Home → Layout* and the classic widgets above the deck list (Minimalist Dashboard, Advanced Statistics widget, Facts/Tasks widget, wide deck list switch) are gone. The side panel is the only home. The daily fact now has just its switch in *Home* and a topic choice
- Screenshots in the README and on AnkiWeb show the current look; the old ones (classic layout, API chat, 2.1 What's new, Persian mock-up) are removed


## 3.0.2 – 2026-11-15

- **Accent colour everywhere**: the standard theme set the petrol accent on `<body>`, which overrode the colour chosen under *Settings → Appearance*. The Today page, the deck list, the *Study Now* button and the tool bars now follow it, and the study plan window does too (it had petrol written into its stylesheet) – also at once when the colour is changed while it is open
- **Also in your colour**: the browser's loading line (was a fixed blue), the soft chips on the trophies page, the link button of the notebook and the *Highlight* tag in the news
- **Readable text on the accent**: text on coloured buttons is dark or white, whichever has more contrast with the accent – before it was always white in light mode, which was hard to read on Orchid, Orange, Forest, Dusty, Horizon and on light colours of your own
- **Icons**: the *FreeMap tutorial* menu entry had none; the assistant's *Open in browser* button and the *study* / *open* links of the study plan are drawn icons instead of characters that need a symbol or emoji font
- **Fix – study plan ⋯ menu**: after ticking an item, or any other refresh of the page, the menu did not open any more until the plan was reopened
- **Fix – Pomodoro**: switched on in the settings, the timer on the rail did nothing until Anki was restarted
- **Fix – level on the rail**: hiding *Level and streak* on the Today page reaches the rail at once instead of at some later redraw
- **Credits**: `THIRD_PARTY_NOTICES.md` now also lists Synapse, D3, Cal-HeatMap, the Lucide icons, the filter lists and SponsorBlock; the AnkiWeb description names all of them. A leftover log file is no longer shipped
- **Docs**: README and PRIVACY describe the assistant and the search engine as they are since 3.0.1


## 3.0.1 – 2026-11-15

- **Level always in sight**: a big level number with an XP bar sits at the top of the left rail, under the logo – also when the side panel is folded. A click opens the trophies
- **Shorter plan codes**: *Share → Copy code* leaves out the generated days, empty fields and deck searches that repeat a source's deck (about five times shorter: 12 308 → 2 644 characters for a large plan). On import the receiver's Anki plans the days for their own cards. Plan files and old codes import as before; Smart Study 3.0.0 asks to update for a new code
- **Setup wizard**: in the own look (petrol, accent picker with the real accents, Petrol preselected – before, the first picture set *Ocean*). *Who are you?* and *Where did you find us?* are replaced by *What do you want Smart Study for?* (study plan, focus, notes and mind maps, AI and browser, motivation): only what you pick is switched on, the rest waits in the settings. No *What's new* window and no add-on sync question right after it (the sync question comes with the next start)
- **Assistant**: the own API chat is gone. One chatbot at a time (ChatGPT, Claude, Gemini, NotebookLM) with a small menu to switch; the choice is remembered
- **Google sign-in for Gemini, NotebookLM and YouTube Music**: Google refuses a sign-in inside these sidebars. A click on *Sign in* now opens Google's sign-in in a small window with the Smart Study browser's profile, where Google accepts it; the sign-in is passed on and the site reloads signed in
- **Study plan**: the plan's head keeps *Edit, Replan, Share*; *Retrospective, Archive, Delete* moved into a ⋯ menu. A new plan starts with the *Single days* grid folded. A plan without topics says *2 new cards* instead of *2 new cards · remaining cards*. Shared plans now carry *cards only until each milestone*
- **Own background image**: *studied today* and the heatmap line sit on a soft pill in the opposite brightness of the text colour, so they stay readable on bright and dark pictures
- **Browser**: Google is the default search engine (DuckDuckGo stays the fallback when Google asks for a captcha). In the settings the keyboard shortcuts are folded
- **Settings**: texts without *launcher* and *daily facts*; the GitHub button says *Open page* (German showed *Offen*)
- **Fixes**: the rail follows a language change or a switched-off tool at once (was in the old language until a restart, and two quick changes left a second rail); the study plan window follows the add-on's language, not only Anki's; the daily challenge waits until the collection has cards; the level tooltip no longer shows a raw `<br>`

## 3.0.0 – 2026-11-14

Smart Study gets its own look. Every function is still there; where it sits has changed.

- **Rail on the left, panel on the right**: the old launcher bar and the widgets above the deck list are gone. At the left edge of the window stands a slim rail: the logo (opens the settings), the tabs *Today, Assistant, Browser, Notebook, Mind map, Trophies*, and below them Pomodoro, music and a button that folds the column away. The button in Anki's top bar hides the whole panel
- **Today**: the first tab shows the countdown to your next exam, level and streak, today's items of your study plan to tick off (cards and reviews have a *Study* button), the daily challenge and three charts – *Due* for the next days, *Reviews* per day (hover for the day and its number) and *Memory* (share remembered, share still unseen). Each chart has its own period. The sliders button chooses which parts are shown, the i explains the numbers. The challenge leaves the page once it is claimed and returns the next day
- **Only on the home screen**: while you review, the Today page stays away; the tools remain one click away on the rail
- **Tools as before**: they open as a sidebar and keep their layouts (sidebar, split view, main window, own window) – also by right-clicking a tab
- **Standard theme**: a calm neutral dark and a light look with round buttons, in Anki's own font. New accent colour *Petrol*. The older themes and accent colours stay available; who chose one keeps it
- **One palette everywhere**: assistant, browser bars, notebook, to-do, PDF viewer, mind map, trophies, music, timer, statistics, onboarding, deck overview and the study plan use the same colours and round controls
- **Settings**: tabs on top instead of the column on the left, a search over all tabs, and *Home* (formerly *Dashboard*) with *Today panel* and *Overview* – one switch and one period per chart. *News* shows the newest changes as text instead of a banner
- **Classic layout**: *Settings → Home → Layout → Classic* brings back the launcher bar and the widgets above the deck list (after restarting Anki)
- **Assistant**: the note about signing in with your own account shows on the API chat only
- **Fixes**: buttons of the panel no longer take the keyboard focus (Space stays with the card); the period of a chart can be changed inside the panel (the old drop-down did not open in a sidebar)

## 2.9.8 – 2026-11-12

- **Fix – "Toggle IO Masks" with Image Occlusion Enhanced**: 2.9.7 made the controller action press the *Toggle Masks* button of Anki's own image occlusion cards, but cards of the Image Occlusion Enhanced add-on have a different button (`io-revl-btn`, calling `toggle()`), so the action did nothing there. It now handles both kinds

## 2.9.7 – 2026-11-12

- **Controller layouts sync**: the button layouts of the built-in controller support (profiles, which profile belongs to which controller, and the answers to *Which controller is this?*) are mirrored into the collection like the other Smart Study settings, so AnkiWeb takes them to your other computers. The newer copy wins; layouts that exist only on one computer are added, nothing is deleted
- **Fix – "Toggle IO Masks" did nothing**: the controller action called a JavaScript function that Anki's image occlusion cards do not have. It now presses the card's own *Toggle Masks* button, so it works on the answer side like the M key

## 2.9.6 – 2026-11-12

- **Fix – 8BitDo Zero 2 on Linux had A/B and X/Y swapped**: over Bluetooth on Linux the pad identifies itself as a Microsoft Xbox One S controller (045e:02e0), the kernel's `hid-microsoft` driver takes it, and its face buttons arrive in the order of their labels (A, B, X, Y). The built-in definition expected Xbox positions (B, A, Y, X), so every face button did what was set for its neighbour – e.g. A did nothing on the question side while B flipped the card. Such a pad now gets its own definition, *8BitDo Zero (Bluetooth, Linux)*, chosen automatically (and selectable under *Which controller is this?*). A profile you made for it before is moved over once with A/B and X/Y exchanged, so every action stays on the button you meant; the old file is kept in `user_files/integrations/contanki/profile_backups/`. The D-pad (which this pad sends as its left stick) works as before

## 2.9.5 – 2026-11-12

- **Fix – notebook**: *open* on a PDF in the notebook handed whatever path the page sent to the system's opener (`xdg-open`, `open`, `startfile`); a path from an imported notebook could so start any file. Now only existing files ending in `.pdf` are opened
- **Fix – controller**: with a pad that reports fewer than 16 buttons in the browser (no “standard” layout), the D-pad handling for the 8BitDo Zero read past the end of the button list and failed on every poll
- **README**: new screenshots of the study plan and the browser

## 2.9.4 – 2026-11-12

- **Favourites, one click**: the + in the favourites row saves the page you are looking at, named after its title (“Herz – Wikipedia” becomes “Herz”). On an empty tab, the start page or a page that is already saved it asks for an address as before; a right click on + offers both
- **Favourites with icons, more of them**: each favourite shows its site's icon. Up to 20 instead of 4; those that do not fit into the row are in the » menu at its end, and the row re-fits when the browser gets wider or narrower. Right-click a favourite to rename it
- **“Not today anymore”**: today's card in the study plan has this button while planned items are open. It sets today's study time to what you have already done and replans: everything still open is spread over the days until the exam, finished and custom items stay. *Undo* in the message puts today's time back
- **Fix – gamification sidebar stayed light in dark mode**: since 2.9.1 the sidebar's own dark-mode check called itself instead of asking Anki, failed, and answered “light”. It follows Anki's theme again

## 2.9.3 – 2026-11-11

- **Archive and Delete in sight**: every plan in the overview has an archive and a delete button on its card (an archived plan has *Make active again* instead), and an open plan has *Archive* and *Delete* in its bar. Before, deleting was a button at the very bottom of the editor and archiving sat in the retrospective. Deleting asks first and offers to archive instead; afterwards the message offers *Undo*, which brings the plan back with its ticks – also on your other devices. Archiving offers *Undo* too
- **Drafts can be deleted**: the delete button used to appear only once a plan had been created; a draft without days could not be removed at all
- **Fix – keys in a browser page triggered Anki's shortcuts**: Anki has shortcuts made of a single key (Space and Enter show the answer, 1–4 rate a card, D opens the decks, A adds a card …), and they fired wherever the focus was inside Anki's window – also in a browser tab. Pressing Space to pause a video showed the answer of the card behind the browser instead, most visibly with the browser in the main window. Now a browser tab (and the picture-in-picture window) keeps every key without Ctrl, Alt or Meta for its page. Shortcuts with a modifier work as before, and so do the browser's own shortcuts from *Settings → Browser*, whatever keys you gave them; Esc and the function keys stay with Anki. With the focus on a card, nothing changes

## 2.9.2 – 2026-11-11

- **Address suggestions**: while you type in the browser's address field, it offers pages you visited, your favourites and the other open tabs – best match first (start of the address before a match inside it before a match in the title; among equals the page visited more often and more recently). Pick one with the arrow keys and Enter or a click. The history is kept only on this computer, in the Anki profile (`SmartStudy_Data/browser_history.json`, at most 800 pages). *Options → Suggest visited pages in the address field* switches it off (favourites and open tabs are still offered), *Clear browsing history* removes it together with the kept site icons
- **Site icons are kept**: a site's icon is stored as a small picture (`SmartStudy_Data/favicons/`), so tabs restored after a restart – which load only when you open them – show their icon at once instead of a globe
- **Drag custom items**: in the study plan, drag a custom item onto another day (today or later) to move it there; the day lights up while you hover. The message afterwards offers *Undo*
- **Ticks from two devices are merged**: if you tick items on two computers before they sync, the newer copy of the plan used to replace the older one completely, and the other computer's ticks were gone. Now the newer plan takes over the ticks it does not know. An untick is remembered with its time, so a tick you removed does not come back from an older copy, and an untick made on the other device arrives too. Ticks of items that no longer exist (after replanning) are dropped
- **Fix – AI assistant kept a processor core busy**: the two glows behind the empty chat drifted forever; moving a 72 px blur of half the page repaints it on every frame. They stand still now. Measured in the test profile with only that sidebar open and nothing happening: about 40 % of one core before, 2 % now
- **Fix – gamification sidebar**: the glow behind the badge pulsed three times (24 s) every time the sidebar opened, at a similar cost while it ran; it pulses once
- **Fix – daily limit on the last day**: the last study day before a date takes whatever did not fit before. If that put more new cards on it than the deck's daily limit while earlier days still had room under the limit, the plan complained that the limit was too low. The surplus now moves back to those days (nearest first). Plans whose last day was within the limit are scheduled exactly as before

## 2.9.1 – 2026-11-11

- **Browser, new look**: the bars were rebuilt. Tabs are on top and share the width of their row – few tabs are wide enough for their title, many get narrower together down to their icon, and the row never pushes the sidebar wider (the scroll arrows only come back when even icon-sized tabs do not fit). Below them: back, forward, reload, a wide rounded address field, and options, *open in browser* and layout as sharp line icons without the little menu arrows. Saved sites sit in a slim favourites row (Home, your sites, +). A thin line under the bars fills while the page loads
- **Address field**: while you read it shows the short address (`youtube.com/watch?v=…`, a PDF by its file name; `http://` stays visible because it is not encrypted); a click shows the whole address, selected, to edit or copy
- **Stop**: while a page loads, Reload is a Stop button
- **Middle click**: on a tab closes it; on a favourite opens it in a background tab (Ctrl+click: in a new tab). Right-click a favourite for *Open in new tab* and *Remove* – the separate “-” buttons are gone
- **Tabs**: a tab without an icon of its own shows a globe (a sheet for PDFs), so a narrow tab is never blank. While tabs are narrow only the current one shows its ×
- **Fix – touchpad glide in pages and PDFs**: after a swipe the page keeps gliding at the speed your fingers had. The glide was measured in one unit and sent in another (QtWebEngine scrolls by `angleDelta`, not by `pixelDelta`, on Linux and Windows), which made it several times too slow: a hard swipe over a PDF stopped after about one page. Measured in a test with the same swipe: 850 px of glide before, 2,550 px now, as the speed at release predicts. The glide also takes one step per screen frame instead of two
- **Fix – study plan animations and CPU**: 2.9.0 animated things that make the browser lay out or repaint large areas for every frame (every card of a view on its own, row heights, bar widths, a full-window confetti canvas, a blurred dialog backdrop, counting numbers, view transitions). Now only opacity and transform are animated, a view fades in as one layer, bars scale instead of changing width, rows fade instead of changing height, confetti gets a small canvas. Measured in the test profile with a 38-day plan: switching views eight times 81 % → 24 % of one core (14 % with motion off), ticking eight items 70 % → about 40 % (21 % with motion off)
- **Fix**: a favourite added while the browser was open landed at the far right of its row
- **Fix**: Anki's deprecated night-mode call is now really replaced in all of the add-on's own files (2.9.0 claimed so but had missed 15 files, among them the browser, which printed the warning on every repaint of its bars)

## 2.9.0 – 2026-11-11

The study plan page was rebuilt around one idea: nothing is redrawn that did not change.

- **Updates in place**: a refresh (after a card in Anki, a sync, a tick) changes only the parts of the page that differ. Nothing flickers, the scroll position stays, and the field you are typing in keeps its focus and text. Before, the whole page was rebuilt each time, which also threw away a half-typed custom item
- **Animations**: views slide over each other (forwards from the right, back from the left), blocks of a new view rise one after the other, progress bars and rings glide to their value, numbers count up, the tick draws itself and the line through a finished item runs from its start to its end, added and removed rows slide in and out, dialogs and messages fade in and out. A day you complete yourself gets a small burst of confetti. All of it is off when the system or Anki (*Preferences → Reduce motion*) asks for calm
- **Instant ticks**: a click on a box shows at once; Anki confirms in the background. If saving fails, the tick is taken back and a message says why
- **Undo**: removing a custom item or a weak-spot item shows a message with *Undo* that puts it back where it was, including its tick
- **Custom items**: *→ tomorrow* moves one to the next day; a duration at the end of the text (“… 45 min”, “… (1,5 h)”) is taken as its time. A year or a chapter number is not mistaken for a duration
- **Today**: a *Today* button appears when today's card is out of sight (also key **t**); each day shows a progress ring and, today, the time still open; the overview shows today's items across all plans and per plan
- **Mock exam**: Space or Enter shows the answer, **1**/→ marks it right, **2**/← wrong; a bar shows the time running out and the exam is evaluated by itself when it is up. A double click no longer skips a card, and a mock exam no longer shows up in another plan
- **Unsaved changes**: leaving the editor with changes asks *Save / Discard / Keep editing*, and so does closing the window. Esc closes dialogs and leaves fields, but no longer the whole window
- **Editor**: changing a date, the daily minutes or a page range no longer swallows the click into the next field; deck numbers are fetched once instead of on every redraw; removing a source asks in the add-on's own dialog
- **Dialogs**: Enter takes the main button, Esc cancels, Tab stays inside, focus returns to where it was. Selecting text and letting go outside no longer closes a dialog. Messages stack instead of covering each other
- **No stutter while reviewing**: with the study plan open, every answered card made Anki count the plan's cards on its main thread (about 0.2 s with 20,000 cards). The numbers are now collected in the background and handed to the page; while the window is minimised nothing is counted until it is shown again
- **Faster overview**: the heatmap's year of reviews is counted by the database instead of row by row in Python (0.64 s → 0.01 s on 20,000 cards with a year of history); the same for the ratings per day of a plan
- **Robust storage**: plan files are written completely before they replace the old one; a file that is no JSON anymore is renamed to `….broken-<time>` instead of being overwritten, and the copy in the collection restores the plan; plans with missing fields (older versions, scripts, another device) are completed when read, so neither the planner nor the page stumbles; a plan id that would point outside the plans folder is ignored; the list of deleted plans is trimmed after 400 days
- **Planner**: when reviews (or other plans) leave no free minute before a date, the material is spread evenly over those days instead of all landing on the last one
- **Fixes**: one broken plan no longer empties the overview or stops *Replan* for the others; an item that vanished meanwhile gives a clear message instead of an empty error; a deck that no longer exists no longer breaks the plan's numbers; opening the window while it is minimised brings it back; Anki's deprecated night-mode call (a warning on every use) is replaced everywhere in the add-on

## 2.8.3 – 2026-11-10

- **Study plan finds moved PDFs**: if a PDF of the plan is no longer where it was (moved into another folder, renamed folder …), *open* looks for it by its file name – first next to the plan's other PDFs, then in your home folder – and opens it at the right page. If it can't be found, a window asks where you saved it
- **PDFs on every device**: each computer remembers its own paths to the plan's PDFs (in the add-on's `user_files`, not synced). The synced plan only carries the file's name and size, so on a second computer the same plan finds its copy of the PDF by itself, or asks once

## 2.8.2 – 2026-11-05

- **Smooth scrolling**: after a quick swipe on the touchpad, pages of the Smart Study browser keep gliding and slow down (like in Firefox or on a phone); Anki's own pages keep Anki's normal scrolling. Switch: *Settings → Browser → Smooth scrolling*
- **Smoother switching**: sidebars (browser, AI assistant, notebook, mind map, music …) slide in from the side when they open and out when they close – a picture of the sidebar moves, so the pages are laid out only once and the motion stays smooth; browser tabs cross-fade
- **Deck list beside the browser**: when the browser (or another sidebar) leaves Anki's main area narrow, the dashboard switches to its compact form and statistics, heatmap and deadline bar step aside – the deck list fits without scrolling. The deck table uses the full width (Anki normally caps the name column at the window width minus 300 px and themes fix the table at 860 px – both cut it off), long deck names wrap, and Anki's top bar no longer loses its first links. Close the sidebar and the full dashboard comes back
- **YouTube “Allow YouTube ads?” / “Ad blockers are not allowed”**: the message is removed from YouTube's data before it shows (as uBlock Origin does); should it still appear, it is closed and the video plays on
- **Layouts for every sidebar**: the AI assistant (⧉ in its tab bar), notebook and mind map (their enlarge button) offer the same choices as the browser – sidebar, split view, main window (notebook, mind map) and own window. Own windows stay open when you open another sidebar from the launcher. Switching from one sidebar to another keeps the width and cross-fades, so Anki doesn't jump
- **Browser layout**: the window button in the browser's bar now offers *Sidebar*, *Split view* (cards and browser half and half, divider still draggable), *Main window* and *Own window*. The own window is a normal window: any size, maximise it, snap it beside Anki (e.g. Meta+←/→ on KDE/Windows) or move it to a second screen. Its size and place are remembered; videos from the study plan open there
- **Saved passwords**: after you log in on a site, the browser offers to save the user name and password. Next time the login page is filled in – you only click *Log in*. Passwords are kept in your system keyring (Linux: KWallet, GNOME Keyring, KeePassXC … via `secret-tool`; macOS Keychain; Windows Credential Manager), never in the add-on's files. *⚙ → Save and fill in passwords* turns it off, *Delete saved passwords…* removes them
- **Full screen in the browser**: the full-screen button of a video (YouTube, Moodle/Opencast …, also double-click or *f*) now fills the whole screen instead of doing nothing. Esc or the button again brings it back into its tab
- **Stay logged in**: logins in the browser (e.g. Moodle with university single sign-on) are kept when Anki restarts, until the site itself ends the session
- **Study plan → browser**: opening a video or PDF from the study plan in the Smart Study browser now puts the study-plan window aside and brings Anki with the browser to the front
- **Pinch to zoom**: touchpad pinch gestures reach the browser tab under the pointer (pages and PDFs) even when the system hands them to the window around it
- **Fix**: closing a study-plan video tab right after it changed page no longer shows an error (“wrapped C/C++ object of type QWebEngineView has been deleted”)

## 2.8.1 – 2026-11-05

- **Study-plan videos and PDFs in your default browser**: new switch under *Settings → Browser*, on by default. On: videos open in your normal web browser and PDFs in your PDF app (Okular/Evince at the right page, otherwise the default app). Off: both open in a Smart Study browser tab as in 2.8.0. Replaces the switch *Open study-plan links in the browser*

## 2.8.0 – 2026-11-05

- **Share study plans with friends**: the new *Share* button in a plan copies a code that fits into a chat message (WhatsApp, Signal, e-mail …), saves the plan as a `.smartstudy.json` file, or copies a readable day-by-day overview for people without the add-on. Shared are the days, topics, sources, milestones and video links – not your progress (ticks, mock exams, retrospective) and not the paths of PDFs on your computer
- **Import a plan**: *Import* on the study plan start page takes over a plan from the pasted message or from a file. A plan from someone else is checked and cleaned before it is stored (only web links, no file paths, sane sizes); missing Anki decks and the PDF to choose are pointed out
- **PDFs in the browser**: PDFs are shown in the browser tab with Chromium's PDF viewer instead of being offered as a download (which did nothing before). PDFs that a site sends as a download (e.g. Moodle's “force download”) are saved to *Downloads/Smart Study PDFs* and opened in the tab right away; the same link reuses its file. *⚙ → Open PDF file…* shows a PDF from your computer, and ↗ opens a PDF tab in your PDF app. Of local files, only PDFs can be opened in the browser
- **Study-plan PDFs in the browser**: *open* in the study plan opens the PDF in a browser tab at the right page (Okular/Evince are still used when *Open study-plan links in the browser* is off)
- **Address bar**: the browser shows the address of the current tab; type an address, a path to a PDF or a search (with your search engine) and press Enter. Esc restores the address, Ctrl+L (adjustable under *Settings → Browser*) jumps into it

## 2.7.0 – 2026-11-03

- **Browser tabs**: open several pages at once (+, Ctrl+T, middle click or Ctrl+click on a link); a link that wants a new window opens in a tab. Sound in a background tab keeps playing
- **Tab groups**: ▤ next to + saves the open tabs as a named group and opens it again later, in addition to or instead of the open tabs. Open tabs come back after a restart and load only when you open them
- **Study-plan videos in the browser**: links from the study plan open in a browser tab. A video starts where you stopped and is checked off in the plan once you have watched 90 % of it (80–100 % adjustable)
- **Video control from anywhere in Anki**: play/pause, 10 s back/forward, slower/faster, picture in picture and “card at this point of the video” with keyboard shortcuts that also work while reviewing, and as controller actions
- **Picture in picture**: the video plays in a small window over Anki that you can move and resize, also over the reviewer
- **Cards from the browser**: right-click selected text (“Create card from selection”), an image (“Image occlusion from this image”, opens Anki's mask editor) or a video (“Card at this point of the video”, with a link to the second). They open in Anki's Add window with the source
- **Focus mode**: hide YouTube Shorts, start-page recommendations, suggestions or comments and block sites such as Instagram or TikTok – always or only during a Pomodoro study phase. YouTube itself stays usable, e.g. for music
- **SponsorBlock**: skips sponsors, self-promotion, like/subscribe reminders and non-music parts of music videos on YouTube; categories selectable
- **New settings page “Browser”**: all of the above, with freely assignable shortcuts
- **YouTube starts faster**: with YouTube set to “device theme” every page loaded twice (about 3 s per video). Smart Study now sets light or dark as in Anki
- **Much less memory**: hidden web pages no longer keep running. After a minute out of sight a page is frozen (no CPU). Browser tabs, AI websites and YouTube Music not looked at for 10 minutes, and the music controls and the gamification sidebar after 30 minutes, are unloaded and reload when you open them again. Anything playing sound is never touched. The API chat is only frozen, so its conversation stays on screen. The SoundCloud page is unloaded when you switch back to local music, and the browser no longer starts an empty page. Measured in a test profile with music, AI assistant, YouTube Music and three tabs open and then closed: 2.85 GB → 2.19 GB after 11 minutes and 1.63 GB after 31 minutes (sum of RSS; measured with AI websites and YouTube Music still unloading after 30 minutes)
- **Gemini and NotebookLM signed in**: they use the Google sign-in of the Smart Study browser, as Google refuses most sign-ins inside the AI sidebar

## 2.6.1 – 2026-11-03

- **Controller: multiple choice cards**: on the question side, the D-pad picks options 1 (up), 2 (right), 3 (down) and 4 (left), R2 picks option 5, and R buries the card. Works with checkboxes and radio buttons of the AllInOne cards. Included as the default profile *Xbox Series*; existing profiles of yours are not changed

## 2.6.0 – 2026-11-02

- **NotebookLM in the AI assistant**: a fourth tab next to ChatGPT, Claude and Gemini. Sign in with the e-mail address of your Google account (Google does not allow "Sign in with Google" inside Anki)
- **Browser: search engine of your choice**: the new ⚙ button in the browser picks DuckDuckGo, Google, Brave Search, Startpage, Ecosia or Bing for Home and for *Search in Sidebar* (which used Google before)
- **Browser: ad blocker with uBlock Origin's filter lists**: the default lists of uBlock Origin (uBlock filters, Privacy, Badware, Quick fixes, Unbreak, EasyList, EasyPrivacy, about 129,000 filters, refreshed weekly) are evaluated by a small engine of our own (`adblock_engine.py`): blocked requests never leave the computer, and ad slots on a site are hidden. On YouTube (also YouTube Music in the streaming sidebar), a script removes the ad data from YouTube's player responses before the player reads them, like uBlock Origin's `json-prune` filter, so ads are not even requested; a second script skips any ad that still shows (e.g. ads built into the video stream). Under ⚙: switch it off, switch it off for the current site, and see how much was blocked on the page. Not supported are uBlock Origin's scriptlets, procedural filters, redirects and generic element hiding
- **Music button closes the streaming sidebar**: with *Streaming* open, the music button closes it (playback goes on), so you no longer have to click *Streaming* again
- **Background playback in the browser**: sound from YouTube, podcasts and the like keeps playing when you close the browser or another sidebar (e.g. the AI chat) replaces it. Only a page that is playing sound stays awake, and only until it has been silent for 30 seconds
- **Lighter on CPU**: a paused SoundCloud player is no longer kept awake in the background and is polled every 4 s instead of every 0.8 s (mpv every 1 s instead of 0.1 s). The dashboard's study timers only touch the page when the shown time changes, so the layout is no longer recalculated every second

## 2.5.0 – 2026-10-30

- **Coming from Synapse**: Smart Study takes over your Synapse level and XP once on start, if Synapse's is higher. Removing Synapse keeps its data in the collection and the profile folder, so nothing needs to be reinstalled. Study time since then is still credited
- **Third-party notices**: KaTeX (math in AI answers) is now listed; its license file was already included

## 2.4.1 – 2026-10-30

- **Fix – copy selections with pictures**: in night mode the text of the selection was drawn white on the white image, so only the pictures were visible after pasting. The image now always has dark text; white text colors from the card (also in single-quoted `style` attributes) no longer carry over

## 2.4.0 – 2026-10-30

- **Persian (فارسی)**: all of Smart Study is available in Persian, with a right-to-left layout in its windows, pages and dashboard widgets. Choose it under *Settings → General → Language*, in the first-start window, or leave it on *Auto* with Anki set to Persian
- **Anki itself in Persian**: five broken lines in Anki's Persian file make Anki reject all of it, so it shows English with a right-to-left layout. Smart Study applies a repaired copy and adds the messages that file lacks. Text produced inside Anki's backend stays English, and the repair turns itself off once Anki's own file works. Choosing Persian in Smart Study offers to switch Anki too
- **AI assistant**: Persian as a response language
- **Study plan**: Persian on top of German and English. Plans made earlier keep their language until you replan

## 2.3.0 – 2026-10-29

- **Same add-ons on all your devices**: Smart Study asks once per device (on the first start and after this update) whether to sync your AnkiWeb add-ons. Your add-on list then travels with the AnkiWeb sync (`smartstudy_addons` in the collection), and on your other devices Smart Study offers to install what is missing. An add-on removed on one device leaves the list; add-ons you switch off in the offer are not offered again on that device, and **Don't ask again** turns add-on sync off on that device
- **Install add-ons by code**: *Settings → Add-ons* has a field for an AnkiWeb add-on code; it is downloaded and installed right away
- **New color: Orange**, and the example wallpaper **Orange Pixel Wallpaper** with a little pixel buddy at the side
- **Your own text color** for the "Studied … today" line on a custom background (*Settings → Appearance → Studied Text → Custom*), so it stays readable on any wallpaper
- **Renamed**: the leftover "Study Plan" / "Lernplan" decks from versions before 0.2 are now called **Smart Study system data** (filtered decks only; a deck of your own with that name stays as it is)

## 2.2.0 – 2026-10-29

- **Settings sync between devices**: the Smart Study settings and the on/off switches of the built-in add-ons are kept in the Anki collection (`smartstudy_settings`), so AnkiWeb sync takes them to your other devices. Of two copies, the newer one wins. Per device stay: which copy of an add-on runs (built-in or separately installed), the launcher being open, and the "What's new" state
- **Add-ons page in the settings**: switch each built-in add-on on or off at any time under *Settings → Add-ons* (the window under *Tools → Smart Study → Built-in add-ons…* stays for options and credits)
- **Removed**: the built-in progress bar. Install [Progress bar](https://ankiweb.net/shared/info/1708250053) from AnkiWeb if you want it back
- **Faster**: the dashboard statistics are reused until a review, sync or new day changes them (before: recomputed on every return to the deck list); the deck overview only reads the last 30 days of reviews; the review heatmap keeps one cached view per screen
- **Fix – review heatmap**: settings, a new day or a profile switch now update it right away; clicking a day in the deck-overview heatmap finds the cards; the old stats window had deck and collection swapped; no more Qt5 crashes in the shortcut field
- **Fix – controller support**: unplugging a controller is noticed; pads without sticks no longer cause an error 20 times a second
- **Fix – Life Drain**: no crash when another panel sits where the bar goes
- **Fix – copy selections with pictures**: Ctrl+C keeps the image, the same selection can be copied again, and pictures with "&" in the file name are found

## 2.1.1 – 2026-10-29

- The windows for built-in add-ons, already installed add-ons, updates and the restart question now use the Smart Study look (title, grouped rows, switches, pill buttons) with shorter texts
- “Already installed” offers **Take over & delete old ones** next to **Take over**: the separate copies go to the trash instead of only being switched off (Contanki profiles are copied first)

## 2.1.0 – 2026-10-29

- **Built-in add-ons** – no separate installs needed, each can be switched off under *Tools → Smart Study → Built-in add-ons…*:
  - **Copy selections with pictures as an image** (new, on by default): select part of a card with pictures and paste it into ChatGPT or Claude with the pictures
  - **Review heatmap**, based on [Review Heatmap](https://github.com/glutanimate/review-heatmap/) by Glutanimate
  - **Progress bar**, based on [Progress bar (Fork for 23)](https://ankiweb.net/shared/info/1708250053) by Shigeyuki and earlier authors
  - **Controller support**, based on [Contanki](https://github.com/roxgib/anki-contanki) by Sam Bradshaw, with reworked detection: controllers that were connected before Anki started are found, 8BitDo Zero pads use the right button layout, and if a controller cannot be told apart (e.g. the 8BitDo Zero 2 in X-Input mode on Windows) you are asked once which one it is
  - **Life Drain**, based on [Life Drain](https://github.com/Yutsuten/anki-lifedrain) by Yutsuten (off by default)
- If one of these add-ons is also installed separately, Smart Study asks once which copy to keep; your settings are taken over
- **"What's new" window** after an update, with switches to keep or turn off what was switched on
- **AI assistant**: ChatGPT, Claude and Gemini tabs – use your own account instead of an API key
- **Music**: a Streaming sidebar with YouTube Music; the Spotify tab opens the Spotify app (Spotify's web player needs Widevine, which Anki's browser does not have)
- **Fix**: the website sidebar crashed Anki when searching (back/forward buttons were wired to Qt actions that crash on update)
- **Fix**: `build.sh` left out `theme/user_files`, the bundled theme styles

## 2.0.1

- Only one workspace tool is open at a time: opening one closes the others
- Workspace screenshots in the README

## 2.0.0 – 2026-10-29

- **Smart Study is now one complete extension**: the study planner plus a workspace with notebook, PDF viewer, mind maps, Pomodoro, music, AI assistant, website sidebar, gamification, statistics and deadlines
- The planner lives in `addon/plan/` and opens via *Tools → Smart Study → Study Plan…* or the **Study Plan** link in the top bar
- Private by design: no analytics, no remotely loaded content, no update pings; the website sidebar starts on DuckDuckGo
- First-run setup without a Terms step
- New logo, icons, rank badges, achievements, music covers, wallpapers, focus sounds and timer chimes, generated by `tools/make_assets.py`
- Daily facts are shown as text only
- The left launcher starts below Anki's top toolbar instead of covering it
- The maintenance filtered deck is named `Smart Study · Maintenance (…)`
- The `.ankiaddon` file installs into a `smart_study` folder

## 0.3.1

- The "Study Plan" link sits left of "sync", so sync stays the rightmost link in the top bar

## 0.3.0 – 2026-10-27

- **Plans sync between your devices.** They are kept in the Anki collection as well, so the normal AnkiWeb sync takes them to your laptop. Of two copies of a plan, the newer one wins; deleted plans are deleted everywhere. Your pace and settings (`profile.json`) sync too
- Plans written as files by other tools (e.g. a script) are taken into the collection on the next start or sync
- The plan window refreshes after a sync

## 0.2.0 – 2026-10-26

- No filtered decks any more. **▶ study** opens the item's own deck, the cards stay where they are
- Mock exam runs in the plan window: random studied cards, show the answer, mark right or wrong, per-topic result. Nothing is moved
- "Study weak cards" opens Anki's browser with a search for the weak cards
- Removed "Study ahead"

## 0.1.1 – 2026-10-26

- Renamed from "Lernplan" to its English name. Existing filtered decks under `Lernplan` keep working and can be deleted when you no longer need them

## 0.1.0 – 2026-10-26

First public release.

- Study plans from books (page ranges), videos, lists and Anki decks, grouped into topics
- Scheduler with study time per day, days off, single-day exceptions, new-card limits and Anki's review forecast
- Milestones and soft lab-session milestones, reserve days before the exam
- Several plans with an optional shared daily budget
- Auto checkmarks from Anki, ▶ study and 📖 open-at-page links
- Weak spots round, study ahead, mock exam
- Retrospective with measured pace, maintenance mode, archive, next plan
- Study streak and heatmap
- English and German interface, follows Anki's language
