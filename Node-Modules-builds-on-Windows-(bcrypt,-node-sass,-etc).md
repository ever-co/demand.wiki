In order to build some of NodeJS modules, you need to have Windows Build Tools installed on Windows OS.

There are two ways how to do it (select one or another):
1) `npm install --global --production windows-build-tools`
2) install https://chocolatey.org/packages/visualcpp-build-tools/14.0.25420.1 with [Choco](https://chocolatey.org)

Next, you may need to add VCTargetsPath environment variable with value `C:\Program Files (x86)\MSBuild\Microsoft.Cpp\v4.0\v140`

**Important Note: do NOT forget to close the console and open it again after you installed build tools because it set env vars which apply only after console restart!**