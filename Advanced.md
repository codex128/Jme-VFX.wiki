# ParticleGroup Inheritance

By attaching (via `attachChild`) particle groups together, groups can inherit certain properties from parent groups, the most important being pausing and update speed. This is extremely useful for effects that require multiple particle groups to achieve the correct result.

> **Important**: a particle group must have a direct parent/child relationship with another group in order to inherit properties.

# Extending ParticleData

Most objects dealing with ParticleData use generics to represent the ParticleData type. This is so that extensions of ParticleData can more easily be integrated into the system.

# Pausing ParticleGroups

Particle groups are able to be completely paused. They will deny all new particles, will not remove dead particles, and will not update drivers. This is useful for editing particles: the designer can look more closely at the effect.

# Spawner Interface

This interface includes basic methods for spawning particles. As a rule, all classes directly engaged in spawning particles should implement this, because drivers may sometimes request a Spawner to delegate spawn management to.

# EmitFromParticles

This driver emits particles from particles belonging to a different group. It requires having a Spawner to delegate spawn management to.

# Value Interface

Most configurable settings within the library use the Value interface to wrap the actual value. This is so that the values can be more easily animated or controlled by outside systems. While this system is already quite powerful, it is under development as it is clunky to work with.

The Value interface contains several useful static methods for creating Value implementations.
```java
// creates a standard configurable value
Value.value(Object)
// creates an unchangable value
Value.constant(Object)
// generates random float between the specified floats
Value.random(float, float)
```
Other implementations include Range, Random, and ValueCurve. Range and ValueCurve change over particle lifetime.

For Value objects that are "uncertain" (like Random), they generate and save their current value when asked to generate, and then save the current value to be returned by `get`.

# Interpolation and Easing

The Interpolator interface linearly interpolates between two objects. So far, there are implementations that interpolate floats, integers, Vector3f, Vector2f, and ColorRGBA. Many Value implementations that return an object within a range ask for an Interpolator.

EasingFunction is already built-in to JME, but we built our own set of public static implementations in the `Ease` class. The job of EasingFunction is not to interpolate between two objects, but is to map a linear range of values between 0 and 1 to a more interesting range between 0 and 1. This is often paired with Interpolator to make interesting transitions between two objects.