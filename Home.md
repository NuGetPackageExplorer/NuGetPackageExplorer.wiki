Welcome to the NuGetPackageExplorer wiki!


# FAQ

## I get a SmartScreen error

This is expected. We don't have a (paid) code signing certificate. 

Expected error, press "run anyway:

<img src="https://cloud.githubusercontent.com/assets/5808377/14502356/2e40840a-01ab-11e6-99ee-6b033f59d05d.png" width=300>

## Installing with ClickOnce failed

Unfortunately ClickOnce / CodePlex is unstable. We see some sometimes http 500 errors from CodePlex when installing. Recommend to move to the [Windows Store](https://www.microsoft.com/en-us/store/p/nuget-package-explorer/9wzdncrdmdm3) version.

## Windows Store version crashes on "Open a local package (Ctrl+O)"

This is a known Office Insiders bug. It has been already fixed and will be deployed shortly. In the meantime you can avoid it renaming the Grooveex.dll.

```
for /r "%ProgramFiles(x86)%\Microsoft Office\root" %i in (GROOVEEX.*) do ren "%i" *.bad
for /r "%ProgramFiles%\Microsoft Office\root" %i in (GROOVEEX.*) do ren "%i" *.bad
```