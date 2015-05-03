# Building MVC

## Dependencies
*A copy of Visual Studio 2013 or above
*An install of git. The github version works great for Windows

# Install DNVM
Paste this into powershell and watch as it installs dnvm, dnx & dnu. 
   >  &{$Branch='dev';iex ((new-object net.webclient).DownloadString('https://raw.githubusercontent.com/aspnet/Home/dev/dnvminstall.ps1'))}

## Getting the Code
Open git shell
Change into your favourite code folder and execute:
    git clone https://github.com/aspnet/mvc

After the code is in place, run
    .\build

The appropriate CLR will be selected, npm installed if not present, bower dependencies and dot net dependencies will download to supply an environment for development