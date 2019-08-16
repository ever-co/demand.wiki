In some cases cloning the repo with symlinks cause issues on Windows PCs (we were unable identity why exactly that happens).

So, this is a full list of commands useful to "recreate" symlinks (run from Console running as Administrator on Windows from root of the mono-repo):

```
cmd /c rmdir .\admin\website-angular\src\modules\server.common
cmd /c rmdir .\admin\website-angular\src\modules\client.common.angular2
cmd /c rmdir .\backend\api\src\modules\server.common
cmd /c rmdir .\carrier\mobile-ionic\src\modules\server.common
cmd /c rmdir .\carrier\mobile-ionic\src\modules\client.common.angular2
cmd /c rmdir .\merchant\tablet-ionic\src\modules\server.common
cmd /c rmdir .\merchant\tablet-ionic\src\modules\client.common.angular2
cmd /c rmdir .\shop\mobile-ionic\src\modules\server.common
cmd /c rmdir .\shop\mobile-ionic\src\modules\client.common.angular2
cmd /c rmdir .\shop\website-angular\src\modules\server.common
cmd /c rmdir .\shop\website-angular\src\modules\client.common.angular2
mklink /D admin\website-angular\src\modules\server.common shared\core
mklink /D admin\website-angular\src\modules\client.common.angular2 shared\core-angular
mklink /D backend\api\src\modules\server.common shared\core
mklink /D carrier\mobile-ionic\src\modules\server.common shared\core
mklink /D carrier\mobile-ionic\src\modules\client.common.angular2 shared\core-angular
mklink /D merchant\tablet-ionic\src\modules\server.common shared\core
mklink /D merchant\tablet-ionic\src\modules\client.common.angular2 shared\core-angular
mklink /D shop\mobile-ionic\src\modules\server.common shared\core
mklink /D shop\mobile-ionic\src\modules\client.common.angular2 shared\core-angular
mklink /D shop\website-angular\src\modules\server.common shared\core
mklink /D shop\website-angular\src\modules\client.common.angular2 shared\core-angular
```

However, in all PATHs above used in `mklink`, it looks like full PATH is required, e.g. like
`mklink /D C:\Coding\Ever\ever\backend\api\src\modules\server.common C:\Coding\Ever\ever\shared\core`, otherwise symlinks created the wrong way and did not work...

Note: see the relevant [issue](https://github.com/ever-co/ever/issues/519) for more details.