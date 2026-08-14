Collection of useful Minecraft developer utilities

## Usage

1. Add `maven { url = uri("https://repo.repsy.io/kr1v/maven") }` into your `repositories` block
  * devutils releases for every minor version from 1.14.4 to latest, so you do not need to pick the closest Minecraft release to your development release
2. Add `modRuntimeOnly("net.kr1v.devutils:devutils:+:${project.minecraft_version}")` in your `dependencies` block