# Changelog

Every released version of the PsyNeuView Mac app, newest first.

Generated from the published releases by `scripts/generate-changelog.sh`
in the PsyNeuView-MacApp repository. Do not edit by hand -- the next
release overwrites it. Release notes are written as the annotated tag
message when a version is cut.

Downloads for every version: https://github.com/jonhanke-nam/PsyNeuView-releases/releases

## PsyNeuView 0.6.23

_Released 2026-12-21 · [`v0.6.23`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.23)_

This release carries PsyNeuView 0.6.30.

Running and learning
- Run, Learn and Run State are now one tab, Execute. Across the top: Run, Learn, the execution mode and Reset.
- Inputs fold away under the buttons, with a one-line summary such as "5 trials". Open them to choose the trial set and edit the trials.
- After a run the results show finished, with a Step through button to step it. Trial cards have headed sections, a color key and plain values; Settings can show results as a grid instead.
- Learn has a keyboard shortcut: ⇧⌘Enter. Run has one too: ⌘Enter, which also works in the code editor.
- The button you pressed stops what it started: while running, Run becomes Stop run; while learning, Learn becomes Stop learning. ⌘. stops either.
- Run and Learn wait for each other: while one is going, the other is grayed out and says how to stop it.
- A notice at the bottom right shows what is running, for how long, how far it has got and its time limit. It shows time in tenths of a second, and quick runs finish quietly.
- Near the time limit PsyNeuView asks whether to keep going, rather than just stopping.
- Learn has its own time limit, 10 minutes by default (Settings ▸ General ▸ Running models). It counts the training only, not starting up.
- Stopping a learning keeps the weights learned so far, and "Go back to the weights before this learning" undoes it.
- A stopped run can run the rest of its trials, when the model keeps nothing from one trial to the next.

Run charts
- One chart per output port, named by node and port, in color-blind-safe colors.
- Plot nodes: chart any logged node, grouped as Inputs, Outputs and Inside the model, including values the model logs itself.
- Vectors can show as lines or as a heatmap.
- Answers by trial, for outputs with labels; pick an expected-answer input to see ✓ and ✗ with a count.
- Learn shows accuracy by epoch, outputs against targets, and your last three trainings next to the current one.
- Every chart exports as PNG, SVG, CSV or YAML, and node charts can copy the PsyNeuLink code that makes them.

The graph
- A simpler toolbar: Automatic ▾ | Custom ▾ for the layout, then Show, Nodes, Lines and Colors menus.
- Automatic still uses show_graph's arrangement by default. PsyNeuView's own layout, Standard, is a choice in the Automatic menu while we keep improving it.
- Models from the PsyNeuLink Library that ship a layout open on it, the Library layout. Moving a node there makes a custom layout of your own; the shipped one stays.
- Make your own automatic styles (My styles), and save one with a model.
- Keep several named custom layouts per model, and rearrange, flip or tidy them. Every change, including each drag, can be undone.
- Models with loops, such as the Stroop horse race, get their loop's layers in a row of their own, with no arrows drawn over each other.
- Expanding a node makes room for it, so it no longer covers its neighbours. Folding it puts everything back.
- The stepping bar reads in plain words: Run Timestep, Timestep 3 of 20, Play, Stop stepping. Badges and value pills stay readable at any zoom, and every model has a Legend.
- A node with output labels can show the nearest label (≈ red) for other values; it's off unless you turn it on.

The Inspect tab
- The tabs under the graph are now called Inspect and Execute.
- The model view has a Components section listing compositions, mechanisms and projections. Scheduling, Learning and Controller fold too. Empty sections start folded.

The code editor
- The header shows only the code: file, line and column, text size and Insert ▾. Read-only models say "Read only".
- Settings ▸ Appearance ▸ Code editor: Code colors (Classic or Calm) and how long lines wrap. While stepping, the running node's code is marked in blue.
- Its fold handle now sits with the graph, so it never meets the tabs panel's edge. Settings ▸ Appearance can keep it in the middle of the window instead.

Smaller changes
- The ⚙ Settings button is hidden by default to keep the toolbar simple; Settings… is in the PsyNeuView ▾ menu (⌘,). If you used the app before, a note says so and can keep the button.
- View ▸ Panels holds the panel toggles and arrangements, and "Reset panels".
- The Components panel starts closed at every launch. Settings can make it start open.
- The show_graph tab is now a developer setting (Settings ▸ Developer). It stays on if you used it. Developer tabs, menu items and tooltips are marked in purple.
- The status bar keeps one height and shows warnings as ⚠ 1; app updates have their own row.
- On a read-only model, hovering a port's name says why it can't be renamed and offers to save a copy.
- Settings ▸ About shows a candidate's full version and release date, and the commit PsyNeuView was built from.
- The code editor and the Inspect tab size their text with the same control: smaller, A (back to normal size) and larger.
- Parameter estimation says which kind of search space your PsyNeuLink accepts, a list or a dictionary, with an example.
- The Starting window shows long step notes in full. If GitHub briefly refuses the PsyNeuLink download during first setup, setup tries again, and can offer PsyNeuLink's PyPI release instead.

Fixed
- Expanding a circle node, or renaming a port in it, could crash the window on some screens.
- Moving a node on the graph can be undone again, on every model including PsyNeuLink Library models, and there's no longer a pause after Undo or Redo.
- With one toolbar menu open, clicking another menu's button now opens it.
- "Open the setting" in the show_graph notice keeps the setting in view.
- The Results table names each output port; the debugger's trial filter counts from 1; a model's run line is runnable Python.

## PsyNeuView 0.6.22

_Released 2026-12-18 · [`v0.6.22`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.22)_

This release carries PsyNeuView 0.6.29.

Updating from 0.6.21, this one time
- 0.6.21 downloads this update itself, and it still has the old fault: if you press Install and restart while the download is going on, nothing happens. Leave the window open until the notice says Restart to update to 0.6.22, then press that. It can take a few minutes.
- From 0.6.22 on, you can press the button at any time.

Updates
- While an update downloads, the notice at the top shows how far along it is: "Downloading 0.6.23… 40%".
- Press Restart when ready and PsyNeuView remembers it: it restarts by itself once the download has finished. Cancel takes it back.
- A slow, stuck or failed download says so in plain words, with Try again.
- Before restarting, PsyNeuView asks about unsaved changes: Save, Don't save or Cancel. It lets a file you are exporting finish first, and stops if you have typed a diary note and not added it.
- A diary that is recording goes on recording after the update.
- If you quit while an update is downloading, PsyNeuView asks first, because the download would start over next time.
- If replacing the app needs an administrator's password, the update waits for you to press Install and restart instead of downloading by itself.

Exporting files
- Exporting in the Mac app now opens the Mac's save panel and then says where the file went. This covers run results, weights, trials, copies of a model, diagnostics and the diary.
- In 0.6.21 and earlier an export from the Mac app saved nothing, and the file's text took the place of the PsyNeuView window or the window reloaded.
- In a web browser an export is a download, as before, and PsyNeuView now says so.

The Mac's menu bar
- File, Edit, View and Tutorials in the menu bar now do what PsyNeuView's own menus do. Items that can't run now are gray, panels that are showing have a check mark, and the keys you set in Settings show beside them.
- Keys that moved: ⌘N is New Model…, and New Window is ⇧⌘N. Open from Path… is ⌘O and Save a Copy as… is ⇧⌘S.
- The app's Services menu is gone. Start Server and Stop Server are in the Development menu, and Restart PsyNeuView is in the PsyNeuView menu. Stop Server asks first if you have unsaved changes.

A simpler title
- The toolbar shows the open model's name and one quiet line under it: its file, where it comes from, and "read only" when it is. The colored tags are off.
- Click the name for a card that starts with whether you can edit the model, why not, and the button that helps. It also has the format, the autosave settings and the file's folder.
- To have the tags back, turn on Settings ▸ Appearance ▸ Toolbar ▸ Show tags beside the model name.

Your code is kept when you change the graph
- With code you hadn't saved yet, deleting or adding a node, drawing a connection, adding learning or adding a condition could throw that code away and save the file without it. Now what you typed is kept and saved along with the change, and one Undo takes back only the change to the graph.
- If the code you typed can't be built, the change to the graph is refused, with the reason, and your code stays as it is.
- Choosing how the graph is shown, such as Learning, Controller, the layout or a nested composition, also keeps code you haven't saved.

Read-only models
- Why a model is read only now shows when you try to change its code, with the button that helps, instead of sitting above the code all the time. The line under the model's name still says "read only".

New Model…
- It now asks before it replaces a model with unsaved changes, as opening another model always did.

A diary of your session
- File ▸ Start diary session…, in the window or in the Mac's menu bar, records what you do with your models until you stop it: the models you open, each save with its code, each run with a short summary of its results, errors, and your own notes. Nothing is recorded until you start a session.
- A red Recording label shows in the toolbar the whole time. Press it to open the diary; Pause beside it records nothing until you press Resume.
- File ▸ Diary… shows the session, newest first, with a box for notes, and lists your earlier sessions.
- Export to Markdown saves a session as one text file: your code in blocks, your runs as tables, and your notes.
- The diary stays on this computer, in PsyNeuView's own folder, never in your project folder. It isn't part of a problem report.
- The code of each save is kept as a version of the model, so File ▸ Versions… has it too. Versions in a diary are never removed automatically.

Dictate with your voice
- Turn it on in Settings ▸ General ▸ Voice input. It starts off. A microphone button then shows beside the diary's note box, and beside the AI assistant's message box if you use the assistant.
- Hold the button and speak, or click it to start and again to stop. ⇧⌘D does the same from the box, and Escape stops. A red Listening label shows while the microphone is open.
- Your speech is turned into text on this Mac only. Nothing you say is sent anywhere, and no audio is kept. The words land in the box for you to edit first.
- PsyNeuLink names are written as in code: "transfer mechanism" becomes TransferMechanism.
- A note you dictated is marked as spoken in the diary and in the exported file. While the diary is paused, the microphone button is grayed.
- The first time you press the button, macOS asks whether PsyNeuView may use the microphone and speech recognition. If you said no, the message beside the button links to the right page of System Settings.
- In a web browser, dictation works only in a recent Chrome that can keep speech on your computer. Anywhere else the button is grayed and says why.

