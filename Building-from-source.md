# Build Instructions

## 🛠️ Dependencies

- **Pybind11** (x64-windows-static)
- **Python3.11** (debug, release, and added to PATH)
- **Microsoft Visual Studio**
- **AE SDK** (Provided with REPO)

---

## 📋 Steps

1. **Clone the Repository.**

2. **Open the .vcxproj file.** (Must have Visual Studio installed)
   - This should build the project out.

3. **Alter your paths to the location of your dependencies.**
   - Right Click on **PyShiftAE (solution)** and select properties.
   - Under `Configuration Properties` -> `General`, link to your AE plugin folder, typically located at:
     ```
     C:\Program Files\Adobe\Adobe After Effects 2023\Support Files\Plug-ins\Effects
     ```
   - Under `Configuration Properties` -> `VC++ Directories`, adjust `Include Directories` and `Library Directories` with the associated paths for Pybind11 and Python3.11.
     (NOTE: Link the folder path, not the items)
   - Under `Configuration Properties` -> `C/C++` -> `General`, adjust `Additional Include Directories` with the associated paths.
     (NOTE: Link the folder path, not the items)
   - Under `Configuration Properties` -> `Linker` -> `General`, adjust `Additional Library Directories` with the associated paths.
     (NOTE: Link the folder path, not the items)
   - Under `Configuration Properties` -> `Linker` -> `Input`, adjust `Additional Dependencies` and link the associated `python311.lib` and `python311_d.lib`

4. **Clean the solution and rebuild.**

5. **You should be good to go!**
