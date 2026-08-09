# Particles in Axmol

## Native particle system

Axmol includes a [particle system](https://en.wikipedia.org/wiki/Particle_system), which can be used for generating complex visual effects as explosions, fire or rain. Particles are performant and they can be used for creating complex visuals, but trying to keep their number low is recommendable.

Axmol has some built-in particle effects: `ParticleFire`, `ParticleFireworks`, `ParticleGalaxy`, `ParticleExplosion`, `ParticleRain` and many others. You'll find all the built-in effects in [the documentation](https://axmol.dev/manual/latest/d5/dac/classax_1_1_particle_fire.html). You can modify them in order to get the desired effect.

If those are not enough and you want a more tailored solutions, there are available online and native tools, both free and paid, that you can use to generate a `.plist` file to use in your game or application with `ParticleSystemQuad`:

```
auto myEmitter = ParticleSystemQuad::create("myEmitterFile.plist");

myEmitter->setTexture(Director::getInstance()->getTextureCache()->addImage("myParticleImage.png"));
myEmitter->setPosition(Vec2(100, 100));

scene->addChild(myEmitter);
```

Please remember the emitter node doesn't disappear even if the particle effect itself has finished. Please make sure you remove the node with `myEmitter->removeFromParent()` after using it.

### Free tools

- [Particle2dx](http://danialias.com/particle2dx/): web-based particle editor ([GitHub](https://github.com/danialias/particle2dx/))
- [Felgo Particle Editor](https://blog.felgo.com/android-development/felgo-particle-editor-for-cocos2d-and-felgo): multiplatform particle editor.

### Paid tools

- [Particle Designer](https://www.71squared.com/particledesigner) (MacOS)
- [Particle Creator Pro](https://www.fifthbattery.com/apps/particlecreator) - [Mac App Store](https://apps.apple.com/jp/app/particle-creator-studio/id6464330385?l=en-US&mt=12) (MacOS)

## Effekseer

[Effekseer](https://effekseer.github.io/en/) is included with Axmol as an extension, `OFF` by default (see how to activate it [here](https://github.com/axmolengine/axmol/wiki/Extensions)). It's a powerful particle editor, but it works in a different way than the native particle system. You can find the documentation and tutorials in [their website](https://effekseer.github.io/en/documentation.html).