Check for Updates, in the window
- Check for Updates… now shows "Checking…" and then the answer at the top of the PsyNeuView window: you're up to date, a newer version was found with a button to restart to it, or what went wrong in plain words. It used to open a separate window.
- Settings ▸ General ▸ Updates ▸ Check now says the answer under the button.

Scheduling, in plain words
- The Inspector shows each composition's schedule in plain words, such as "A run ends after its last trial". The separate Scheduler tab is gone.
- A small clock sits by each node that has a scheduling condition. Settings ▸ Appearance can turn it off.
- To add a condition, pick it in the Components panel and drop it on the node that waits; the form then asks for the rest.
- A model that can never finish is shown in red, with the reason and the fixes, and isn't run until it is changed. Editing and saving always work.
- A trial that ends only when a value is reached, with nothing else to stop it, is marked in yellow, with Add a limit…. A run whose value is never reached is stopped after 1,000 passes and says where it waited.
- New conditions: When a function says yes and When a function says no, which ask one of your model's own functions.
- A new guided walkthrough, Scheduling: when each node runs. It takes about 4 minutes, with a new demo model.

Ports and element names
- Rename a port on the graph: expand the node and double-click the port's name.
- The Inspector can name each number of a port's value, such as red_ink and green_ink. The names are kept beside the model, never in its code.

Course mode
- File ▸ Start course session… records your work on an assignment. Review and hand in… shows the whole record, lets you add notes, and saves one file to hand in. Nothing is uploaded, and the AI assistant is off for the session.

A simpler top bar
- Tutorials are now inside the Help menu and the PsyNeuView menu. The Tutorials and Save buttons are hidden unless you turn them on in Settings.
- In the Components menu, compositions come first, then mechanisms, projections and functions.

The graph
- Arrows meet their nodes without corners, in fewer pieces, and follow show_graph's course more closely. A node's arrow back to itself sits where show_graph draws it, at about its size.
- Fit no longer leaves a redrawn graph off-center.
- Every option of the show_graph tab now draws on every bundled and Library model. An option with nothing to show is grayed out with the reason, and one PsyNeuLink can't draw says so plainly while the rest of the picture is still drawn.
- Clicking several show_graph options quickly draws only the newest one, and pictures no longer get slower the longer PsyNeuView is open.

Convert to Standard Format never changes your model
- Convert keeps every line you wrote. It adds only PsyNeuView's header and section headings, so all the bundled and Library models now convert.
- Convert first checks that the converted file still builds the same model and gives the same results. If anything would change, it converts nothing and says why.
- A model you can't change where it is, such as a Library model, offers Save a converted copy as… instead. Converting a file in your own PsyNeuLink checkout says so first and offers the copy.
- Revert to Original asks before it replaces code you haven't saved.
- If you edit the code while Convert is checking it, the list of what wasn't converted says it is about the earlier code, with Check again.

Read-only models
- The Components panel says a model is read only when you try to add to it, with the button that helps.
- A PsyNeuLink copy downloaded from GitHub or PyPI stays read only after you switch to another PsyNeuLink.

AI assistant
- The experimental assistant can use a ChatGPT subscription through Codex, and Test connection now works for OpenAI keys.
- If a Claude session outside the app uses PsyNeuView's MCP server, restart that session after updating.

MDF
- XOR Learning exports to MDF, and a model imported from MDF keeps its weights and settings.

Problem reports (for developers)
- Settings ▸ Developer has a first look at automatic problem reports: what a report would hold, and "See what would be sent". Nothing is sent.

Also fixed
- Running a model with one composition inside another could fail on PsyNeuLink 0.21 or newer, with an error ending "is not in Component." It runs again.
- Running PsyNeuView no longer changes files inside the app, so macOS goes on seeing it as whole and signed. Updating from an earlier version puts this right.
- A switch you had just changed in Settings, such as Autosave, could go back by itself a moment later. It now stays as you set it.
- Messages show in front of Settings and other dialogs instead of dimmed behind them.
- The Inspector no longer says "PsyNeuLink 0+unknown" when PsyNeuLink was installed from GitHub.
- PsyNeuView no longer keeps every model it has opened in memory, so long sessions stay light.
- Starting a tutorial asks about your own edits first, and tutorials start from a known state.
- Opening or importing a model asks again if you typed in the current one while the new one was opening, so unsaved code is never lost without a word.
- In the PyTorch view, nodes inside a nested composition keep their input and output colors.
- The first start after an update is much faster: PsyNeuView reuses the Python setup it already has and updates only what changed, instead of building a new one.
- The starting window's time estimates are right again: installing a PsyNeuLink update no longer says "usually about 1 s".
- PsyNeuView uses much less memory: its server no longer loads PsyNeuLink or PyTorch, and the model runner lets go of a model once it is idle.
- Importing an MDF file no longer holds up the app, and runs with the same protections as opening a model.
- A model that starts a program of its own can no longer make opening it fail with a confusing error.
- After switching PsyNeuLink in Settings, Settings describes the new one.

The shared hosted PsyNeuView
- The diary and dictation are off there.

## PsyNeuView 0.6.21

_Released 2026-12-15 · [`v0.6.21`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.21)_

This release carries PsyNeuView 0.6.28.

Versions of your models
- PsyNeuView can keep earlier versions of each model, in its own folder: never in your project folder, and never written over your files. It starts off; the first time you edit a model, a small card asks once whether to turn it on.
- File ▸ Versions… lists a model's versions, newest first, and shows how each differs from the code in the editor. File ▸ Save a version… keeps one under a name you choose, and a named version is never removed automatically.
- Restore brings back a version's code with its layout and element names; one ⌘Z undoes it. Trained weights come back only if you ask. Open as a copy writes a version as a new file beside your model.
- If PsyNeuView or your computer stops while a model has unsaved changes, opening the model again can offer them back.
- Settings ▸ General ▸ Model files ▸ Versions sets how often a version is kept, how many, and for how long.

Everything out of date, in one place
- When something a result depends on changes (the code, the inputs, the trial set, the settings or the trained weights), the status bar lists everything that is out of date, including views on tabs you aren't looking at. Those tabs get a small amber dot.
- Bring up to date redoes them in the right order, and asks first if that is likely to take more than about 10 seconds. Out-of-date results stay on screen, dimmed, until then; Undo makes them current again.
- A run remembers which trained weights it used, so training again marks it out of date.
- If you prefer, quick runs can be redone automatically: Settings ▸ General ▸ Running models. Training is never redone automatically.

The PsyNeuView menu, and Help
- The word "PsyNeuView" at the left of the toolbar is now a menu: About PsyNeuView (with the version numbers), Check for Updates…, Settings…, Restart PsyNeuView and Restart model engine. The Mac app's own menus match.
- Help lists Tutorials and walkthroughs first, then Keyboard Shortcuts, View Logs and Report a Problem….
- About is in one place, Settings ▸ About, with Copy versions and how long starting up usually takes on this Mac.
- Settings also has Check now for updates, Start a report…, and, with developer mode on, the app's developer tools.

Starting up and updating
- The starting window says "Taking longer than usual" only when a start really is slow compared with this Mac's own starts of the same kind. Steps that are slow for a known reason say so.
- Each start's step times are kept on this Mac only, and summarized in Report a Problem and the Logs window. Nothing is sent anywhere.
- A newer update replaces one that was already downloaded and waiting, and the update button names the version it installs.

Saving
- A change made while a save is still finishing stays marked unsaved until you save it.
- With autosave on, the toolbar's Save button hides. Settings ▸ Appearance ▸ Toolbar ▸ Show Save button can keep it always, or never. File ▸ Save, ⌘S and the unsaved dot are always there.

The walkthrough ring sample
- In Settings ▸ Tutorials, the sample ring has a caption and pulses only briefly after you change it or point at it.

The shared hosted PsyNeuView
- Versions are off there, and the question is never asked.

## PsyNeuView 0.6.20

_Released 2026-12-11 · [`v0.6.20`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.20)_

This release carries PsyNeuView 0.6.27.

A menu bar
- The toolbar reads like an app's menu bar: File, Edit, View, Tutorials and Help. Undo, Redo and Save are still one click on the row.
- File: New Model, Open from path, the model catalogs, Open Recent, Import (a model or project, MDF, or a GitHub repo), Save, Save a copy as, and Lock this model.
- Edit: Undo, Redo, History and Add component. View (the old Layout menu): the panels, the standard layouts, Reset panel layout, fitting the graph, Tidy inputs and outputs, and Model diagnostics.
- Once one menu is open, pointing at another opens it; the arrow keys move through menus and submenus, and each row shows its shortcut.

A new model starts blank
- File ▸ New Model opens to an empty model: one composition, with a hint and a button that opens the Components panel. Run, Learn, Scheduler and show_graph say to add a node first instead of showing an error.
- The name comes filled in (new_model_1, or the next free number), so Enter takes it; the name is checked as you type. Choose Simple pathway under Start from for the old two-node starter.
- The mini Stroop lesson now builds its model from a blank start, with the inputs below the response.

The Components panel
- Each icon in the strip opens the same folding tree as the open panel, starting at its category; components come first and groups below them, and folds stay as you left them. The keyboard moves, opens and closes folds, and picks.
- Drag the open panel's edge to make it wider or narrower; it remembers the width, and double-click puts it back.
- Recent is a setting, off by default (Settings ▸ Appearance ▸ Components panel): the last few used, those used in the last hour (or a time you choose), or those used this session, with Clear recent components.
- Mechanisms and ProcessingMechanism use an oval icon, the shape of a mechanism on the graph. LeabraMechanism, deprecated in PsyNeuLink, is no longer in the panel; models that use it still open and run.

Placing components
- A component you pick up stays picked up: each click on the graph places another, until Esc or Done, and each is its own Undo. Clicking the component again keeps it picked up. Prefer one at a time? Settings ▸ General ▸ Editing the graph ▸ Place once.
- You can see when you're placing: the strip shows the picked component with a +∞ badge, an outline follows the pointer, and a hint bar has a Done button.
- Placing quickly writes each component into your code once, under its own name.

