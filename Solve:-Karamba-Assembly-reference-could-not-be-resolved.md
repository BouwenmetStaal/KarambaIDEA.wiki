Karamba3D 2.2.0 can be installed via the usual msi-installer which puts it in the directory which was always used (C:\Program Files\Rhino 7\Plug-ins\Karamba).
It is now also possible to do the installation via the McNeel package manager YAK. Then it is placed by YAK to 
the user's personal folder. In my case C:\Users\Clemens_2\AppData\Roaming\McNeel\Rhinoceros\packages\7.0\Karamba
I haven't found a good way to deal with this problem. There is no easy solution (see https://discourse.mcneel.com/t/yak-installed-plugin-path-for-grasshopper-script-components/128004).
What I did so far is put a link to the installation directory to 'C:\ProgramData\Karamba3D'.


Error message:

![image](https://user-images.githubusercontent.com/48355355/174578792-03670b53-8db0-4438-a7f9-b7a28c15b66d.png)

Folder where the assembly can be referenced:
C:\Users\USERNAME\AppData\Roaming\McNeel\Rhinoceros\packages\7.0\Karamba3D\2.2.0.12
![image](https://user-images.githubusercontent.com/48355355/174580375-45ce450e-aef5-478a-8ccd-f2a98b9612af.png)

