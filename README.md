<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/brand/logo-motion-dark.svg"><img src="assets/brand/logo-motion.svg" width="392" alt="Nodal™"></picture></p>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/hero.jpg"><img src="assets/motion/hero.webp" width="1280" alt="Nodal™: Uno. AI agents that work inside the building model. Revit, AutoCAD and Navisworks"></picture>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/brand/works-with-dark.svg"><img src="assets/brand/works-with.svg" width="760" alt="Works with Revit, AutoCAD, Navisworks and Autodesk Forma (ACC)"></picture></p>

# Your building model just learned to listen

Nodal™ is an MCP server for construction, design and remodeling. It connects AI agents to Revit, AutoCAD and Navisworks through the real Autodesk APIs, so they can model, coordinate, check and document a live project, whether the model is on your server or in Autodesk Forma (ACC). You ask for a result. The agent sees the model, shows you the change and makes it when you agree.

> [!IMPORTANT]
> **Nodal™: Uno is on its way.** We are finishing the first official release, and it arrives in the coming days. Until then there is nothing to download, and earlier versions are no longer offered.
>
> It is tested outside the Autodesk programs, and the checks inside them are still pending. The animations are illustrations, not screen recordings.

## Atelier

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/atelier.jpg"><img src="assets/motion/atelier.webp" width="1280" alt="Animation: an architect, an engineer, a designer and a student each have a desk in front of the same building. One by one they add their part: the walls, the structure, the furniture and a garden on the roof"></picture>

### Pull up a chair. This one was made for you.

Nodal™ is for the people who turn an idea into a place: architects, engineers, interior designers, builders, and everyone still studying to become one.

- **Architects and designers.** You decide how the space should feel. Your agent takes care of the walls, tags, schedules and sheets that keep you up at night.
- **Engineers.** Fixtures, conduit, ducts and structure in the same conversation, with every clash explained before it reaches the site.
- **Builders and remodelers.** Bring the old CAD plan, the PDF and the site notes. Leave with a model you can measure.
- **Students.** This is your table too.

#### A note for students

If you study architecture, engineering, construction or design, **you have permission to make Nodal™ part of your workflow**, free of charge. Use it for your studio projects, your thesis and your portfolio. Explore it, push it, find where it breaks, and learn BIM by asking questions out loud.

Does your project need something Nodal™ does not do yet? Write to me at **[jimjo2n@gmail.com](mailto:jimjo2n@gmail.com)** and tell me what you are working on. A small request is a perfectly good reason. I would love Nodal™ to help you graduate, and to still be the one you choose when the projects have your name on the door.

