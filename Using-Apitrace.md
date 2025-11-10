# Recording an apitrace 
This guide in detail describes how to create an apitrace capture of a game, which can be very useful for debugging purposes.
## On Linux
### Common
* Check whether the game is 64-bit or 32-bit.

To determine that on Linux, use `file` command in the terminal:
> file /path/to/executable/program.exe

where `/path/to/executable/` is an an actual location of the game's EXE file and `program.exe` is its actual name.
If the game is **32-bit**, you will see this in the output
> PE32 executable (GUI) Intel 80386, for MS Windows

And if it's **64-bit**, you will get this instead:
> PE32+ executable (GUI) x86-64, for MS Windows

* Download prebuilt apitrace files:

If the game is **32-bit**
>https://github.com/apitrace/apitrace/releases/download/13.0/apitrace-13.0-win32.7z

And if it's **64-bit**
>https://github.com/apitrace/apitrace/releases/download/13.0/apitrace-13.0-win64.7z

* Extract the archive. 
* Now you have to copy the appropriate `d3d8.dll`, `d3d9.dll`, `d3d11.dll`, `dxgi.dll` and `dxgitrace.dll` files.

If the game is **32-bit**, choose the files located in 
>apitrace-13.0-win32/lib/wrappers

And if it's **64-bit**, choose the file located in
>apitrace-13.0-win64/lib/wrappers

### With dxvk
Is usually fine for issues related to visuals and performance. This is the default for Proton or any Wine prefix with dxvk installed.

* Copy those DLL files into **the same folder as the game's .EXE**.

Skip to [Common continued](https://github.com/doitsujin/dxvk/wiki/Using-Apitrace#Common-continued)

### With wined3d
Is usually a better choice for crashes or other special cases when requested by a developer.

* Copy those DLL files into **the same folder as the game's .EXE**.

#### Using regular system Wine
* Open `winecfg` and add a `native,builtin` override for `d3d8`, `d3d9`, `d3d11` and `dxgi.dll`. Expand the section below for a GIF that showcases the process.
<details>
  <summary>GIF showcase</summary>
  
![Peek 2020-04-09 17-32](https://user-images.githubusercontent.com/10602045/78906537-29951b00-7a88-11ea-8142-3681f1ba8af0.gif)
</details>

Alternatively when the game is launched through terminal `WINEDLLOVERRIDES="d3d8,d3d9,d3d11,dxgi=n,b"` can be inserted in front of the launch command.

* Remove any dxvk files that has been installed in to the prefix.

#### Using Proton through Steam
* Locate the games Launch Options by right clicking the game in Steam and selecting Properties. Insert `PROTON_USE_WINED3D=1 WINEDLLOVERRIDES="d3d8,d3d9,d3d11,dxgi=n,b" %command%` and close the properties again

### Common continued

* Launch the game and try to reproduce your issue as fast as possible, then exit the game after that (using ALT+F4 is fine).
* Locate the .trace file. If you've done everything correctly, in wine, you can usually find it in `/path/to/prefix/drive_c/users/USERNAME/Desktop`, where `/path/to/prefix` is the location of your Wine prefix and `USERNAME` is your username in the system.
The file should have the size of at least a few hundred megabytes (or at least one hundred if the game is very simple), quite often it's a few gigabytes.
If the size is way less than that (like a few bytes or kilobytes) and/or the game crashed during the tracing process, then it means it's is not really traceable, at least on Linux. Make sure you mention this.
* Compress the .trace file with an external tool in a common file format like `.tar.xz`. Then share it using a common file sharing service like Google Drive or Mega. **Don't** use Firefox Send and other temporary file sharing services, as the link to the file may expire before the person it was made for can download it.

Once you've successfully created an apitrace, you can delete the apitrace dll files from the game folder and remove any added launch options.

## On Windows
If you have access to Windows, it's best that you perform the tracing on it rather than on Linux.
* Check whether the game is 64-bit or 32-bit. 
To do that on Windows, right-click on the executable file you want to check, select “Properties”, then click the tab “Compatibility”.

If the first Windows version in the list is "Windows Vista", then it means the game is **64-bit**.
 
If you see older Windows versions in that menu, like "Windows 98", then the game is **32-bit**.

![](https://cdn.discordapp.com/attachments/545938151739228191/604369144892358667/compatibility-check.png)
* Download prebuilt apitrace files:

If the game is **32-bit**
>https://github.com/apitrace/apitrace/releases/download/13.0/apitrace-13.0-win32.7z

And if it's **64-bit**
>https://github.com/apitrace/apitrace/releases/download/13.0/apitrace-13.0-win64.7z

* Extract the archive. 
* Now you have to copy the appropriate `d3d9.dll`, `d3d11.dll`, `dxgi.dll` and `dxgitrace.dll` files.

If the game is **32-bit**, choose the files located in 
>apitrace-13.0-win32/lib/wrappers

And if it's **64-bit**, choose the file located in
>apitrace-13.0-win64/lib/wrappers
* Now copy those DLL files into **the same folder as the game's .EXE**.
* Launch the game and do what you usually do to reproduce your issue when using dxvk as fast as possible, then exit the game after that (using ALT+F4 is fine).

**Note:** Using apitrace in this way on Windows will not utilize dxvk and so it is expected that the issue won't show. We will later replay the trace file locally with dxvk to hopefully reproduce then.
* The .trace file should be located on your Desktop.
* Locate the .trace file. If you've done everything correctly, you can usually find it on your desktop.
The file should have the size of at least a few hundred megabytes (or at least one hundred or so if the game is very simple), quite often it's a few gigabytes.
If the size is way less than that (like a few bytes or kilobytes) and/or the game crashed during the tracing process, then it means it's is not really traceable, at least on Linux. Make sure you mention this.
* Compress the .trace file with an external tool (like 7zip) in a common file format like `.zip`. Then share it using a common file sharing service like Google Drive or Mega. **Don't** use Firefox Send and other temporary file sharing services, as the link to the file may expire before the person it was made for can download it.

# Advanced capturing via hooking the game exe
Some games don't load the apitrace DLLs from their working directory, so you can use apitrace to hook the graphics API you are interested in instead with the following command:

`apitrace.exe trace -a <API> <game.exe>`

### Advanced capturing for games not loading local DLLS via path overrides
Some programs prevent apitrace DLLs to be loaded from next to their executable or directly load system DLLs.
This means we have to put apitrace into the system folder, but this prevents apitrace from loading a proper DirectX implementation since it will try to load itself. 
Luckily apitrace has a feature to set a custom folder from which the DirectX DLLs will be loaded.

Be sure to use the appropriate architecture for the DLLs and the corresponding system folder. On 64bit Wine prefixes `system32` corresponds to the 64bit and `syswow64` to 32bit files.

Create a `<custom_folder>` somewhere which will contain the appropriate `d3d9.dll`, `d3d11.dll`, `dxgi.dll`, etc files. These can be Wine's stub DLLs copied from your prefix's system32/syswow64 folders or DXVK's DLLs, depending on the trace requirements.
After preparing the `<custom_folder>` it is time to place the apitrace DLLs into the right system folder.

With all these preparations done its time to trace! All you have to do is to set the correct DLL overrides as described in the previous section and to export the following environment variable then can run your game and get a trace file from it.

```
export APITRACE_FORCE_MODULE_PATH="/home/<path_to>/<custom_folder>"

wine /path/to/executable/program.exe
```