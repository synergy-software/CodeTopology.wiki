##Prerequisites 
### SVN repositories
CodeTopology is using svn.exe to generate svn log. It is a part of TortoiseSVN so you have to install TortoiseSVN with selected "command line client tools" option.

![TortoiseSVN install](https://github.com/synergy-software/CodeTopology/blob/master/doc/TeamCity/Step00.jpg?raw=true)


##Configure Version Control Settings
In "Checkout Options"  set "VCS checkout mode" to **"Automatically on agent (if supported by VCS roots)"**

![VCS checkout mode](https://github.com/synergy-software/CodeTopology/blob/master/doc/TeamCity/Step03.jpg?raw=true)

In VCS root option set **"Working copy format"** to version of installed TortoiseSVN.

![VCS checkout mode](https://github.com/synergy-software/CodeTopology/blob/master/doc/TeamCity/Step04.jpg?raw=true)


##Create report tab
Go to **Report Tabs"** in **Project Settings** and click **Create new build report tab**. Fill the form as follows:

![VCS checkout mode](https://github.com/synergy-software/CodeTopology/blob/master/doc/TeamCity/Step06.jpg?raw=true)


##Create build step do generate report file

Unpack CodeTopology.zip on the same server where is installed TeamCity (or TC agent is woring)
for example C:\Tools\CodeTopology. Next add to your build a powershell build step configured as follows:

![VCS checkout mode](https://github.com/synergy-software/CodeTopology/blob/master/doc/TeamCity/Step01.jpg?raw=true)

**Script source** for SVN repository
```powershell
c:\Tools\CodeTopology\GenerateReport.ps1 -VCS SVN -CheckoutDir %system.teamcity.build.checkoutDir%
```

**Script source** for Git repository
```powershell
c:\Tools\CodeTopology\GenerateReport.ps1 -VCS Git -CheckoutDir %system.teamcity.build.checkoutDir%
```

...and the last step is to add "CodeTopologyReport.html" file to your build artifacts (Artifact paths field)

![VCS checkout mode](https://github.com/synergy-software/CodeTopology/blob/master/doc/TeamCity/Step02.jpg?raw=true)
