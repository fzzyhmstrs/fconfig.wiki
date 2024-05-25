Welcome Mod Dev! Lets get your Fzzy Config system up and running. Guides in this wiki will cover two basic cases: _Minimal Effort_ and _Above and Beyond_. Feel free to take whatever route suits your needs!

## Starting Fresh
Creating a new mod and using Fzzy Config from the start? Thank you for choosing Fzzy Config! Take a trip to the New Configs guide for the step-by-step proceses.

[[New Configs]]

## Switching from Another Library
Making the leap from another config lib to this one? Welcome aboard! Check out the Existing Configs guide for the steps you'll need to integrate your existing system into Fzzy Configs.

[[Existing Configs]]

## Depending on Fzzy Config
Add the following to your build script to depend on Fzzy Config:

#### Repositories section
``` Kotlin
// kotlin
maven {
    name = "Modrinth"
    url = uri("https://api.modrinth.com/maven")
    content {
        includeGroup("maven.modrinth")
    }
}
```
``` java
// java
maven {
    name = "Modrinth"
    url = "https://api.modrinth.com/maven"
    content {
        includeGroup "maven.modrinth"
    }
}
```

#### Dependencies section:
``` kotlin
// kotlin
val fzzyConfigVersion: String by project //define this in your gradle.properties file
modImplementation("maven.modrinth:fzzy-config:$fzzyConfigVersion")
```
``` java
// java
modImplementation "maven.modrinth:fzzy-config:${project.fzzyConfigVersion}"
```

**NOTE: `include` or similar jar-in-jar mechanisms is not allowed in the terms of the [TDL-M license](https://github.com/fzzyhmstrs/Timefall-Development-Licence-Modified) that Fzzy Config is released under**

## Documentation
Check out the projects API documentation for detailed overviews of all classes, methods, and so on.

<a href="https://fzzyhmstrs.github.io/fconfig/" title="Documentation Link"> <img src="https://github.com/fzzyhmstrs/fconfig/blob/master/docs/images/docs_banner.png" alt="documentation button"/> </a>

[![Documentation Button](https://github.com/fzzyhmstrs/fconfig/blob/master/docs/images/docs_banner.png "link to documentation")](https://fzzyhmstrs.github.io/fconfig/)

## Further Help
Stuck? Drop a line in my Discord server and I will help you out.

[![Join the Discord](https://i.imgur.com/iXATO6K.png)](https://discord.gg/zDbaYmUba2)