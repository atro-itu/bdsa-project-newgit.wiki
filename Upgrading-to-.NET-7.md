## Some notes on upgrading to .NET 7

### MacOS

Download the installer from [the download page](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)
<br>
Remember to choose the correct architecture. (M1 -> Arm64, non-Apple -> x64)
<br>
Probably works, I haven't tried :D

### Linux

Add the Microsoft apt-repository
```bash
wget https://packages.microsoft.com/config/ubuntu/22.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
```
Install dotnet-7 sdk

```sudo apt install dotnet-sdk-7.0```

### Notes

Don't forget to update EF Core tools

`dotnet tool update --global dotnet-ef --version 7.0.0`