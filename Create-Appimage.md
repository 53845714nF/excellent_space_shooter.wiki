# Create an Appimage

Create a dist.
```bash
python -m PyInstaller \
                   --onedir \
                   --windowed \
                   --name ExcellentSpaceShooter \
                   --collect-all pygame \
                   --add-data "assets:assets" \
                   main.py
```

Copy dist to AppDir:
```bash
cp -r dist/ExcellentSpaceShooter/* AppDir/usr/bin/
```

Create the final AppImage:
```bash
./appimagetool-x86_64.AppImage AppDir ExcellentSpaceShooter-x86_64.AppImage
```