The Inspector
- Click a node's name at the top of the Inspector to rename it; for nodes you placed, the name changes everywhere your code uses it.
- A Size field at the top of Ports sets how many units each input has, written into your code as input_shapes. Each is one step to Undo.

Running and training
- A run that never finishes can be stopped (Stop, or ⌘.), and has a time limit (two minutes unless you change it). The trials that finished are kept, and the Run tab says which trial was running and why it likely stuck.
- A Learn whose loss blows up finishes and says so, with a suggestion to try a smaller learning rate.
- After a Learn, the next Run shows its trials live again.
- + Add trial copies the last trial instead of adding zeros.

The graph and tooltips
- A line between two stacked nodes is drawn straight, center to center.
- Every tooltip is the app's own: never cut off at the window's edge, shown for the keyboard as well as the mouse, and Reduce motion is respected. A node's tooltip gives its name and PsyNeuLink type.
- The menu bar keeps the model's name whole in a narrow window.

A model engine crash is never silent
- If the model engine crashes while opening or running a model, PsyNeuView restarts it and says so, and Report a Problem includes the crash.

## PsyNeuView 0.6.19

_Released 2026-12-09 · [`v0.6.19`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.19)_

This release carries PsyNeuView 0.6.26.

Building a model from the graph
- Add learning: select a pathway, right-click and choose Add learning to this pathway…. Only the kinds of learning that fit are offered (backpropagation, reinforcement, TD). PsyNeuView writes PsyNeuLink's own call into your code, and the Learn tab can train straight away.
- Add a controller: right-click a composition and choose Add a controller to this composition…. A dialog asks, in plain words, what it watches, what it changes, what it aims for and how it searches, then writes PsyNeuLink's own code. Run shows the value it chose on each trial.
- Add a port: right-click a mechanism ▸ Add port, or + Add port… in the Inspector.
- Each of these is one step to Undo, and if PsyNeuLink can't build the result, nothing changes and you see why.

Trial sets and learned weights
- The Run and Learn tabs always show a Trial set selector. Make, save, copy, rename and delete trial sets in your code; import trials from CSV, YAML or JSON (with a preview); export a set.
- Learned weights carry on, as in PsyNeuLink: a Run after a Learn uses them, and a second Learn continues from them. The tabs say which weights are in use. Save trained weights keeps them beside the model, and opening it offers to use them.

Nothing left out of date
- Results know what they were computed from. Change the inputs, trial set, settings or code after a Run or Learn, and the results, charts, Run State, the trace bar and the values on the graph stay, dimmed, with a note and a Run again button. Undo and they are current again.

The Components panel
- Nothing in it breaks a model. It uses PsyNeuLink's own class names and groups; clicking a projection lets you click its sender, then its receiver (the order is a setting); parts PsyNeuLink usually builds for you are under Show advanced components; read-only models offer Save a copy….
- The icon strip has clearer tooltips, an optional label under each icon, and a base tag that never gets cut off.

The graph
- Lines follow one set of goals: nothing hidden, then show_graph's own course, then the least overlap, the shortest lines and the fewest bends. Self-loops travel downward (a setting). Line ends on a node never meet at one point.
- The Legend opens where its button is, stays on screen, and can be dragged to any corner.
- Composition buttons are larger, with a size setting, and stay clickable when zoomed out; double-click or Enter expands a collapsed composition.
- Input and output outlines are 1 px thinner; PsyNeuLink labels show on the value pills.

Errors, recovery and a steadier page
- A model error keeps its full traceback under Show details, with Copy; the diagnostics report includes recent errors.
- After an error the model engine recovers by itself; Help ▸ Restart model engine is there as a last resort. Renaming a mechanism in the code no longer breaks later builds.
- Saving, and errors while you type, no longer move anything on the page.

Comfort and control
- Reduced motion is respected everywhere (Settings ▸ Appearance ▸ Motion).
- Settings ▸ Appearance ▸ Pointer ▸ System arrow and hand uses your Mac's own pointers over the graph.
- Settings ▸ General ▸ GitHub ▸ Connect to GitHub can stop everything PsyNeuView sends to GitHub.
- Open from path… uses the system file picker.
- Interface text is in US English by default; UK spelling is a setting. PsyNeuLink's names and your code never change.

For developers: the experimental AI assistant
- When it can't take a message, it says why in plain words (for example, that no API key is set), with a button to the right setting.

## PsyNeuView 0.6.18

_Released 2026-12-08 · [`v0.6.18`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.18)_

This release carries PsyNeuView 0.6.23.

