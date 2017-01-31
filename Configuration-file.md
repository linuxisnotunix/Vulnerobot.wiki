## Description
Contain all the components informations in a csv format. 
You can set the path to it with the flag config/c (default value: data/configuration)

## How to create it
- Find the corresponding CPE (version 2.2 currently used) : https://web.nvd.nist.gov/view/cpe/search
- Add a line by components and list the functions separated by coma

## Examples
```
Ubuntu ; 12.04 ; FP1,FP3 ; cpe:/o:canonical:ubuntu_linux:12.04
Ubuntu ; 16.10 ; FP1,FP2 ; cpe:/o:canonical:ubuntu_linux:16.10
Microsoft Windows ; 7 ; FP2,FP3 ; cpe:/o:microsoft:windows_7
Microsoft Windows ; 8.1 ; FP2 ; cpe:/o:microsoft:windows_8.1
Mozilla Firefox ; 48 ; FP2 ; cpe:/a:mozilla:firefox:48
Adobe Acrobat DC ; 15.006.30173 ; FP1,FP2 ; cpe:/a:adobe:acrobat_dc:15.006.30173
Adobe Reader ; 11.0.04 ; FP1,FP3 ; cpe:/a:adobe:acrobat_reader:11.0.04
```