The first step to creating a particle system is creating a ParticleGroup.
```java
ParticleGroup group = new ParticleGroup(1);
```
In order to update, the group must be attached to the scene graph.
```java
rootNode.attachChild(group);
```
Unlike other particle systems JMonkeyEngine offers, this system does not automatically spawn particles. You need to add particles to the group yourself, like so.
```java
group.add(new ParticleData());
```
> **Important**: this is the *most primitive* method of creating particles. I will get into better methods later on.

A particle system that cannot be seen is pretty boring. Let's create a particle geometry that displays all the particles belonging to the particle group.
```java
TriParticleGeometry geometry = new TriParticleGeometry(group, MeshPrototype.QUAD);
Material mat = new Material(assetManager, "MatDefs/particles.j3md");
geometry.setMaterial(mat);
group.attachChild(geometry);
```
Run the application. You should see a single white particle at position `(0,0,0)`. The particle will survive for exactly one second before disappearing. If you want the particle to survive longer, you can set the particle lifetime using a constructor.
```java
// create a particle that survives for ten seconds
new ParticleData(10);
```

