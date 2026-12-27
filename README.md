<div align="center">

<p align="center"><picture><img src="https://i.ibb.co/vCr2ZfP4/samp-physics.png" alt="SampPhysics" width="640"></picture></p>

<p align="center">
  <a href="https://www.curseforge.com/minecraft/mc-mods/sampphysics"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact/available/curseforge_vector.svg" alt="Available on CurseForge"></a>
  <a href="https://fabricmc.net"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact/supported/fabric_vector.svg" alt="Fabric"></a>
  <a href="https://www.curseforge.com/minecraft/mc-mods/fabric-api"><img src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/compact/requires/fabric-api_vector.svg" alt="Requires Fabric API"></a>
</p>

### Your builds can <u>*finally*</u> move. Time to make some pods.

### UPDATE WORLDS: [CLICK HERE!](https://github.com/Samp-ul/Samp-Physics/releases/tag/Pre-Release)

SampPhysics is the physics engine behind Samp Coasters. It turns blocks into pods that fall, tip over, float and bump into things! It runs on Fabric for Minecraft 26.1.2, 26.2, and 26.3.

<p><em><strong>(find a full list of everything it does on <a href="https://www.curseforge.com/minecraft/mc-mods/sampphysics">CurseForge</a>)</strong></em></p>

</div>

---

## Installing

**Playing Samp Coasters 1.6.0?** You already have it. It comes inside the jar!

1. Grab the jar for your Minecraft version from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/sampphysics).
2. Put it in your `mods` folder along with [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api).
3. Playing on a server? It needs to be on the server and on every player's client.

## Making a mod with it

SampPhysics is a library, so your mod can make its own pods!

- [Modder's guide](https://github.com/Samp-ul/Samp-Physics/wiki/Modding-Guide)
- [Commands](https://github.com/Samp-ul/Samp-Physics/wiki/Commands)

Add it in `build.gradle` with CurseMaven (just keep the line for your Minecraft version):

```groovy
repositories {
    exclusiveContent {
        forRepository {
            maven {
                url "https://cursemaven.com"
            }
        }
        filter {
            includeGroup "curse.maven"
        }
    }
}

dependencies {
    // 26.3
    implementation "curse.maven:sampphysics-1829987:10639510"
    // 26.2
    implementation "curse.maven:sampphysics-1829987:10639506"
    // 26.1.2
    implementation "curse.maven:sampphysics-1829987:10639497"
}
```

Have Fun! :D and go create wonderful things.
