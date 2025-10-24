# Tools List (what can the sysadmin ask the program to do on endpoint(s)?
## Linux:
* Check/apply for updates (dnf, apt)
* Check systemd units
* Check kernel version

## Windows:
* Check for updates (PS for Windows update, winget, choco?)
* Check system service info
* Check scheduled tasks

## Both:
* Check system "vitals" (cpu/ram/disk etc)


# (Sample) environment design:
<img width="1608" height="660" alt="image" src="https://github.com/user-attachments/assets/52a35d7b-4c03-4a5d-a2e6-6f499d790160" />


# Tech Stack overview:
* Endpoint program - Golang, for ease of use across each target OS
* Management program - Node.js/electron, so it's cross-platform GUI
* Backend server - Go? Python? idk

