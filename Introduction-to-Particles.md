# Hello World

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

# Group Capacity

If you went ahead and tried other things with the particle system, you may have noticed that the system limits you to displaying one particle at a time. This is due to a system limitation. The particle geometry wants to allocate just enough memory for the maximum number of particles it must display at once in order to save resources. Therefore, ParticleGroup limits the maximum number of particles that it can hold at once. This is called the ParticleGroup's capacity. You can set the group's capacity using a constructor or a setter method.
```java
// set the capacity to 10
ParticleGroup group = new ParticleGroup(10);
// set the capacity to 20
group.setCapacity(20);
```
Now the system is able to accept more particles. Go ahead and try it.
> Note: it is discouraged to use `setCapacity` except during initialization, because it forces particle geometries to reload their buffers.

By default, added particles that make the group exceed its capacity are discarded. This behavior is sometimes undesirable since it can create weird "spawning artifacts." You can easily change this behavior by setting the overflow strategy on the group. The following snippet makes the group destroy the oldest particles in the group when an overflow occurs.
```java
group.setOverflowStrategy(OverflowStrategy.CullOld);
```
You can also write your own OverflowStrategies to fit unique situations.

# Updating Particles

Bringing particles to life is very easy with this system. For example, the following snippet makes each particle move 1 unit to the write every second.
```java
for (ParticleData p : group) {
    p.getPosition().addLocal(tpf, 0, 0);
}
```
This makes particles accelerate downward at -0.2 units and gradually get darker in color.
```java
for (ParticleData p : group) {
    p.linearVelocity.addLocal(0, -0.2f*tpf, 0);
    p.getPosition().addLocal(p.linearVelocity);
    p.color.set(p.color.get().mult(0.95f);
}
```
If at any point you'd like to destroy a particle yourself, you can call a particles `kill` method.
```java
for (ParticleData p : group) {
    p.kill();
}
```
The particle will be removed on the next group update.

# Drivers

Iterating over particles to animate them is alright, but the real power of the system emerges with the introduction of ParticleDrivers. Put simply, a ParticleDriver is an object that ParticleGroups use to update themselves and their particles.