The graph: clearer, and nothing covers it
- Lines keep a clear gap from nodes they don't connect, and go round nodes rather than through them, even where nodes sit close together. Set the gap in Settings ▸ Appearance ▸ Lines between nodes (0 to 24, 8 by default).
- Line names never overlap each other or cover a node, and the same goes for the scheduling conditions' badges.
- With Learning shown, no line runs through a learning diamond.
- The trace bar no longer floats over the graph; it sits at the top of the bottom panel. Fit keeps the graph clear of the Legend and the zoom controls, and notices such as "Saved" never move the graph or cover a node.
- The graph fits itself again when its space changes (a panel opens, closes or is resized, the window is resized, or a run's trace starts). If you have zoomed or moved the view yourself, it is kept. Each of these automatic fits can be undone with ⌘Z.

The graph and show_graph agree
- The graph and the show_graph tab share one Learning choice and one Controller choice. Like show_graph, learning parts start hidden, with a short notice above the graph and a button to show them.
- The show_graph tab's Fit now fills the panel and centres the picture, and fits it again when the panel or window is resized.
- The view menu's "Flatten (all compositions)" is now "Nested (all compositions)", the word PsyNeuLink's developers use.

Panels
- The panel with the Inspector, Run and Run State tabs can sit at the bottom (the default) or on the right, where the graph keeps the window's full height. Drag the empty part of its tab bar to the right or bottom edge, use the dock button, or choose in Settings ▸ Appearance ▸ Panels. Each position remembers its size.
- The tabs that open and close the code editor, the bottom panel and the Components panel sit at the middle of each panel's edge. The Components panel opens and folds like the others, can no longer disappear, and opens the way you left it.
- Layout ▸ Reset panel layout puts every panel back as on a new install, with an Undo button.

The model's name, in full
- The model's name gets first claim on the toolbar, so long names show in full. The badges beside it are short word chips; "FREE-FORM" is now "Python script · not standard format", and clicking it explains what that means and offers to convert the model.
- If you saved your own layout for a reference model and a newer one has since shipped, opening the model says so, with "Use the updated layout" and "Keep mine". Nothing changes until you choose.

PsyNeuLink labels
- Labels show in the Inspector, the Run tab, the trial cards and Run State. Type a label (such as "red") instead of numbers in the Run tab; a label you're still typing isn't marked as wrong.
- Edit a node's labels in the Inspector, and PsyNeuView writes them into the model's Python.
- A new example, Stroop With Labels, is in Open ▸ Demos under Examples, with a page explaining how labels work.

Tutorials
- A finished tutorial step waits for you to press Next, and tutorials have a Back button.
- A projection's matrix now has one box in the Inspector, the one that edits the code, so a step that asks you to change the matrix no longer gets stuck.

Opening and running models
- Opening a model allows 120 seconds; after 10 seconds the status bar says "Still building the model", with a Cancel button that really stops it.
- A brief network drop during an update or setup no longer makes it fail, and downloading PsyNeuLink's source no longer fails on a Mac when two of its branch names differ only in capital letters.

For developers: try the experimental AI assistant
- PsyNeuView includes an AI assistant that can look at the open model and suggest changes. Each suggestion appears in the Assistant tab, where you accept or reject it; any Python it writes must be read and approved by you before it is opened, run or exported.
- It is off by default and has not yet had its outside security review. While it is on, what you let it read (the open model, and files in folders you choose) is sent to the language model's service.
- To turn it on: Settings ▸ Developer ▸ "AI assistant (experimental, not yet security-reviewed)", then restart PsyNeuView and connect Claude in Settings ▸ AI assistant.
- While it is on, a run that could reach a file the assistant wrote goes to a fresh, sandboxed process until you review that file. PsyNeuView checks its own safety code against the fingerprints it shipped with and refuses to run models if it has changed, and on a Mac ordinary model runs can no longer change PsyNeuView's own code. For the strongest protection, tick "Sandbox every model run while the assistant is on (stricter)".
- How to try it and report a problem: https://github.com/jonhanke-nam/PsyNeuView/blob/devel/docs/ai-assistant/trying-it.md

## PsyNeuView 0.6.17

_Released 2026-12-01 · [`v0.6.17`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.17)_

This release carries PsyNeuView 0.6.19.

The graph matches show_graph
- With learning shown, a projection that learns is drawn as show_graph draws it: a diamond between its sender and receiver, with the learning projection ending on it.
- A loop from a node to itself is placed on a side of the node that no other line comes near, so it never lies on another line.
- In "Like show_graph", lines that show_graph itself draws on top of each other are gently nudged apart, so every arrow can be seen.
- The flattened view takes show_graph's shapes and layouts from the model's outermost composition, not from a composition nested inside it.
- Auto Layered lays out the same folds the same way, however you got there.
- Reading a model to draw it no longer changes the model (EGO's EM kept gaining an extra connection each time).
- A new automatic check makes sure no change hides more of the graph than today.

PsyNeuLink labels
- The Inspector shows a node's PsyNeuLink input and output labels, grouped by port.
- Run and Learn accept a node's labels in place of numbers: a port's field suggests its labels and shows the value each one stands for. Anything that isn't one of the port's labels is flagged before running.
- The Inspector's text for a port is now called its "display name", so "labels" always means PsyNeuLink's labels.

Reliability
- A model edited twice within the same second runs the new code, not the old.
- PsyNeuView saves a model in one step, and the outside-edit watcher waits for a save to finish, so your own saves are never reported as outside edits.
- Opening a model that uses "from psyneulink import *" no longer looks like an outside edit to another window.
- When PsyNeuLink's own code changes in a local checkout, each window reloads the model in the view it was showing.

Accessibility
- Each trial card in the Run panel can be reached with Tab and opened with Enter or Space.

New in rc2

Faster
- A second run, and a switch back to a model you had open, reuse the model PsyNeuView already built instead of building it again.
- The first run after opening a model reuses the build the open made.

PsyNeuLink labels: results and editing
- Run results show each value's PsyNeuLink output label, in the trial cards, the table and the exports, and a run's results can be exported as CSV.
- The Inspector can add, rename, change and remove a node's PsyNeuLink labels; each edit is written into the model's code.

Dragging and layout
- A node dropped on another moves just clear as it lands, so the next open draws it where it was saved. No node you didn't touch moves.
- When show_graph's layout arrives late, the view fits to it, and a node you are dragging is not moved out from under you.
- Fit takes in everything drawn, so a loop from a node to itself is never cut off at the edge.

Helper files next to a model
- A model's own folder comes first when it imports a helper file, also when a run reuses an earlier build, so a model never picks up another model's helpers.

Element names
- The file that names the elements of a model's values is now <model>.elements.yaml. An existing <model>.labels.yaml is still read, so nothing needs renaming.

Reliability
- Fixed a rare crash in the results chart: a run whose log held a trial with no value no longer takes the page down.

## PsyNeuView 0.6.14

_Released 2026-11-23 · [`v0.6.14`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.14)_

This release carries PsyNeuView 0.6.16.

Drawing connections
- Drag from a control mechanism to a mechanism, and choose the parameter it controls. Drag from a gating mechanism, and choose the port it gates. Drag a learning mechanism onto an arrow, and it trains that arrow.
- While you drag, the places you can drop pulse with a teal glow, and the one under the pointer holds steady. With Reduce Motion on, the glow doesn't pulse.
- The line you drag looks like an arrow being drawn.
- A click on a node never adds a connection; only a drag does.

Shaping arrows
- Select a smooth arrow to see handles at its ends and bends, as in Illustrator: drag a handle to shape the curve, or a bend to move it. Double-click a handle to let the curve choose again. Each drag is one Undo step, the arrow's menu has Reset shape, and shapes are saved with the layout.
- Smooth curves are softer by default. Arrows already shaped in a saved layout keep their curve until you reset them.

Colours
- Node role colours match PsyNeuLink's show_graph exactly, including learning orange and probe pink.
- Component colours that were too pale to see on the Components panel are darker.

A cleaner look
- The toolbar's buttons are all one height.
- Code is shown in SF Mono.
- The Scheduler's text-size buttons match the Inspector's.
- Right-click menus near the window's edge open inwards, so the whole menu stays in view.
- The diagnostics bar is grey for information and amber only for warnings.
- Menus and buttons use a single "…" character.
- Settings… is no longer in the Layout menu; the gear and Command-comma open it.
- The Inspector's "customized · at default" legend shows only when something is customized.
- The Run panel's controls are all one height.

Files and windows
- With two models open from the same folder, both are watched for changes made in other programs. If a model can't be watched, its window says so.
- A window opening or closing while others update no longer interrupts the "who else is here" list.

Tutorials
- Every tutorial and guide picture now shows the app as it looks today.

## PsyNeuView 0.6.13

_Released 2026-11-22 · [`v0.6.13`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.13)_

This release carries PsyNeuView 0.6.15.

The graph
- A Fit button in the graph's corner brings the whole graph back into view after you've moved or zoomed it. Command-9 or Shift-1 does the same; Command-0 shows the graph at actual size. Settings > Appearance can show the word "Fit" on the button instead of its icon.
- The window's own Actual Size is now Option-Command-0, so Command-0 goes to the graph.
- The graph library's credit no longer sits in the corner of the graph; it is listed in About, with the other credits.

Components panel
- Every component in the Components panel has its own icon, so you can tell them apart at a glance. Some icons are adapted from MetaCell's PsyNeuLinkView, used with permission; the rest are new.

Help
- A Help menu lists every keyboard shortcut, marks any you've changed from the default, and links to Settings > Keyboard shortcuts to change them. Help > Keyboard Shortcuts in the Mac app's menu bar opens the same list.

## PsyNeuView 0.6.12

_Released 2026-11-18 · [`v0.6.12`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.12)_

This release carries PsyNeuView 0.6.14.

Starting and setting up
- If PsyNeuView was quit while it set itself up after an update, the next start finishes that setup, instead of waiting forever on "Starting the server".
- If the server can't start, the starting window says so straight away, with the reason, instead of counting the minutes.
- If your Mac isn't connected to the internet while PsyNeuView sets itself up (for example, just after it wakes), setup finishes from what it has already downloaded. If it can't, it tells you to connect and click Try Again.
- Switching or updating PsyNeuLink in Settings is several times faster: it uses the same fast installer as setup, and reuses what setup already downloaded.
- Setup installs exactly the package versions this release was tested with.

Editing code
- The graph follows the code you type without a busy wheel, and a typo or an undefined name is shown at once, before the model runs. Settings > General > Model files > Update the graph while typing sets how soon, or Off to update when you save.
- An undefined name inside a scheduling condition is shown as an error on its line, every time, instead of being quietly skipped.

The graph
- Advanced Graph View Options > Interface nodes (CIMs) shows them at once, without saving first.
- A click anywhere in or on a node selects it, including at its edge with ports shown.
- Clicks follow the Mac's conventions: Control-click or right-click shows a menu and selects what you clicked; Command-click and Shift-click add to or take from the selection. Arrows and the empty canvas have menus of their own.
- In the Components panel, click a component, then click the graph where it should go. Option-click puts down several; Esc puts it back.
- Input and output outlines are thinner, closer to the other nodes.
- Draw a connection by dragging from one node to another; if the receiver has several inputs, you choose which.
- Arrows have their own menu, with Rename… and Delete; a scheduling arrow's menu edits or deletes its condition.
- The node menu acts on everything selected: delete several nodes in one step that one Undo reverses.
- A component placed by clicking inside a composition goes into that composition.
- Nodes sit closer together and arrowheads are larger by default; Settings > Appearance > Spacing changes it.
- A click inside an open composition's frame goes to what's under it; the frame's header still selects the frame. A click on a node is never taken by an arrow passing over it.

- While you drag a connection, the nodes it can go to light up, and the others say why not. Dropping on a collapsed composition connects into one of its inputs.

Tutorials
- Every tutorial starts from a fresh copy of its model, with nothing selected and the graph shown as a new window shows it; your own copy of the model is never touched, and your view settings come back afterwards.
- If you change the code partway through, the tutorial bar offers to undo your edits since the step began, or to start the tutorial over.
- Leave a tutorial partway and start it again: it offers to resume at the step you left.
- Replacing unsaved work offers to save it first.

Settings and files
- Settings > Appearance > Busy wheel > Style: choose how the busy indicator looks, including a PsyNeuLink-style network.
- Settings has a search field: type part of a setting's name to find it in any section.
- Every open window watches its own model file, so an edit made in another program is always picked up.

PsyNeuView is spelled one way everywhere now; settings saved under the old spelling carry over.

## PsyNeuView 0.6.11

_Released 2026-11-10 · [`v0.6.11`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.11)_

This release carries PsyNeuView 0.6.13.

- Walkthroughs are narrated by Heart, the recorded voice, for everyone. If you had chosen one of your Mac's voices before recorded voices came (often Karen), that choice gives way to Heart once. You can still choose any voice in Settings ▸ Tutorials and Voice ▸ Voice, and that choice is kept.
- The recorded voices now play in the Mac app. Before, they could fall back to your Mac's own voice.
- While a walkthrough is running, Settings and other dialogs stop above the walkthrough bar, so the bar no longer covers their last rows.
- A node's right-click menu is drawn above the walkthrough's pulsing ring.

## PsyNeuView 0.6.10

_Released 2026-11-09 · [`v0.6.10`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.10)_

This release carries PsyNeuView 0.6.12. Version 0.6.9 was never released to everyone, so its changes are included here.

- Walkthroughs are now narrated by a recorded voice that comes with the app and sounds the same on every Mac. Heart is the default, and Michael is the other choice, in Settings ▸ Tutorials and Voice ▸ Voice. Your Mac's own voices are still there. Turn narration on with the speaker button on the walkthrough bar.
- The app opens with the graph alone. Press Command-1, 2, 3 or 4 to show or hide the graph, code, Inspector and Components panels. A layout you already chose is kept, and tutorials show every panel, then put your layout back.
- The graph looks more like show_graph: bigger node text, smaller nodes, the same green, red and purple, heavier input and output outlines, octagons for feedback senders, and rectangles for collapsed compositions. Hover over a shape to see what it means. The "view only" tag on a node is now hidden unless you turn it on in Settings.
- Inputs sit on the bottom and outputs on top in the default layout, and three reference models were re-arranged to follow this. Reference model copies you already have keep their old arrangement.
- A new setting, Settings ▸ Appearance ▸ Keep inputs on the bottom and outputs on top, applies this to automatic layouts (on by default) and can also hold inputs and outputs on their rows while you drag. The Layout menu has Tidy inputs and outputs for a saved layout.
- A composition's corner buttons are bigger and now work as named: Enter, Inset and Collapse. Undo and Redo after them put your view back and name the step, such as "Entered EM". Undo in the flattened view no longer changes the nested view's saved layout.
- An expanded composition no longer lands on the nodes around it, including when you drag it, and connections now reach the nodes inside it after you collapse and expand it.
- There is now one busy wheel, always in the middle of the window, with the time it has been waiting below it. You can move the time to the centre of the wheel or turn it off in Settings.
- If you try to hide the last panel, an alert says why and what to do. You can allow a blank screen in Settings, and choose which panels open when a model loads on it.
- A tutorial now asks before you leave it or start one over your work, and can open in a new window.
- You can now bend an arrow or move its ends in any layout: in Auto, the layout switches to Custom where it stands. A reshaped arrow is saved straight away and can be undone, and Undo puts the layout back to Auto if the reshape had switched it to Custom. Moving an arrow, or the graph reloading after an edit, no longer moves nodes, and shaped arrows keep their shape.
- Dropping a new .py file onto the app now adds it to your models folder and opens it, instead of failing.
- Clicking Open no longer spins the busy wheel while PsyNeuLink's examples are checked.
- Problem reports now include one timestamped timeline of your actions, errors and delays. Action logging can be turned off in Settings.
- The local server is now stricter about which requests it accepts. This is a security improvement, and we recommend updating.

## PsyNeuView 0.6.8

_Released 2026-11-03 · [`v0.6.8`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.8)_

This release carries PsyNeuView 0.6.10.

- The show_graph tab, the Like show_graph layout, Learn and MDF export now work on PsyNeuLink library models that run themselves when loaded, such as the Botvinick conflict-monitoring model and Montague, Dayan and Sejnowski (1996). Before, they showed an error instead.
- Undo while autosave is on no longer says "Couldn't get show_graph's layout … File not found", and the graph keeps its layout.
- When a model's own code fails, the message says what kind of error it was and on which line, instead of showing just a name.

## PsyNeuView 0.6.7

_Released 2026-10-31 · [`v0.6.7`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.7)_

This release carries PsyNeuView 0.6.9.

- The graph gets most of the window: the code editor starts narrower and the panels below it shorter. Fit now fills the canvas, with a small even margin.
- Text is about 10% bigger by default. Settings > Appearance > Text size offers Small (the old size), Default and Large.
- Nodes show just their name by default, as PsyNeuLink's show_graph() draws them. "Type and role tags" brings back the tags and functions.
- Lines between nodes have their arrowhead at the end, where they meet the node they feed.
- One "Advanced Graph View Options" panel replaces the row of toolbar toggles and the More menu. It stays open while you change things, and groups the options as Nodes, Layout, Lines and What the graph shows.
- Ports are hidden by default. "Show ports", in the same panel, shows them on the graph and in the Components panel.
- The dashed scheduling arrows are hidden by default. Turn them on in Settings > Appearance.
- Settings > Appearance > Components panel chooses whether the panel opens as the word list or the icon strip.
- "Watching for changes" now sits at the end of the diagnostics bar. Click it to see what it means, or to pause it.
- Clicking the "read only" tag explains why a PsyNeuLink file is read only and offers Save a copy as….
- Menus open above the tutorial's highlight ring instead of behind it.
- A new PsyNeuLink Tutorials section in the Tutorials menu walks through PsyNeuLink's own tutorial, step by step, in fourteen lessons: the Tutorial notebook (mechanisms, compositions, projections, the Stroop model, a pretrained Stroop model, building compositions) and the Basics and Primer (configurations, execution, control, parameters, displaying and logging, learning, customization).
- The tutorial's highlight goes round a small button or tab instead of cutting through its label.
- Models with control loops are laid out the right way up.
- Changing a function's parameter in the Inspector edits only that mechanism's function, and keeps the file valid.
- The Cognitive Neuroscience Course is hidden from the Tutorials menu by default. To take it, untick Settings > Tutorials and Voice > Hide the Cognitive Neuroscience Course. The setting links to the course's source.
- Closing Settings stops the voice sample.
- The busy wheel no longer spins at startup while PsyNeuView checks which execution modes are available.
- Settings > Pointer size now also sizes the hand pointer, and the arrow shows over a line's control points.
- In the Open menu, a section's name stays on one line beside a long folder path.
- The tutorial pictures in the documentation show the current look.

## PsyNeuView 0.6.6

_Released 2026-10-27 · [`v0.6.6`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.6)_

This release carries PsyNeuView 0.6.8.

- A spinning wheel shows whenever PsyNeuView takes longer than 0.2 s: saving, undo, loading, layouts, runs (Settings > General > Busy indicator).
- With narration on, the line being read leads the tutorial bar under a "Narration" heading, with the voice in use, and lights up while it's spoken. Click "Narration" to choose the voice.
- Tutorials mark what to look at with a thicker, pulsing ring instead of a gliding arrow. Settings > Tutorials and Voice > Highlight sets its thickness, pulse and colour, and can bring the arrow back.
- The ring no longer runs over text next to what it marks.
- New pointer choices for the graph: a crosshair and a circle, which show exactly what you're pointing at (Settings > Appearance > Pointer).
- Node outlines are 4 px by default, so the graph reads more clearly, and the lines between nodes have their own width setting (Settings > Appearance > Lines between nodes).
- Settings > Developer lists the most useful settings first. "Developer mode" is now "Show what's still under development", last.

## PsyNeuView 0.6.5

_Released 2026-10-27 · [`v0.6.5`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.5)_

This release carries PsyNeuView 0.6.5.

- Developers can test new versions before everyone else: Settings > Developer > Get release candidates. Your usual update notice then also offers release candidates, labelled as such.
- With narration on, a speaker marks the caption being read aloud, so you know which line you're hearing.
- Long tutorial titles wrap instead of pushing the buttons onto a row of their own.

## PsyNeuView 0.6.4

_Released 2026-10-26 · [`v0.6.4`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.4)_

This release carries PsyNeuView 0.6.4.

- The tutorial bar gives each step's text full-width lines above its buttons, instead of a narrow column that made the bar tall.
- The tutorial's highlight stays inside the window, so it outlines the toolbar instead of drawing a stray line across the window.

## PsyNeuView 0.6.3

_Released 2026-10-26 · [`v0.6.3`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.3)_

This release carries PsyNeuView 0.6.3.

- The update notice says when the waiting version was released, and About says when the app was built and PsyNeuView released.
- Node outlines are heavier and set by one width in Settings > Appearance; emphasis and selection scale with it.
- Settings > Appearance > Scheduling arrows can hide them, as show_graph does.
- Models open in the flattened view. Each view keeps its own Auto or Custom layout, and edges are shaped only in a custom layout.
- Like show_graph matches show_graph more closely: frame sizes and headers, edges into an open composition, learning with nested compositions, and Input above, Output below.
- Parallel projections keep to their own ports, and Layered no longer overlaps wide boxes.
- Fit always shows the whole graph, edge curves included.
- Every tutorial step now has a spoken caption, and the tutorial screenshots are up to date.
- Fixed: the autosave delay is kept however Settings is closed.

## PsyNeuView 0.6.2

_Released 2026-10-16 · [`v0.6.2`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.2)_

This release carries PsyNeuView 0.6.2.

- Models now open in the Like show_graph layout, arranged the way PsyNeuLink's show_graph() draws them. Layered, Radial and Force are still in the layout menu, and Settings > Appearance > Automatic layout picks the one models open with.
- The Layered layout works with a nested composition opened in place: its members stack in one column inside its frame, instead of the layout failing.
- The Force and Radial layouts work in the flattened view: compositions keep their size and don't overlap, and Fit shows the whole model.
- If you run your own PsyNeuView checkout and it is older than the one included with the app, an app update now switches to the included copy and says so. Your checkout is kept, and you can switch back in Settings > Developer. On other launches you're asked instead.
- Settings, About and problem reports show your checkout's PsyNeuView version.
- When PsyNeuView's history has been rebuilt, the app offers to move your checkout onto it, keeping your own commits on a backup branch.
- Fixed: the app could occasionally wait forever on a quick command that had already finished, such as a git check while starting.

## PsyNeuView 0.6.1

_Released 2026-10-15 · [`v0.6.1`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.1)_

This release carries PsyNeuView 0.6.1.

- A new layout, Like show_graph, arranges a model the way PsyNeuLink's show_graph() draws it: the same rows, order and bottom-to-top flow. Pick it from the layout menu in the graph toolbar.
- In that layout the arrows follow show_graph's own curves too. Move a node and its arrows go back to normal routing.
- Settings > Appearance > Automatic layout chooses how models are arranged when they have no layout of your own: Layered, Like show_graph, Radial or Force.
- Opening a model in the Like show_graph layout is about as fast as Layered, and switching back to it is instant.
- The show_graph tab no longer works in the background when it isn't open, so models open and reload faster.

## PsyNeuView 0.6.0

_Released 2026-10-13 · [`v0.6.0`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.6.0)_

This release carries PsyNeuView 0.6.0. PsyNeuView and its Mac app are now open source (Apache-2.0).

- After an update, the window always shows the new version. Before, it could keep showing an older page, with features like Autosave or the new arrow pointer missing.
- When an update is waiting, the toolbar says so, with Install and Later.
- Editing the same model in PsyNeuView and another editor (such as PyCharm) no longer overwrites the other editor's changes, and "Load from disk" always reads the file as it is now.
- Walkthrough narration reads in a good built-in voice; choose the voice and speed in Settings > Tutorials and Voice, with a sample and help getting better voices.
- The walkthrough bar's text is larger and easier to read; the Tutorials menu's sections fold.
- The graph legend starts folded; Settings > Appearance chooses.
- Toolbar buttons no longer break onto two lines in a narrow window.
- Exporting to MDF warns about parts of a model that won't survive the round trip.
- See a layer's values as a grid, like the Hopfield letters.
- Report a Problem makes sure the report file is attached, by Gmail, Outlook or Share, and hides your home folder throughout.
- The page's dialogs ("unsaved changes, load anyway?") now ask instead of silently cancelling.
- All 14 course walkthroughs, and the Learn tab trains models that don't use backpropagation (TD, Hebbian).
- If you use your own PsyNeuLink checkout, updates now keep using it, and Settings shows the PsyNeuLink actually in use, with one click to fix any mismatch.
- Fixes: a node name with a newline or quote no longer crashes the app; run errors say what really went wrong; switching PsyNeuLink to your own checkout no longer breaks loading.

## PsyNeuView 0.5.22

_Released 2026-10-11 · [`v0.5.22`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.22)_

This release carries PsyNeuView 0.5.16.

- Saves in History: see each save, and revert the file to an earlier one after seeing what changes.
- Undo never writes your file, goes back the whole session, and a burst of undos shows a single notice.
- Settings > About says which PsyNeuView is running and where from, and warns when something is out of date.
- Protect a model by a line in its file: "# PsyNeuView: protected" or "protected permanently".
- Fixes: the Run tab keeps your chosen inputs after you edit a parameter; a broken edit keeps the last good graph and says why; edges no longer cut through nodes; the graph legend no longer covers the zoom buttons.
- Two more course walkthroughs: EGO and ISC-CI.
- Old included PsyNeuView folders are tidied away (to the Trash) after an update.

## PsyNeuView 0.5.21

_Released 2026-10-10 · [`v0.5.21`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.21)_

This release carries PsyNeuView 0.5.15.

- Faster start: about 40 seconds quicker to open, and installing takes about a third of the time it did.
- Autosave, if you want it: Settings > General > Model files. Off unless you turn it on.
- Changes since save: click the orange unsaved dot to see what you changed since the last save.
- Lock one model in your own PsyNeuLink checkout, while the rest stays editable.
- Choosing an empty folder as your PsyNeuLink checkout offers to download PsyNeuLink into it.
- Every dialog closes the same ways: a x that stays in view, and Escape.
- One set of colours and buttons; anything labelled Remove or Delete is red.
- Two more course walkthroughs: Module 4 (semantic network) and Module 7 (conflict monitoring).

## PsyNeuView 0.5.20

_Released 2026-10-09 · [`v0.5.20`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.20)_

This release carries PsyNeuView 0.5.14.

Help ▸ Report a Problem… now gathers what's needed to understand a problem the first time:
- The whole log of this launch, not just its last lines, and the previous launch's too when the problem was at startup. Each launch's log is also kept in ~/Library/Logs/PsyNeuView.
- Every app setting, with nothing private in it.
- What PsyNeuView was doing: the open model, your settings, which PsyNeuLink is installed, and a record of what happened since it opened (menu commands, models opened and saved, settings changed, runs and their outcomes, and every message it showed you).

You can still leave any part out before saving the report. Only PsyNeuView's own state is included: never your model's code, your other files or anything that identifies you.

## PsyNeuView 0.5.19

_Released 2026-10-08 · [`v0.5.19`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.19)_

This release carries PsyNeuView 0.5.13.

You can see what starting is doing. The starting window used to show one spinner, "Starting the PsyNeuView server…", for everything a start does. It now lists each step as it runs, with how long it has taken and how long it usually takes on your Mac: updating your checkout, checking and rebuilding the interface, updating Python packages, starting the server, loading PsyNeuLink and warming up the model runner. Steps that aren't needed say so and are skipped. When a step takes unusually long, the window says why.

Starting is faster. A start from your own PsyNeuView checkout no longer reinstalls the interface's packages and rebuilds the interface every time: it does so only when an update actually changed them, and the same for Python packages. A fixed three-second pause at the end of every start is gone.

## PsyNeuView 0.5.18

_Released 2026-10-08 · [`v0.5.18`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.18)_

This release carries PsyNeuView 0.5.12.

Choosing which PsyNeuLink runs is easier. In Settings ▸ Developer, the Switch to list folds into groups: your checkouts, one group per GitHub repo, and the official releases. "Another local checkout…" and "Another GitHub repo or branch…" are at the top, only the group holding the PsyNeuLink in use opens, and inside a repo only the branch name shows, so the list starts short and nothing is cut off.

## PsyNeuView 0.5.17

_Released 2026-10-08 · [`v0.5.17`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.17)_

This release carries PsyNeuView 0.5.11.

Your preferences stick. The Open menu order, keyboard shortcuts, layout, the graph pointer and the other choices you make inside PsyNeuView used to reset every time the app started. The app now keeps them.

PsyNeuView First Steps. Eight short walkthroughs, about 25 minutes in all, with captions, optional narration and a pointer, show how PsyNeuView works. The app offers them once; they're always in the Tutorials menu.

Your own PsyNeuLink checkout is editable. Choose it in Settings ▸ Developer and edit its models straight away. PsyNeuLink that PsyNeuView installs for you stays read only, and says why.

Choosing which PsyNeuLink runs is one Switch to list, with full names and a Finder picker for a new checkout. PsyNeuLink's Latest development keeps itself up to date, installing at the next start.

Your models folder. The app no longer fixes where your models live, so Settings ▸ Folders can move your models out of a hidden folder into a visible one, keeping everything together and deleting nothing until the copy is checked.

Edits to included Reference models now survive app updates.

Also:
- Settings ▸ Appearance: an arrow pointer in the graph view, in four sizes.
- A model can be locked as view only (Layout menu), for teaching.
- Help ▸ Report a Problem now includes how long each startup step took.
- "Update PsyNeuView checkout…" is a developer item that names the folder and branch it pulls, and pulls safely.
- PsyNeuView is spelled right everywhere.

## PsyNeuView 0.5.16

_Released 2026-10-07 · [`v0.5.16`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.16)_

This release carries PsyNeuView 0.5.10, which reorganises Settings and makes it clear where things are kept.

A clearer Settings. Settings has sections: About, General, Open menu, Folders, Keyboard shortcuts, Problem reports and Developer (advanced). About is short, everyday settings come first, and developer settings are together at the end. Escape closes Settings, and a × stays at the top while you scroll.

Folders you can see. Settings ▸ Folders lists everything you can open, with its full path and a Show in Finder button: My Project Folder, your catalogs, the PsyNeuLink Library and Examples, and the models included with PsyNeuView. The Open menu also says where each section comes from.

Choose your PsyNeuLink in General. Latest development is recommended; Official release lists every release with its version and date. Releases that can't run here are greyed out with the reason, and older releases without run stepping say so before you switch. Releases you install are kept, so switching back doesn't download PsyNeuLink again.

Developer mode is visible. Everything it adds carries a purple Developer badge, and the toolbar shows when it's on.

Inside the app, your models folder is still the one the app sets; moving it from Settings comes in a later version.

## PsyNeuView 0.5.15

_Released 2026-10-07 · [`v0.5.15`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.15)_

This release brings the app's settings into one place, lets you move between PsyNeuView installs without starting over, and adds a way to send us what we need when something goes wrong. It carries PsyNeuView 0.5.9.

One Settings. Settings… (⌘,) and the gear icon now open the same Settings, inside the PsyNeuView window. The app's own settings window is gone: it had grown its own copies of some controls, and the two had started to disagree. Settings only the app can act on (which PsyNeuView runs, restarting if it crashes, opening at login, and where problem reports go) are in a "Mac app" section there.

Switch between PsyNeuView installs. Settings ▸ Mac app chooses between the PsyNeuView included with the app and a checkout of your own, and Apply & restart switches. Nothing is deleted, and switching back is the same choice; checkouts you've used are one click away. This replaces Reset Setup, which forgot your install rather than letting you move between them.

See how startup is going. The starting window shows each step (preparing PsyNeuView, setting up Python, installing PsyNeuLink, starting the server) with how long it has taken and roughly how long is left.

Report a Problem. Help ▸ Report a Problem… collects a screenshot of the PsyNeuView window, what you were doing, the versions and install in use, how this launch went, and the recent log, and saves them as a PNV-debugging folder in Downloads. It then offers to email it or share it however you like; nothing is sent until you choose to. Tokens and passwords are removed, and your home folder is shown as ~.

An install too old for the app's Settings is caught. If the PsyNeuView in use is older than 0.5.9, its Settings has no Mac app section and ⌘, would open nothing. The app now says so when it starts, and on ⌘,, and offers to switch to the PsyNeuView it includes.

Your models stay in your checkout. Launching with a PsyNeuView checkout no longer moves .py files out of its models folder.

From PsyNeuView 0.5.9:
- Settings remembers the PsyNeuLink sources you've used (GitHub branches, the official release, and your own checkouts) and switches between them. Your own checkouts switch in seconds, and each source says whether you can edit it.
- Settings shows the PsyNeuLink actually running: a checkout you cloned reads as your checkout, and a PsyNeuLink installed from GitHub is labelled GitHub, not PyPI.
- Escape reaches open menus again, and the dialog that appears when a file changed on disk while you had unsaved edits, where it means "keep my changes". (Settings doesn't close with Escape yet; that's coming.)
- Saving a model could, rarely, be mistaken for someone else editing the file. PsyNeuView now waits for the file to settle before deciding.

## PsyNeuView 0.5.14

_Released 2026-10-06 · [`v0.5.14`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.14)_

This release fixes two problems that had been in every recent version, and
makes setting up with your own PsyNeuLink checkout work.

App updates now bring their PsyNeuView with them. Each app carries a
PsyNeuView, but an update used to keep running the one you first installed,
so new features never arrived. On its first launch, 0.5.14 moves to the
PsyNeuView it carries (0.5.8) by itself: it sets it up, carries your saved
models across, and starts. That takes a few minutes, once. If anything goes
wrong it starts the version you had and tries again next time.

Launch can no longer hang. A quick code update at startup could leave the app
waiting forever on "Starting the PsyNeuView server…". It now always moves on.

Setting up with your own PsyNeuLink. The Setup Wizard's buttons stay on
screen whichever PsyNeuLink you choose; choosing a checkout used to push Get
Started out of reach. A new choice clones a fresh PsyNeuLink checkout into a
folder you pick and uses it in place, so you can keep several. Each choice
now says whether you can edit it: your own checkouts can be edited, while the
development version and the official release are installed for you. The
welcome screen also describes what setup will actually do: no developer
tools or GitHub account needed.

Behind the scenes, every release is now checked by installing it on a fresh
machine, and by starting from an older install and requiring the app to move
to the new PsyNeuView by itself.

## PsyNeuView 0.5.13

_Released 2026-10-02 · [`v0.5.13`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.13)_

This release bundles PsyNeuView 0.5.8. Most of it is about learning PsyNeuView
by doing, and about working against a PsyNeuLink checkout you are editing
yourself.

Guided walkthroughs. A Tutorials menu starts step-by-step walkthroughs that
point at the part of the app to use next and move on when you've done it. The
Getting started set covers selecting nodes, adding a component and running a
model; the course set follows the Cognitive Neuroscience course's own order,
from the logistic function and the perceptron through attractor dynamics, the
drift diffusion model and episodic memory to the Stroop model. A walkthrough
opens the model it was written for, and if a step's node isn't in the model
you have open, it says so and offers to open the right one.

Your own PsyNeuLink. Choose a local PsyNeuLink checkout in Settings, and the
PsyNeuLink Library and examples come from that checkout and open in place: an
edit saved in your IDE appears in PsyNeuView's editor and graph by itself. A
change to PsyNeuLink's own code restarts the model runner so the next run uses
it, and the app says so. Switching the source refreshes the Open menu straight
away. Files from a GitHub or PyPI install are read only, since PsyNeuView
replaces them when it reinstalls.

Named input sets. A model can declare sets of inputs, and Run and Learn let
you pick one instead of typing trials. Small sets are filled in for you; a set
that is a whole experiment is offered but not preloaded, so pressing Run stays
quick.

Zoom the whole window. View ▸ Zoom In, Zoom Out and Actual Size (⌘+, ⌘−, ⌘0)
enlarge everything in the window at once — toolbar, panels and the tutorial
bar — and the level is remembered.

The Open menu and Settings. My Models is now My Project Folder, and you can add
your own folders as Open-menu sections. Catalogs still under development are
hidden unless developer mode is on or a walkthrough needs one. Settings puts
the PsyNeuLink source first, shows when you have unsaved changes, and keeps
Save on screen.

Fixes. The canvas flags nodes that are off-screen instead of clipping them. A
canvas preview that answered after you had opened another model no longer
replaces the new model's graph. Setting a parameter's function writes it in
correctly. The model runner restarts safely when several things ask at once,
and a stuck start times out instead of hanging.

Behind the scenes, every release is now checked before it ships: the bundled
PsyNeuView must have passed its full test suite, and the built app is
installed and started on a fresh machine.

## PsyNeuView 0.5.12 — works alongside your editor, and starts without the wait

_Released 2026-09-17 · [`v0.5.12`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.12)_

Most of this release is about PsyNeuView and a Python editor being open on the
same file at once, and about the app being honest when it cannot do something.

Sync says what it is doing. A small indicator states whether the file on
disk is being watched, whether a change just arrived, or whether a decision is
waiting on you. Before, sync was invisible: when it worked you saw the canvas
change, and when it stopped you saw nothing at all.

Saving cannot quietly overwrite someone else's work. If the file changed on
disk since PsyNeuView loaded it, the save is refused and you are offered the
same choice an external edit raises. Neither version is lost.

A half-finished file no longer blanks the canvas. A model under edit is
broken for much of the time it is being edited. Rather than tearing the graph
down and rebuilding it a keystroke later, the last version that built is held,
and labelled as such. The banner offers a diff against that version — mid-edit,
"what did I just change" is usually a faster route to the problem than the
syntax error.

Layout keeps what you decided. A node dropped from the palette lands where
you dropped it. Edges you shaped by hand survive a reload. Positions for nodes
that no longer exist are cleared, so a reused name cannot inherit a stranger's
coordinates. A rename you perform carries the node's position with it. And the
inspector says which parts of the arrangement are yours and which were
computed — the computed ones adapt as the model changes, and now you can tell
them apart.

Recurrent models lay out sensibly. Ranking a graph with cycles has no
answer; edges that close a cycle no longer get a vote in placement. Six of the
ten bundled reference models are recurrent, so this is the common case.

Starting up stops re-downloading PsyNeuLink. Launching used to re-clone the
entire PsyNeuLink repository even when nothing upstream had changed. pip cannot
cache a git branch URL, so "install from devel" means a fresh clone every time —
measured at about 105 seconds of a 122-second start. It now asks first: one
query returns the branch's current commit, the installed build already records
the commit it was made from, and if they match there is nothing to download.
The check takes roughly a third of a second.

This applies to installs that track a git branch, which is the default and the
slow case. A PyPI install was never affected, since pip can cache that.

Smaller things. An auto bend now explains why it cannot be deleted instead
of ignoring the double-click, and attachment dots respond to hover the way bend
handles do. The version reported in Settings no longer goes stale when a release
changes only the version string — an error the previous release's
skip-the-reinstall fix had quietly introduced.

Bundles PsyNeuView 0.5.6.

## PsyNeuView 0.5.11 — starts up without the two-minute pause

_Released 2026-09-17 · [`v0.5.11`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.11)_

An update that changed nothing but a version string used to trigger a
full dependency reinstall, which re-clones PsyNeuLink from a git branch
and cannot be served from pip's cache. One boot spent 2m02s on work that
was not needed. Reinstalls now happen when dependencies actually move
(#144).

While it waited, the log said 'Cannot open window: server port not
assigned yet' — accurate, not an error, and the last line for minutes, so
a slow start read as a hang. It now says what it is waiting on, and warns
before the slow step rather than after (#146).

The update also only looked at the last commit of a pull that routinely
brings several, so a frontend change could arrive without triggering its
rebuild (#145).

Keyboard shortcuts: the backend was never told it had been launched by
the Mac app, so Settings applied browser rules inside a WKWebView and
refused Cmd+W, Cmd+T, Cmd+N and Cmd+L as unreachable. They are bindable
now, where they do in fact work (#59).

Bundles PsyNeuView 0.5.5, which reports its own version correctly.

Note: updating from 0.5.10 still uses the old updater, so this install is
the last slow one.

## PsyNeuView 0.5.10 — no longer quits when you decline to move it

_Released 2026-09-16 · [`v0.5.10`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.10)_

A crash fix that matters if you run the app from the disk image, and a
handful of changes to Settings and setup.

Crash when declining to move the app
  If you ran PsyNeuView from somewhere other than your Applications folder —
  straight from the mounted disk image, say — the app asked whether to move
  itself. Answering "Continue Without Moving" quit the app instantly.

  It now continues, as it always should have. Anyone who hit this and assumed
  the app was broken can try again.

The About window
  It is a real window now: drag to resize, pinch to zoom, or use Command-plus
  and Command-minus, with Command-zero to reset. The size you choose is
  remembered.

  The text is also simply larger, which was the original complaint.

Choosing which PsyNeuLink to use
  Setup now asks, instead of only offering the choice afterwards: the latest
  development version, the official release, or a checkout you already have.
  Ignoring the question gives you what you got before.

  After setup, the source can be changed from either Settings window — the
  app's own, or the gear icon inside PsyNeuView. Previously the gear icon
  refused and sent you to the app's Preferences; worse, a choice made in one
  place could be silently undone by the other later.

  Changing it in the app's Settings now applies immediately. It used to save
  the setting and do nothing until an update happened to run, which for some
  changes meant never.

How old your PsyNeuLink is
  Settings showed the branch name and nothing else, which reads as current
  however far behind the installed copy has drifted. It now says, for example,
  "111 commits behind devel, newest from 2026-07-29".

  It also reports whether PsyNeuLink still works rather than only what version
  it claims to be — an install pointed at a folder you have since moved looks
  healthy by version alone.

Installing into a folder that is not empty
  Setup warns before installing into a folder that already has your files in
  it, rather than only recognising its own previous installs.

## PsyNeuView 0.5.9 — easier to find your way around, and models that would not edit now do

_Released 2026-09-16 · [`v0.5.9`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.9)_

Mostly about finding your way around, plus a fix for models the canvas
would not edit.

Models that could not be edited, now can
  Some models could not be edited from the canvas at all. Clicking a node and
  changing it did nothing, or refused, and there was no obvious reason why —
  the model looked ordinary and the code was fine.

  The cause was narrow and entirely ours. PsyNeuView recognised a node only
  when it was written with the pnl. prefix:

      hidden = pnl.TransferMechanism(name="hidden")

  Written any other ordinary way — a bare constructor after "from psyneulink
  import *", a different module alias, a submodule path — the node was invisible
  to the editor, even though everything else about it worked.

  Measured across the bundled models and PsyNeuLink's own example scripts, 80
  of 160 files contained nodes hidden this way. Several contained nothing but:
  the canvas could not address a single node in them.

  If you tried to edit a model, found it unresponsive, and concluded it was
  unsupported — it probably was not. Worth another look.

Saying which nodes cannot be edited, and why
  A few nodes genuinely cannot be changed from the graph, and the app used to
  imply it without saying so: the diagnostics bar would report "5 mechanisms —
  4 editable" and never name the fifth.

  Now it names it, and says which kind it is. A node you wrote inside another
  component's settings has no line of its own for the graph to rewrite, but you
  can still edit it in the code. A node PsyNeuLink builds for you — learning,
  control and memory machinery — has no source at all, so there is nothing to
  edit anywhere. The advice differs because the situations do.

The Open menu
  The menu now opens short, with each section folded. Drag a section heading to
  reorder it, or use Settings, where there is also a way back to the original
  order. Your own models come first, then PsyNeuLink's.

The Components palette
  The palette also starts with its categories closed rather than showing about
  forty rows before you have chosen anything. Click a heading to open one.

  The fold triangles in both the palette and the Open menu were small enough to
  read as decoration. They are bigger now, and the same in both places.

View only, enforced at the write
  The view-only lock from 0.5.8 is now checked when the file is written, not
  only when the request arrives. A locked model stays locked on every path that
  could change it.

## PsyNeuView 0.5.8 — a model can be marked view only

_Released 2026-09-16 · [`v0.5.8`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.8)_

Two changes, both about the canvas editing your model file.

View only
  A model can now be marked view only, and then the graph cannot change it.
  The setting travels with the model rather than with you, so a model set up
  for teaching or shared with someone stays locked when they open it. Use the
  editable / view only button in the toolbar, beside the format badge.

  The code editor is unaffected. This is about the graph as a way of changing
  the model, not about making the file read-only — you can still edit the code
  of a view-only model.

Where a new node gets written
  Adding a node from the canvas used to append the new declaration at the end
  of the file. Usually harmless, occasionally wrong: on a file ending inside an
  indented block it produced invalid Python, and even when it worked, the node
  landed after the Composition that used it.

  New nodes now go just before the Composition. A related fault is fixed too:
  any comment containing the word "Mechanisms" was being treated as a section
  heading, including one inside a function, which could put a new node in the
  middle of an existing call.

  Checked against PsyNeuLink's own example scripts as well as the bundled
  models: adding a node now works on all 103 tested, and lands in a sensible
  place in every one.

## PsyNeuView 0.5.7 — graph edits actually reach the file

_Released 2026-09-16 · [`v0.5.7`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.7)_

Brings the app up to PsyNeuView 0.5.1. Everything a tester and the PI
reported is in this build — 0.5.6 fixed the installer and the app
shell, but bundled a PsyNeuView from before that work landed.

Graph edits reach the file
  Deleting a node could silently do nothing: the file came back unchanged
  and was reported as saved, so the canvas showed an edit the file never
  received. It now refuses and explains why. Each action in History shows
  how it changed the code, and an edit that changed nothing says so.

Errors you can act on
  Click a model error to jump to the line it happened on, from either the
  editor banner or the graph. A failed run reports the reason it failed
  instead of a wall of warnings, with the warnings still available behind a
  toggle. A successful run now shows what PsyNeuLink said about the model,
  which previously you only ever saw by accident.

Your model file is safe from us
  A parenthesis inside a comment could throw off the code writers and leave
  a file that no longer parses. Beyond fixing that, every edit PsyNeuView
  composes is now checked before it lands: if it would produce invalid
  Python the write is refused and the file is left exactly as it was.

Opening a model
  A model that calls show_graph() no longer renders a PDF and throws it over
  the app.

Undo
  Undo no longer walks back into a previously loaded model, and no longer
  discards your layout along with the edit.

Keyboard shortcuts
  Cmd+I shows the Inspector. Settings lists every shortcut and lets you
  rebind them; a combination already in use is refused by name rather than
  quietly failing later.

Also in this release
  The Mac menu no longer binds Cmd+X to Stop Services or Cmd+S to Start
  Services, and there is a proper Edit menu with Cut, Copy, Paste and
  Select All.

## PsyNeuView 0.5.6 — your saved models are safe from the app's own cleanup

_Released 2026-09-15 · [`v0.5.6`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.6)_

Fixes for problems found by people actually installing and using 0.5.2–0.5.5.

Your saved models are safe
  Models saved into the app's models/ folder could be destroyed by the app's
  own cleanup, because that folder lived inside storage the app deletes and
  recreates. They now live in ~/.psyneuview/models, outside anything the app
  removes, and existing models are rescued on first launch rather than left
  where they were. (#1089)

Faster first install
  PsyNeuLink was being downloaded and installed twice: once from PyPI as a
  dependency of the backend, then immediately replaced by the copy from the
  branch you actually chose. The chosen source is now installed first, and the
  backend install leaves it alone. (#115)

No more phantom second app
  A development build left in the source folder could appear in Launchpad and
  Spotlight beside your real install — and being an older build, it behaved
  like the app did before it bundled its own Python. Builds now go somewhere
  Spotlight does not index. This only affected people who build from source.
  (#118)

PsyNeuLink no longer goes quietly stale
  The app installs PsyNeuLink from the Princeton devel branch, but pinned it at
  install time and never mentioned it again — one install was running a
  PsyNeuLink older than the current PyPI release while reporting "devel".
  Settings now shows how far behind it is, and the app offers to refresh it at
  launch. It offers rather than acting: you decide, and you can say "don't ask
  again". The check never delays startup, and if it cannot reach GitHub it says
  so rather than pretending everything is current. (#116)

Also
  The release-freshness check was counting commits against a dormant branch, so
  it reported "up to date" while eight commits sat unreleased.

## PsyNeuView 0.5.5 — recovers from a broken install instead of stopping at one

_Released 2026-09-15 · [`v0.5.5`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.5)_

Launcher-only release; the bundled PsyNeuView stays at 0.5.0.

Two people hit install failures today and neither could get out of it unaided.
This release is mostly about the app getting itself out of trouble, and about
saying what is happening while it does.

- A missing Python environment is rebuilt rather than reported. One install
  found its files intact, found no environment, wrote "run the Setup Wizard" to
  a log nobody had reason to open, and stopped — pointing at a menu item rather
  than anything on screen. Building that environment is what setup does, so the
  app now just does it. Reported by a developer.

- PsyNeuView offers to move itself to your Applications folder when you launch
  it from somewhere else. Its Python environment records where the app lives, so
  running from a disk image or your Downloads folder and moving the app later
  strands about 1.4 GB and breaks the install days after the fact.

- A diagnostic ships with the app, at
  Contents/Resources/diagnose-install.sh, and is published at
  jonhanke-nam.github.io/PsyNeuView-releases/diagnose-install.sh. If something
  goes wrong it reports which build you have, where it is running from, and
  whether the Python environment survived.

- Releases now say what is in them. These notes appear on the download page and
  in the update dialog, which previously offered a version number and no reason
  to install it.

- The release process now measures how long starting actually takes and refuses
  to publish if it approaches the limit the app allows — the failure a tester
  reported on 0.5.3 would have been caught before it shipped.

## PsyNeuView 0.5.4 — a slow start is no longer a failure

_Released 2026-09-15 · [`v0.5.4`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.4)_

Launcher-only release; the bundled PsyNeuView stays at v0.5.0.

Reported by a tester from a 0.5.3 install: the app declared startup
failed eleven seconds before its own backend came up. PsyNeuLink warmed up in
38.67 seconds against a 30-second ceiling, polling stopped at that ceiling so the
recovery went unnoticed, nothing on screen said work was still happening, and the
Try Again button could not act in the state that showed it.

- The ceiling is now ten minutes, with a dead process detected separately, so it
  bounds a hung server rather than a slow one.
- Polling continues until the backend answers.
- Past twenty seconds the window says how long PsyNeuLink has been loading, so a
  slow first run reads as progress rather than a hang.
- Try Again waits instead of refusing.
- uvicorn no longer runs with --reload in a bundled install, where it was
  watching the whole backend tree for changes that never come.

## PsyNeuView 0.5.3 — About reports all three versions

_Released 2026-09-15 · [`v0.5.3`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.3)_

Launcher-only release; the bundled PsyNeuView stays at v0.5.0.

About now names the app, the PsyNeuView bundled with it, and the PsyNeuLink
installed at first run:

  PsyNeuView app 0.5.3
  PsyNeuView 0.5.0, bundled with the app
  PsyNeuLink 0.19.1.0+10.g83cc4165b7, installed from PyPI
  Other PsyNeuLink sources available: PrincetonUniversity, jonhanke-nam

The three move independently, so a bug report that gives only one of them cannot
say what produced the behaviour. PsyNeuLink is described as installed rather than
bundled because it is: it comes from PyPI by default at first run, or from a
branch of PrincetonUniversity/PsyNeuLink, or a local checkout — and which source
it came from changes what you are running.

Also carries the build.yml half of the release-gate fix, which had been verifying
the pip fallback rather than the uv path that ships.

## PsyNeuView 0.5.2 — the app window, and a much faster first run

_Released 2026-09-15 · [`v0.5.2`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.2)_

Launcher-only release; the bundled PsyNeuView stays at v0.5.0.

- A finished install now opens the app rather than the debug log. That was the
  first thing a new user saw after a successful setup, with nothing indicating
  the app was still starting or where to find it. Startup failures now say so in
  the window instead of leaving a spinner running indefinitely. (#96)

- Dependencies install with a bundled uv instead of pip. Measured cold on the
  same machine: 217 seconds against pip's 1032. A rebuild with a warm cache,
  which is what a Python bump costs, takes 33. (#94)

- The release itself now verifies that the bundled install runs — unpack, create
  the environment, install dependencies for real, import them under the hardened
  runtime, and confirm the backend answers — before anything is signed or
  published. 0.5.0 shipped unable to start because nothing asked. (#45)

- Install documentation rewritten for an app that installs nothing: what it
  actually does, and the complete list of where it writes.

## PsyNeuView 0.5.1 — makes the bundled install actually run

_Released 2026-09-15 · [`v0.5.1`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.1)_

0.5.0 shipped the bundling work but could not start from its own install
directory. This is the build to use.

Fixes
- The launch check required a Makefile, which a bundled tree deliberately does
  not ship — the Makefile drives venv creation, npm and the dev servers, none of
  which a bundled install uses. The app refused to start from the directory its
  own setup had just created. (#89)
- The launch-time code updater ran git against a tree with no .git. On a Mac
  without Xcode Command Line Tools, invoking git there pops the developer-tools
  dialog that 0.5.0 had removed from setup. (#87)

Also
- The bundled PsyNeuView is now pinned to its v0.5.0 tag rather than a raw
  commit, so the install reports a real version instead of 0.0.0-dev.463bd6f.

## PsyNeuView 0.5.0 — the self-contained release

_Released 2026-09-15 · [`v0.5.0`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.5.0)_

PsyNeuView and its Python runtime now ship inside the app. A default install
needs no GitHub account, no access to a private repository, no git, no Homebrew
and no Node, and writes nothing outside the app's own directories.

What changed
- CPython 3.14.7 ships in the bundle, signed and notarized, with library
  validation disabled so pip-installed numpy/scipy/torch load under the
  hardened runtime.
- PsyNeuView itself ships as an archive, unpacked to Application Support on
  first run, with its frontend built at release time.
- Homebrew is never installed. Where a developer build needs a tool we don't
  ship, the app says what to install rather than installing it.
- The app resolves its toolchain from its own bundle instead of inheriting the
  user's shell PATH, so a conda or pyenv interpreter can no longer become the
  one the backend is built against.
- GitHub sign-in, when needed at all, uses a GitHub App device flow issuing a
  token restricted to the PsyNeuView repository and expiring in eight hours.
- Updates are checked daily. Installing one still asks first, because an update
  can bump the bundled Python and rebuild the backend environment.

Cloning remains available as an opt-in for working on PsyNeuView itself.

## PsyNeuView 0.4.9 — PsyNeuLink from Princeton devel, and a stale-window fix

_Released 2026-08-19 · [`v0.4.9`](https://github.com/jonhanke-nam/PsyNeuView-releases/releases/tag/v0.4.9)_

Two fixes, one of which changes which PsyNeuLink you get.

- **PsyNeuLink now comes from Princeton's `devel` branch rather than PyPI.** The
  PyPI release trails what PsyNeuView is built against and omits newer library
  models — the Giallanza 2024 EGO study among them — so the PsyNeuLink Library
  menu didn't match the app around it. You can still choose PyPI, another branch,
  or a fork under Preferences ▸ PsyNeuLink Source.

- **Restarting the services no longer leaves a dead window behind.** Restart
  Services opened a fresh window without closing the old one, so you were left
  with two: a working one and one still pointing at the previous server.

