Auto Pot & Restock (client-side, Fabric 1.21.1)
G (Auto Pot key): looks straight down, throws one healing splash potion from your hotbar, then restores your view.
  The GUI can switch this key to "Toggle auto heal" mode, which throws automatically below a health threshold.
H = toggle Potion Restock (only while your inventory is open).
Right Shift = settings GUI (key mode, health threshold, throw cooldown, restock delay, look-down hold).
All keys rebindable in Controls. Settings saved to config/autopotrestock.properties.
Build with GitHub Actions: push the CONTENTS of this folder to a GitHub repo, open Actions > build, download the jar artifact (use the one without -sources).
Or on a PC: install Gradle 8.8 + JDK 21, run "gradle build", jar is in build/libs/.
