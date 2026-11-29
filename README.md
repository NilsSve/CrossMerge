# CrossMerge

**CrossMerge** is a powerful data synchronization tool designed to seamlessly connect and update different databases.

## Features

- **Easy Integration**: Connect virtually any software package that utilizes a database to another database in just a few minutes. No modifications to database structures or programming are required.
- **User-Friendly Interface**: Utilize the CrossMerge Builder to effortlessly connect database table pairs (Source and Target) using a simple point-and-click interface.
- **Automated Updates**: Run the CrossMerge Engine to update your data. You can schedule updates to run at specific times using tools like Windows Scheduled Tasks.

![Sample image of the CrossMerge Builder program](Bitmaps/CrossMergeBuilder.png)

## Scheduled runs and preview

The CrossMerge Engine runs a collection by itself when it is started with the collection's name:

```
CMEngine64.exe "My Collection"              run the collection, then end the program
CMEngine64.exe "My Collection" /preview     compare only: report what a run would change, write nothing
```

The program opens its window, runs the collection without any message box, writes the result to the log
(the "View Log" page) and ends with an exit code that a scheduled task or a script can read:

| Exit code | Meaning |
|---|---|
| 0 | Done (or, with /preview, compared) without errors |
| 1 | Done, but with errors - see the log |
| 2 | The collection name was not found |
| 3 | The run was cancelled |
| 4 | No data tables are selected in the collection |

**Preview** - also the **Preview** button next to the table list in the Engine - runs the same comparison
as Start, but changes nothing in the target or the source tables. The log then tells, per data table, how
many records a real run *would* update, create and delete.

**Windows Task Scheduler:** create a task with the action "Start a program", program
`C:\...\Programs\CMEngine64.exe`, arguments `"My Collection"`, and "Start in" the same Programs folder.
CrossMerge is a Windows program with a window, so choose **"Run only when user is logged on"**: a task that
runs with nobody logged on has no desktop to show the window on.

A command-line run used to write the collection into the Engine's settings (SncSys) and was meant to set it
back afterwards; that never happened, and the "AutoStart" setting it left behind hid every message box of
later runs at the desk. The run now keeps its settings in memory, and the Engine resets an AutoStart left over
from earlier versions when it starts.

## Licensing and Support

CrossMerge is available as an open-source version, which is free to use. However, please note that the free version does not include support. For support options, please contact us at [support@rdctools.com](mailto:support@rdctools.com). You can purchase a full license with lifetime updates and support for only $395.

## Requirements

CrossMerge is built with **DataFlex 26** (64-bit) and needs a DataFlex 26 Client Engine to run. The DataFlex 25
workspace, `CMOS25.0.sws`, is still there for DataFlex 25.

## Setup after cloning

**DataFlex 26:** open **`CrossMerge.sws`** in the DataFlex 26 Studio. Its libraries (DFAbout, DUF, RDCToolsLib,
vWin32fh, and DFUnit for the unit tests) are DataFlex 26 packages: the Studio, or `df-cli config CrossMerge.sws`,
installs them into `DfPkg\` from `CrossMerge.sws.lock`. `DfPkg\` is not committed.

**DataFlex 25:** the libraries of `CMOS25.0.sws` are **not** stored in this repository either (they are
gitignored). Run **`setup.bat`** once from the repository root and it provides them, behaving differently by
machine so one arrangement serves both maintainer and user:

- On a machine with the shared RDC library pool next door (a sibling `..\Libraries` carrying the
  marker file `.rdc-library-pool`), it makes `Libraries\` a **junction** to that pool — one shared,
  editable copy of every library.
- Otherwise it **clones** the libraries into this workspace's own `Libraries\` folder:
  isolated, self-contained, and it never writes anywhere outside this workspace. (DUF comes from
  the current `Library-DUF` repo; the old `DbUpdateFramework` repo is superseded by it.)

It also runs `skip-local-data.cmd` so your local `Data\` database changes stay on your machine.
Either way `Libraries\` is local-only and never committed — re-run `setup.bat` any time it looks
missing or out of date. (Because `Libraries\` may be a junction, do not run `git clean -x` here.)

## Unit tests

`AppSrc\UnitTests.src` is the unit-test program of the workspace, built on
[DFUnit](https://github.com/NilsSve/Library-DFUnit) (a package in the DataFlex 26 workspace; for
`CMOS25.0.sws`, `setup.bat` provides `Libraries\DFUnit`). The
tests are in `AppSrc\o<Subject>-Tests.pkg`, one file per subject, and `AppSrc\oUnit_Tests.pkg` lists them. The
first files cover code that needs no database: the index segments read from a string
(`cIndexArrayFromString`), the `|`-separated settings lists (`cSynchFlagsArray`, `cConstraintsArray`) and the
driver each database type is opened with (`ConvertCMDbTypeToDriverID`).

Compile `UnitTests.src` in the Studio and run it, or run `Programs\UnitTests64.exe -c` to get the results on
the console (exit code 0 when all passed).

---

DataFlex is a registered trademark of Data Access Corporation, Miami, FL, USA. Please note that DataFlex is not free software.
