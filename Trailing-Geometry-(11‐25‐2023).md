# Trailing Geometry
![demo of trailing geometry](https://github.com/codex128/Jme-VFX/blob/master/screenshots/demo-trail-effect.png?raw=true)

This uses a rudimentary particle system which I'm still in the progress of developing. The geometry's mesh generates two vertices for each particle and connects them to adjacent particles' vertices. By generating static particles
wherever the geometry moves, I can create a trail that follows the geometry.