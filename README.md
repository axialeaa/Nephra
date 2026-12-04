![Nephra building blocks in a crimson forest, watermark saying "Alexia"](https://raw.githubusercontent.com/axialeaa/Axialeaa-BrandingAssets/refs/heads/main/MODS/Nephra/cover.png)

<div style="text-align: center;">
  <!-- FAPI -->
  <a href=https://modrinth.com/mod/fabric-api>
    <img alt="fabric-api" height="64" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/requires/fabric-api_vector.svg">
  </a>

  <!-- GitHub -->
  <a href=https://github.com/axialeaa/Nephra>
    <img alt="github" height="64" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/available/github_vector.svg">
  </a>

  <!-- Gallery -->
  <a href=https://modrinth.com/mod/nephra/gallery>
    <img alt="modrinth-gallery" height="64" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy/documentation/modrinth-gallery_vector.svg">
  </a>

  <!-- Ko-Fi -->
  <a href=https://ko-fi.com/axialeaa>
      <img alt="kofi-singular" height="64" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy-minimal/donate/kofi-singular_vector.svg">
  </a>

  <!-- Discord -->
  <a href=https://discord.gg/hfVmpeQhe8>
      <img alt="discord-singular" height="64" src="https://cdn.jsdelivr.net/npm/@intergrav/devins-badges@3/assets/cozy-minimal/social/discord-singular_vector.svg">
  </a>
</div>

<div style="text-align: center;">
    <h2> 
        📝 Magma Blocks have a special property...
    </h2>
    <p>
        They are actually entirely hollow, featuring a deeply vast and fractalline network of
        interconnected chambers. Caving studies suggest the formation (and later, expansion)
        of these chambers occurs sometime after the rock's initial formation, rendering the
        pressure of the inner plexus incredibly low; much lower than the intensity of the
        nether's atmosphere.
    </p>
    <p>
        When a fluid of high pressure meets an area of low pressure, it rushes to fill the space.
        "<i>Magma Block</i>" is the friendly name given to the lava-infused, suction-retained
        counterpart of a rock called <b>Nephra</b>.
    </p>
    <p>
        Placing a Magma Block in a cold environment next to a cooling catalyst (i.e. ice) slowly
        evacuates the lava inside, turning it back into Nephra.
    </p>
</div>

<div style="text-align: center;">
    <h2>
        📽️ Showcase video
    </h2>
    <a href=https://youtube.com/watch?v=pYQtyCenUzE>
      <img alt="Original teaser video" src="https://img.youtube.com/vi/pYQtyCenUzE/maxresdefault.jpg">
    </a>
</div>

<div style="text-align: center;">
    <h2>
        🎨 Customization
    </h2>
    <p>
        There are a number of gamerules for you to use to make your playthroughs just as you'd like
        them to be! They each must be prefixed with the namespace <code>nephra</code> in commands.
    </p>
</div>

|           Registry Identifier            | Description                                                                                                                                                   | Default Value |        Value Bounds        |
|:----------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------:|:--------------------------:|
|         `instant_block_cooling`          | Blue Ice cools Magma Blocks instantly. Points to block tag `#nephra:instant_magma_coolants`. "IN_COLD_BIOME" requires that the block is also in a cold biome. |     FALSE     | TRUE, FALSE, IN_COLD_BIOME |                                                 
| `passive_biome_cooling_requires_coolant` | Ice is required for passive cooling in cold biomes. Points to block tag `#nephra:passive_magma_coolants`.                                                     |     true      |        true, false         |                                                                  
|      `passive_biome_cooling_ticks`       | Magma Block cooling time in cold biomes. Time (in ticks) from the first random-tick after placement, when the Magma Block cools into Nephra.                  |     true      |           0...∞            |