```
@echo off
rem ********************************************************************************
rem Packages and publishes the NuGet packages.
rem ********************************************************************************
setlocal enabledelayedexpansion



:for_all_packages
for /d %%d in (YourSolution*) do (
    if exist "%%d\*.nuspec" (
        echo Publishing '%%d'...
        pushd "%%d"
        ..\nuget.exe pack -Properties Configuration=release -Version <Version>
        if !errorlevel! neq 0 popd & exit /b !errorlevel!
        for %%p in (*.nupkg) do (
            ..\nuget.exe push "%%p" -Source "<nuget repo source> -ApiKey <api-key>             
        )
        popd
    )
)

:success
exit /b 0

:usage
    echo.
    echo USAGE: %~n0 ^<folder^> [--debug ^| --release]
    echo.
    echo e.g.   %~n0 D:\Work\Test\NuGet --release
    echo.
    echo Note: --release is the default.
    echo.
goto :eof
``` 