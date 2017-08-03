## Sign Up/Sign In
First you need to sign up to [AppVeyor](https://www.appveyor.com/). You can by the way, login with your Github account.

## GitHub Project
Add your github project in New Project. We can change the build version in Settings->General and add your build version in "Build version format" 1.0.{build} but we'll change it in appveyor configuration file.

Where {build} automatically increments from the "Next build version number" set.

## Build Version Number
Assigning version number to the AssemblyInfo before compiling the solution is done with the appveyor.yml

```
version: 0.11.{build}

configuration: Release
build:
  project: src/Rooko.sln

assembly_info:
  patch: true
  file: AssemblyInfo.*
  assembly_version: "{version}"
  assembly_file_version: "{version}"
  assembly_informational_version: "{version}"
```

## Badge
You can then use your badge into your website. As for this case, we add it to README.md. Go to Settings->Badges and you can choose an image type to embed to your site.

Here's the sample badge!

![](https://ci.appveyor.com/api/projects/status/qnvi3yqiiv139nkn?svg=true)