__DO NOT PUT__ THOSE LINE __INSIDE__ `buildscript { ... }` BLOCK IN `build.gradle`
```gradle
repository {
    maven {
        url = "https://cursemaven.com/"
    }
} 
```

Then find the `dependencies` block underneath the `repository` block 
```gradle
dependencies {
    // MINECRAFT DEPENDENCY HERE

    // Patchouli DataGen Lib Dependencies here
    implementation fg.deobf('curse.maven:patchouli-datagen-<project_number>:<library_file_id>')
}
```

Note: <project_number> and <library_file_id> will be updated after lib is published
