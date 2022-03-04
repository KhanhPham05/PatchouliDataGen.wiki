__DO NOT PUT__ THOSE LINE __INSIDE__ `buildscript { ... }` BLOCK IN `build.gradle`

## Repository
```gradle
repository {
    maven {
        url = "https://cursemaven.com/"
    }
} 
```

## Dependencies
Then find the `dependencies` block underneath the `repository` block 
```gradle
dependencies {
    // MINECRAFT DEPENDENCY HERE

    // Patchouli DataGen Lib Dependencies here
    implementation fg.deobf('curse.maven:patchouli-datagen-ptd-lib-585667:${file_id}')
}
```

## How to get the file id ?

The README.md in the source code mentioned this step
