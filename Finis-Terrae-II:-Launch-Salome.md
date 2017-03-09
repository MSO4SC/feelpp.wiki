# How to run Salome-Platform into the CESGA visualization cluster


1. Open the [CESGA user portal](https://portalusuarios.cesga.es) in your web browser.
2. To sign in, use your Finis Terrae II user and password.
3. Go to *Tools/Remote visual.* menu
4. Click *Create remote desktop* icon.
5. A new *Available desktop* appears in the bottom part of the web, you can access it by clicking the screen icon.
6. A VNC desktop is showed. 
7. Open a console and load the Salome module typing: `$ module load udocker/1.0.0 salome/7.8.0 `
8. Launch Salome-Platform **TUI** typing the following in the console: `$ salome_tui args`
8. Launch Salome-Platform **GUI** typing the following in the console: `$ salome_gui`
