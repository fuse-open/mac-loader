# uno-mac

[![NuGet](https://img.shields.io/nuget/v/uno-mac-loader-x64.svg?style=flat-square)](https://www.nuget.org/packages/uno-mac-loader-x64)

macOS Uno App Loader for .NET 10 (arm64 and x64)

## Building from source

1. Make sure the `macos` workload is installed and up-to-date

```shell
sudo xcode-select -s /Applications/Xcode.app
dotnet workload install macos
```

2. Build macOS app and NuGet package

```shell
./build.sh
```
