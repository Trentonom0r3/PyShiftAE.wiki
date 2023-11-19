# PyShiftAE Documentation
Unlike a LOT of ExtendScript, EVERYTHING will be documented here.
## Module: PyShiftCore

### Class: `App`
- **Attributes:**
  - `project` (read-only): The current project.
- **Methods:**
  - `beginUndoGroup(undo_name: str = "Default Undo Group Name")`: Begins a new undo group with the specified name.
  - `endUndoGroup()`: Ends the current undo group.
  - `executeCommand(commandId: int)`: Executes a command with the specified command ID.
  - `reportInfo(info: str)`: Displays an alert box displaying the given string.

### Class: `Project`
- **Attributes:**
  - `activeItem` (read-only): The active item in the project.

### Class: `Item`
- **Attributes:**
  - `name` (read-write): The name of the item.

### Class: `FootageItem` (Inherits from `Item`)
- **Attributes:**

### Class: `FolderItem` (Inherits from `Item`)
- **Attributes:**

### Class: `CompItem` (Inherits from `Item`)
- **Attributes:**
- **Methods:**


