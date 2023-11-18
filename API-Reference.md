# PyShiftAE Documentation
Unlike a LOT of ExtendScript, EVERYTHING will be documented here.
## Module: PyShiftCore

### Class: `App`
- **Attributes:**
  - `version` (read-only): The version of the application.
  - `project` (read-only): The current project.
- **Methods:**
  - `beginUndoGroup(undo_name: str = "Default Undo Group Name")`: Begins a new undo group with the specified name.
  - `endUndoGroup()`: Ends the current undo group.
  - `executeCommand(commandId: int)`: Executes a command with the specified command ID.

### Class: `Project`
- **Attributes:**
  - `name` (read-only): The name of the project.
  - `path` (read-only): The path to the project file.
  - `activeItem` (read-only): The active item in the project.

### Class: `Item`
- **Attributes:**
  - `name` (read-write): The name of the item.
  - `duration` (read-only): The duration of the item.
  - `time` (read-only): The current time of the item.

### Class: `FootageItem` (Inherits from `Item`)

### Class: `FolderItem` (Inherits from `Item`)

### Class: `CompItem` (Inherits from `Item`)
- **Methods:**
  - `frameAtTime(time: float) -> numpy.ndarray`: Returns a NumPy array of pixel data for the frame at the specified time.
  - `replaceFrameAtTime(img: numpy.ndarray, time: float)`: Replaces the frame at the specified time with the provided image data.


