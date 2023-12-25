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

Although you can do everything with this system without them, ParticleDrivers are the real powerhouse of the system. They are responsible for managing the behavior of particles. Think of them as a JME `Control` for particles instead of spatials. You can add a driver to a ParticleGroup like so:
```java
group.addDriver(myDriver);
```
The particle group will then call appropriate methods in the driver every frame or on specific events.

The ParticleDriver interface has 4 important methods:

1. `updateGroup(group, tpf)` is called once per frame, and is intended to update the ParticleGroup the driver is driving (passed as the `group` argument). Although it is sometimes useful, and necessary, perform operations on contained particles in this method.

2. `updateParticle(particle, tpf)` is called once per frame per particle in the driven group. This is dedicated to managing the behavior of existing particles. Don't attempt to perform operations on the driven group (such as spawning) in this method.

3. `particleAdded(group, particle)` is called whenever a particle is added to the driven group. This is a very important method for spawning particles, which I will get to later.

4. `groupReset(group)` is called when the driven group is *reset*. Resetting is restarting the particle group from the beginning of its "simulation," so drivers should also reset their properties when this occurs.

By implementing the ParticleDriver interface, you can write custom reusable behavior for your particles.

> Important: in JME, the `tpf` argument more or less represents the seconds per frame. Not so here. The ParticleGroup is able to increase or descrease `tpf` in order to make drivers run faster or slower or not run at all.

# Prebuilt Drivers

The library comes with a number of common prebuilt drivers. Most of them can be found as static instances in the `ParticleDriver` class:
* `ParticleDriver.Position` updates particle position based on linear velocity
* `ParticleDriver.Rotation` updates particle rotation based on angular velocity
* `ParticleDriver.Angle` updates particle screen-space angle based on angle speed (note: "rotation" is not the same as "angle")
* `ParticleDriver.TransformToVolume` transforms newly spawned particles to inside an `EmissionVolume` originating at the world transform of the ParticleGroup.
* `ParticleDriver.force(vector)` applies a constant force to existing particles throughout their lifetime.

To use any of these drivers, simply add them to a particle group.
```java
group.addDriver(ParticleDriver.Position);
```

# Emitter

I promised to reveal an easier way to create particles, and here it is. `Emitter` is a particle driver that emits particles at certain time intervals. At its core, Emitter still uses the same method to create particles as demonstrated above, but Emitter is designed to plug'n'play, which streamlines development a lot.

The Emitter class is abstract, because it supports the emission many different types of particles (see the advanced section), but you can create a non-abstract instance using `Emitter.create()`.
```java
Emitter e = Emitter.create();
group.addDriver(e);
```
> **Important**: an Emitter does not configure the properties of spawned particles, it just spawns them.

# ParticleFactory

To quickly write a ParticleDriver implementation that only messes with newly-spawned particles, use the ParticleFactory class. ParticleFactory "de-abstracts" all ParticleDriver methods except `particleAdded()` so you can quickly and cleanly write something to configure spawned particles.
```java
group.addDriver(new ParticleFactory() {
    @Override
    public void particleAdded(ParticleGroup group, ParticleData particle) {
        particle.color.set(ColorRGBA.Red);
    }
});
```

# EmissionVolume

EmissionVolumes are used to spawn particle in a random location within a defined space. ParticleGroup contains an EmissionVolume which can be accessed by drivers (like `ParticleDriver.TransformToVolume`) to correctly position particles when they are spawned. You can set the volume used by a group (and subsequent drivers) like so:
```java
group.setVolume(new EmissionPoint());
```
Using an EmissionVolume is easy. Pass in a transform, and it returns a position to spawn the particle at. For example, to position a particle at the world transform of a group:
```java
Vector3f pos = group.getVolume().getNextPosition(group.getWorldTransform());
particle.setPosition(pos);
```
> **Note**: drivers need not use the EmissionVolume attached to the driven group. They can use their own if they please.

# Use the Javadoc

Javadoc for this system is not lacking. Take some time to read the javadoc for key classes such as ParticleGroup, ParticleData, and ParticleDriver.