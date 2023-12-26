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

Most configurable settings within the library use the Value interface to wrap the actual value.