`Good to know`&ensp;The student permission starts with the release and covers your studies, not paid work. See [License](#license).

## Keystone

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/keystone.jpg"><img src="assets/motion/keystone.webp" width="1280" alt="Animation: in one conversation, the lines of an AutoCAD plan become a room in Revit, a copy goes to Navisworks, a duct hits a beam, the duct is lowered in Revit and checked again with zero clashes, and the model is saved to Forma"></picture>

### One conversation. AutoCAD, Revit and Navisworks.

Normally the plan lives in AutoCAD, the model in Revit and the clashes in Navisworks. The person in the middle exports, imports, writes down an ID, switches windows and looks for it again.

With Nodal™, that person asks once. The three programs answer in the same chat, to the same AI service, and each result feeds the next one:

| You say | What happens |
| --- | --- |
| *"Build level 2 from this CAD plan"* | Reads the lines and blocks in **AutoCAD**, and creates walls and families in **Revit** |
| *"Check it against the structure"* | Takes the model to **Navisworks**, runs the clash test and explains what it finds |
| *"Fix the ones on level 2 and check again"* | Finds the same elements in **Revit**, shows you the correction, applies it and repeats the test in **Navisworks** |
| *"Which block did this light come from?"* | Goes from the **Revit** fixture back to the block in **AutoCAD** |
| *"Save it for the team"* | Synchronizes with the central model, also when it lives in **Autodesk Forma (ACC)** |

Nothing is copied by hand between windows, and the element with a problem in Navisworks is the same one that gets corrected in Revit.

### What it works with

**Connected directly.** Nodal™ works inside these programs through their own APIs.

| | |
| --- | --- |
| **Revit** 2022 to 2027 | Models, families, views, sheets, schedules, linked models |
| **AutoCAD** 2022 to 2027 | Drawings, blocks, layers and layouts |
| **Navisworks Manage** 2024 to 2027 | Federated models, clash tests, viewpoints and reports |
| **Autodesk Forma, formerly ACC** and BIM 360 | Revit cloud models, through Revit: read, change, save and synchronize. Publishing the version is in testing: see [Stratus](#stratus) |

**Reached through a file.** There is no direct connection here. Nodal™ reads or writes a standard format, and the other program does the rest.

| If you use | It travels as | What you can do |
| --- | --- | --- |
| Civil 3D, AutoCAD Architecture, AutoCAD MEP or any program that saves DWG | DWG, DXF | Use the drawing as the base for the Revit model, and send views and sheets back |
| Archicad, Tekla Structures, Allplan, Vectorworks | IFC | Bring their model into Revit or Navisworks to coordinate it, and give yours back |
| Solibri, BIMcollab and other issue managers | BCF, IFC | Take the clashes from Navisworks to the tool where your team follows them up |
| Laser scans, for remodeling and existing buildings | RCP, RCS | Link the point cloud in Revit and model on top of it |
| Bluebeam Revu, Adobe Acrobat | PDF | Read the drawings you receive and deliver the sheets you produce |
| Excel, Google Sheets, Power BI | CSV | Take schedules, quantities and clash lists to your tables and dashboards |
| 3ds Max and other visualization tools | FBX | Take the 3D view to render |
| Energy analysis tools | gbXML | Take the building to be analyzed |
| Dropbox, OneDrive, SharePoint, Google Drive, Autodesk Desktop Connector | Any of the above | Export to a folder that your team already keeps in sync |

And whatever already works on your Revit model, such as a render plug-in or your office template, finds the changes there, because Nodal™ edits the real model and not a copy.

`Good to know`&ensp;The second table is about formats, not partnerships: we have not tested each of those programs one by one. What survives the trip depends on the format. NWC export needs Autodesk's free exporter. Is yours missing? [Ask](#contact).

## Stratus

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/stratus.jpg"><img src="assets/motion/stratus.webp" width="1280" alt="Animation: a building model on a cloud named Forma (ACC) comes down to Revit, gets a new floor, goes back to the cloud and reaches the team, and a new version lands on the pile"></picture>

### Your model lives in Forma. So does your agent's work.

If your team keeps its Revit models in **Autodesk Forma**, the platform you may still call **ACC** or BIM 360, nothing changes about how you work. Open the cloud model in Revit as you do every morning. Nodal™ recognizes it by the project and the model it belongs to, not by a file name, so two models with the same title are never confused.

| | In Nodal™: Uno |
| --- | --- |
| **Read and change** a cloud model open in Revit, with the same preview and undo as any other | Included |
| **Save and synchronize** with the central model, and release what you had borrowed | Included |
| **Know where the work is:** saved, synchronized and published are reported apart, because they are three different things | Included |
| **Deliver to a folder** that Autodesk Desktop Connector keeps in sync, such as the PDFs of a package | Included |
| **Publish the version** (*Publish Latest*), from Revit or by asking your agent | In testing |

**Your access is still your access.** To publish, you sign in with your own Autodesk account, on Autodesk's own page. Nodal™ never sees your password and cannot reach a folder that your account cannot reach.

**A word for the administrator.** Some Forma accounts may need an administrator to approve Nodal™ once, in *Custom Integrations*. The same administrator can withdraw that approval at any time, and the source will be public with the release, ready to be reviewed.

`Good to know`&ensp;Publishing has not been completed on a real project yet, so it stays marked as in testing until it has. Opening, saving and synchronizing go through Revit itself and need no approval for Nodal™.

## Instinct

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/instinct.jpg"><img src="assets/motion/instinct.webp" width="1280" alt="Animation: someone writes one sentence to their AI, and an orange node goes over eleven named blocks and lifts the three that the job needs"></picture>

### There is nothing to learn here.

Eleven technologies follow. You do not need to remember a single one.

Talk to the AI service you already use, the way you would brief a colleague. The agent decides which technology the job needs, when to use it and in what order. No commands to memorize, no menus to study, no manual to finish first.

Your part is the one that needs a person: say what you want, look at the result and decide.

`Good to know`&ensp;The rest of this page is for the curious. It explains what your agent has at hand, not what you have to do.

## Masterplan

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/masterplan.jpg"><img src="assets/motion/masterplan.webp" width="1280" alt="Animation: a thick document full of loose notes and question marks opens into three levels, its lines become the walls, ducts, lights and equipment of a building, and one orange piece waits for an answer"></picture>

### Hand it the messy brief.

Real work rarely arrives as a clean list. It arrives as a long document with crossed-out notes, "same as last time", two paragraphs that contradict each other and a height that nobody ever wrote down.

Give your agent all of it. It reads the PDF, Word and Excel files next to the live model, tells an instruction from a comment, and turns the rest into concrete actions: what to do, where, in what order and how to check it. When something is missing, it looks in the model and in the drawings first. When the answer is in neither, it asks you, and keeps going with everything else.

This is what that looks like with a brief nobody would call finished:

| What the document says | What your agent makes of it |
| --- | --- |
| *"Lights on 4 same as 3, but mind the ramp"* | Reads the layout of level 3, prepares it on level 4 and measures the real slab above every fixture |
| *"Panels per the attached PDF (old version?)"* | Compares the two drawings, points out what changed and places the panels from the current one |
| *"Fix whatever hits the beams"* | Compares ducts and pipes against the structure, groups the real collisions by problem and prepares a correction for you to review |
| *"Tag everything, no repeats"* | Tags what has no tag, and lists the repeated ones and the ones left behind |
| *"Sheets like the last package"* | Reads how the last sheets were made and prepares the new ones with the same title block and numbering |
| *"Lobby height: TBC"* | Finds it in no document and no model. Leaves that piece out and asks you |

One document in. Levels, disciplines and sheets out, with every change shown before it is real.

`Good to know`&ensp;The brief is a written example, not a recorded job. The reading and the judgment come from the AI service you choose. Nodal™ gives it the eyes, the tools and the brakes.

## Ensemble

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/ensemble.jpg"><img src="assets/motion/ensemble.webp" width="1280" alt="Animation: a message on a phone reaches a coordinator, which splits the job into six cards. A builder raises dozens of blocks at once and the finished sheets land in a shared folder"></picture>

### One plans. One builds. You guide it from anywhere.

**Bring the AI you already use.** Nodal™ works best today with Claude and Claude Code, and with ChatGPT and Codex. Native support for more services, including AI that runs on your own computer, is planned. Until then, any client that speaks MCP over stdio can try to connect.

**For a big job, use two agents.** One coordinates: it reads the brief, splits the work, keeps the order and checks the results. The other brings the muscle: it does the hundreds of changes. In our own projects, the best results so far came from ChatGPT as the coordinator and Claude Code as the builder.

**And your desk can be anywhere.** Claude Code and Codex can both be driven from your phone while they work on your computer ([Claude](https://code.claude.com/docs/en/remote-control), [Codex](https://learn.chatgpt.com/docs/remote-connections.md)). Send one line from the site, such as *"fix the tags on level 3 and export the sheets to the shared folder"*, and the PDFs go to a folder you share or keep in sync with your cloud service.

`Good to know`&ensp;The computer has to stay on, awake and connected, with the model open. The changes go through the same preview and the same queue as if you were sitting in front of it.

## Conduit

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/conduit.jpg"><img src="assets/motion/conduit.webp" width="1280" alt="Animation in five steps: a person asks an AI client to place the lights from the CAD plan and check for clashes. MCP carries the request to Nodal™, Nodal™ prepares it, the AutoCAD API reads 24 blocks, the Revit API creates 24 fixtures, the Navisworks API runs the clash test, and MCP brings the answer back"></picture>

### One request in. Three Autodesk programs at work.

An AI client such as Claude or ChatGPT cannot open a Revit model. Revit, for its part, does not understand a sentence. Nodal™ does the work between them, and it uses two different kinds of connection to do it.

| | Connects | What travels through it |
| --- | --- | --- |
| **MCP** (Model Context Protocol) | The AI client with Nodal™ | Which tool to use and with what data, always in the same format, whichever AI you choose |
| **API** (application programming interface) | Nodal™ with each Autodesk program | The real operation: create a fixture, read a block, run a clash test. Each program has its own API |

MCP knows nothing about ducts, levels or sheets. The APIs know everything about them, and nothing about what you meant. This is one request going all the way through:

1. **You ask.** *"Place the lights from the CAD plan and check for clashes."*
2. **MCP carries the request.** The AI client picks a Nodal™ tool and sends the call to the Nodal™ server, which runs on your own computer.
3. **Nodal™ plans and checks.** It finds the right program and document, turns the request into typed operations, prepares the preview and looks for conflicts with what others changed.
4. **Each API does its part.** The AutoCAD API reads the blocks. The Revit API creates the fixtures in one transaction. The Navisworks API runs the clash test. Each call runs inside its own program, through an add-in and a local Windows pipe.
5. **The answer comes back.** Nodal™ reads the model again, confirms what really changed and returns the result through MCP. You see it in your chat.

### Why Nodal™ and not another one

Other servers connect an AI to a program. **Nodal™ connects it to the whole job**, from the CAD plan to the coordinated model:

| | **Nodal™: Uno** | [Autodesk Revit MCP](https://help.autodesk.com/cloudhelp/ENU/ADSKMCP-RevitMcp/files/revitmcp_tools.html) | [mcp-servers-for-revit](https://github.com/mcp-servers-for-revit/mcp-servers-for-revit) | [AEC Pilot](https://www.aecpilot.com/docs) |
| --- | :---: | --- | --- | --- |
| **One connection for Revit, AutoCAD and Navisworks** | ✅ | AutoCAD in a separate server, no Navisworks | Revit only | One server for each program |
| **Every Revit from 2022 to 2027** | ✅ | 2027.2 and later | Up to 2026 | From 2023 |
| **AutoCAD blocks become Revit families, and follow the drawing when it changes** | ✅ | Not listed | Not listed | Not listed |
| **Seven disciplines compared in 21 pairs, ready to run** | ✅ | Not listed | Not listed | Tests you create and configure |
| **Phantom clashes set apart, each with its reason** | ✅ | Not listed | Not listed | Not listed |
| **Stops if someone changed the element after you saw the preview** | ✅ | Not listed | Not listed | Not listed |
| **Resumes a long job after a crash** | ✅ | Not listed | Not listed | Not listed |
| **Another agent can take over the work where it stopped** | ✅ | Not listed | Not listed | Not listed |
| **AI changes kept by round and marked on the drawing with clouds** | ✅ | Not listed | Not listed | Not listed |
| **Saves and synchronizes with the central model, also in Forma (ACC)** | ✅ | Not listed | Not listed | Not listed |

<sub>Ten things we built Nodal™ around, looked up in the public documentation of each project on December 22, 2026. "Not listed" means that we did not find it there, not that it is impossible. Nodal™: Uno describes the coming release. If something is out of date, [write to us](#contact) and we will correct it.</sub>

With the others you get a tool for each program, and you are still the one who carries the work between them. With Nodal™, that part is done:

- **CAD to BIM.** AutoCAD blocks and PDF plans become placed, tagged Revit families.
- **Coordination that explains itself.** Every discipline against every other in Navisworks, with phantom clashes set apart and real ones grouped by problem.
- **Heights measured, not assumed.** Fixtures go to the real slab above them, ramps included.
- **Work that survives a bad day.** Long jobs resume after a crash, and a blocked dialog is detected from outside the program.
- **Free while you study.** Students use the whole of Nodal™ at no cost. The student seat of AEC Pilot is [€99.50 a year](https://www.aecpilot.com/education).

### Plus

- **Source available.** With the release, every line of the code is public to read. Your IT team can audit what runs next to your models before installing it.
- **Works with Autodesk Forma, formerly ACC.** Models in the cloud, the same as models on your server: see [Stratus](#stratus) and [everything it works with](#what-it-works-with).
- **Nothing extra leaves your computer.** Nodal™ opens no network port and has no cloud service of its own. What the agent reads to answer you does reach the AI service you chose.

### Who it is for

- **Construction companies and contractors.** Coordination, quantities, sheets and quality checks across a whole department. Each agent works with its own name, permissions and record.
- **Architecture, interior design and remodeling studios.** Hand over the existing CAD plans, the PDFs and your notes, and review a BIM model instead of drawing it from zero.
- **MEP and electrical teams.** Fixtures, circuits, conduit and cable trays, checked against the structure before they reach the site.
- **Students of architecture, engineering, construction and design.** Free for your studies: see [the note for you](#a-note-for-students).
- **Sales and commercial teams.** Ask how many doors, which levels or what changed this week, and get the table for the meeting without learning BIM.

`Good to know`&ensp;Reading the code, learning, research and personal projects are free. Use in the work of a company needs a commercial license, and so does changing or redistributing the code: see [License](#license) or [write to us](#contact).

## What your agent has at hand

Each one has a name, a problem it solves and a clear reason why it works.

[Zenith](#zenith) · [Azimuth](#azimuth) · [Prelude](#prelude) · [Power Engine](#power-engine) · [Idiom](#idiom) · [Verdict](#verdict) · [Origami](#origami) · [Flashback](#flashback) · [Momentum](#momentum) · [Nightwatch](#nightwatch) · [Relay](#relay)

## Zenith

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/zenith.jpg"><img src="assets/motion/zenith.webp" width="1280" alt="Animation: a row of light fixtures at one wrong height is measured against a sloped slab, and each one moves up to the concrete above it"></picture>

### Every light finds its ceiling.

A ceiling on a drawing is a number. A ceiling in a real building is a ramp, a beam, a drop, a slab that changes halfway across the garage. Give every light the same height and some will hang in the air while others disappear into the concrete.

Zenith measures the building the way a laser level would, thousands of times over. It turns the structure into small flat pieces, sorts them into nested boxes, and sends straight lines up from the body of every fixture. If a line misses a box, everything inside is skipped. What is left is checked four pieces at a time. Each light then stops at the concrete that is actually above it, slope included.

If the measurements disagree, Nodal™ says so. A height is never invented.

`The numbers`&ensp;1,442 fixtures checked one by one through Revit would take about 65,000 API calls. Zenith reads the geometry once, in slices of up to 250 ms, and does the rest outside the Revit thread.

## Azimuth

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/azimuth.jpg"><img src="assets/motion/azimuth.webp" width="1280" alt="Animation: a PDF plan floats over a floor, three grid anchors pull it into place, and walls and lights rise from it"></picture>

### A PDF that knows where it is.

A PDF is ink on a page. It has no north, no origin and no idea that it describes a building. So people measure, scale and trace by eye.

Azimuth looks for something both worlds share: the grids. It finds grid A in the drawing and grid A in the model, and does the same with the rest. Then it works out the one move, turn and scale that makes them all agree. Every anchor gets its own error, the ones that do not fit are thrown out, and the scale is checked again against the title block.

After that, a symbol on paper is a coordinate in the model.

`The numbers`&ensp;72 items from three PDFs landed within ±0.02 ft in the recorded tests.

## Prelude

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/prelude.jpg"><img src="assets/motion/prelude.webp" width="1280" alt="Animation: proposed ducts and lights appear in a room as small orange cells, a scan checks them and makes them solid, one conflict is held back, and one undo removes everything"></picture>

### See the change before you accept it.

Letting an AI write in a live model takes trust. Trust should not be a leap.

With Prelude, the agent never writes first. It describes the change, and Nodal™ prepares a preview of everything that would be created, moved or deleted, value by value. Before anything becomes real, it looks at the model again. If somebody touched one of those elements in the meantime, that change is held back instead of written over their work.

You accept, and the whole change enters as one step. One Undo takes it all out.

`The numbers`&ensp;80 typed operations, a conflict check before writing and a hold queue for review.

## Power Engine

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/engine.jpg"><img src="assets/motion/engine.webp" width="1280" alt="Animation: three transparent cylinders named C#, Rust and Python receive loose blocks and compress them while a line of finished blocks keeps moving in front"></picture>

### Three languages. One logical engine.

Revit does its work on a single thread. Ask it to compare twenty thousand segments and the window turns white.

Power Engine moves the heavy work out of the way. C# takes the short jobs, Rust takes the big geometry and Python reads the documents. Nodal™ measures them on your own computer and learns who wins at each size, because the fastest one for ten elements is not the fastest for ten thousand.

Revit only gets the part that only Revit can do.

`The numbers`&ensp;Rust against C#: 11.3× on 20,000 segment contacts, 8.1× on nearest neighbor and 0.85× on a simple transform, so that one stays in C#. Measured on a 4-core Linux machine.

## Idiom

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/idiom.jpg"><img src="assets/motion/idiom.webp" width="1280" alt="Animation: a typed sentence sends a wave across eighty tiles, a few light up, and one rises"></picture>

### Say it your way. It knows the native one.

Most agents answer a request by writing a script. A new script each time, with new mistakes each time.

Idiom takes your sentence, in English or Spanish, and looks for the operation that already does it. Think of a map of everything Nodal™ can do, where your words are the address. The map lives on your computer. There is no second model listening and no remote service involved.

When nothing on the map fits, the agent can still write C#, with a permission tied to that agent, that document and that exact code.

`The numbers`&ensp;One tool, `nodal`, in front of 80 typed operations.

## Verdict

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/verdict.jpg"><img src="assets/motion/verdict.webp" width="1280" alt="Animation: a scan crosses beams, ducts and pipes, real collisions stay marked and are joined into two issues, and phantom ones move aside"></picture>

### Every collision gets a verdict.

On a construction project, a pipe inside its own insulation counts as a clash. So is a downlight set into its ceiling. A report that counts them all hides the duct that really cuts the beam.

Verdict compares every discipline with every other, then asks why each hit exists. The ones with an innocent explanation step aside with their reason written down. The rest are grouped by problem, because forty pipes against one beam is one conversation, not forty.

When you accept a clash, the decision is tied to the geometry. Move the duct, and the question comes back.

`The numbers`&ensp;7 disciplines, 21 pairs and 7 internal checks. Reports in BCF, HTML, CSV and JSON.

## Origami

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/origami.jpg"><img src="assets/motion/origami.webp" width="1280" alt="Animation: line symbols on a drawing sheet unfold and close into solid objects"></picture>

### Flat drawings, folded into families.

In AutoCAD, a panel is four lines and a name. In Revit it is an object with sides, a type and a place in a schedule. Between the two there is usually a person redrawing.

Mark the blocks in AutoCAD and Origami carries them over. It keeps the visible shape of the block as the symbol, keeps its insertion point, and builds the Revit family around them. You see the result, with its printed size, before anything is created.

DXF and DWG files can also be read with AutoCAD closed.

`Good to know`&ensp;Works with dynamic blocks in the state you see them.

## Flashback

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/flashback.jpg"><img src="assets/motion/flashback.webp" width="1280" alt="Animation: a stack of floors where one slides out at a time, each with an orange revision cloud around what changed in that round"></picture>

### What did it change three requests ago?

"What did the agent change?" is a fair question. Answering it by comparing two models by eye is not a fair answer.

Flashback remembers the work in rounds. When the agent goes quiet for 90 seconds, the round closes. Pick any of the last ones and revision clouds appear around exactly what was touched in it, drawn in the model, where you are already looking.

It stores names and places, not copies of your model, so it stays light.

`The numbers`&ensp;Up to 30 rounds back and 300 clouds per view. In the ribbon it is called Paint changes.

## Momentum

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/momentum.jpg"><img src="assets/motion/momentum.webp" width="1280" alt="Animation: a field of one thousand blocks rises, the lights go out at 480, and it continues from 481 until 990 are confirmed and 10 are listed as reverted"></picture>

### The power went out at 480. It resumed at 481.

Long jobs stop for small reasons: a crash, an update, a closed laptop. The worst part comes after, when nobody knows which half got done.

Momentum cuts the job into small units and writes down each one before and after it happens. When the computer comes back, Nodal™ compares its notes with the model. What is confirmed stays, what is missing continues, and what is uncertain is shown to you instead of guessed.

Nothing twice. Nothing lost in silence.

`The numbers`&ensp;Recorded simulation, outside Revit, with 1,000 units: 990 confirmed and 10 reverted, each one listed.

## Nightwatch

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/nightwatch.jpg"><img src="assets/motion/nightwatch.webp" width="1280" alt="Animation: a light passes over three program windows, finds a dialog blocking Revit, resolves it, and Revit works again"></picture>

### It stays awake when a program gets stuck.

One forgotten dialog can stop an agent for an entire night. From inside, Revit is frozen and cannot even say why.

Nightwatch looks from another process. It can tell a busy program from a blocked one, and it can read which dialog is in the way. If you already have a rule for that dialog, it is answered through the Autodesk API. If you do not, the agent gets the reason and stops waiting in the dark.

No simulated clicks. No taking over your screen.

`Good to know`&ensp;Covers Revit, AutoCAD and Navisworks.

## Relay

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/relay.jpg"><img src="assets/motion/relay.webp" width="1280" alt="Animation: one node builds half of a floor plan and leaves a work order, and a second node picks it up and finishes the plan"></picture>

### Agents change. The work continues.

Conversations run out. When a new agent takes over, it normally receives a wall of text, or nothing.

Relay hands over a work order: the goal, the steps, the decisions and what is still open. Not the whole chat, just what a good colleague would leave on your desk. Several agents can also work at the same time, because everything they write goes through one queue, in order.

They do not need to know about each other. The model never sees them collide.

`The numbers`&ensp;The compact profile exposes 10 tools instead of 21, which leaves more room for the work.

## Moodboard

<picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/motion/moodboard.jpg"><img src="assets/motion/moodboard.webp" width="1280" alt="Animation: a floor plan drawn by hand is pulled up into a living room, furniture drops in, and a sofa tries on two colors from a sample board"></picture>

### Next stop: SketchUp.

To every architecture and interior design student with a review on Monday: we see you.

A lot of good buildings start in SketchUp, somewhere between the third coffee and the fourth. So that is where Nodal™ wants to go next.

Picture it. Say *"pull the walls up to three meters"* and up they go. Ask for three layouts of the same living room and compare them side by side. Change the sofa to orange. Change it back. Nobody has to know.

You bring the taste. Nodal™ brings the patience.

`Good to know`&ensp;SketchUp is planned and is not part of Nodal™: Uno. There is no date yet, and when there is one, you will read it here first.

## Get Nodal™

**There is no public download right now.** The official release of Nodal™: Uno arrives in the coming days. This is how it will go:

1. Close Revit, AutoCAD and Navisworks, and run the installer. The three programs always get the same version.
2. Connect your agent. Setup registers Nodal™ in Codex and Claude, and any client that speaks MCP over stdio can use it.
3. Open a test model and ask for something small, such as *"how many light fixtures are on this level?"*

| Program | Versions |
| --- | --- |
| Revit | 2022 to 2027 |
| AutoCAD | 2022 to 2027 |
| Navisworks Manage | 2024 to 2027 |

## Contact

Nodal™ is built by Jose Jimenez. Write directly to **[jimjo2n@gmail.com](mailto:jimjo2n@gmail.com)** for:

- **Sponsorship** of the project.
- **Joint development**, if you build tools for construction or design and want to do it together.
- **Students** with a question, an idea or a request for a project.
- **Specific requests:** a workflow your company needs, a commercial license or a demonstration.

## License

Nodal will be **source available**: the code will be published here with the release, under PolyForm Strict 1.0.0, and anyone will be able to read it and use it for noncommercial purposes.

**Students** of architecture, engineering, construction and design will also have permission to use it free of charge in their coursework, thesis and portfolio. Paid work and work for a company, internships included, are not part of that permission.

 Changing it, redistributing it or using it commercially will need a license from the maintainer: [jimjo2n@gmail.com](mailto:jimjo2n@gmail.com). Until then, the text, the images and the logo in this repository are all rights reserved.

Maintained by [Jose Jimenez](https://github.com/Jimjo2n).

Autodesk, Revit, AutoCAD, Navisworks, Forma and BIM 360 are trademarks of Autodesk, Inc. SketchUp is a trademark of Trimble Inc. Other product names belong to their owners. Nodal™ is an independent project, not affiliated with any of them.
