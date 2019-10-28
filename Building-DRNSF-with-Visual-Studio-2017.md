This guide is intended to outline the most direct and straightforward
process for setting up a Visual Studio 2017 solution for compiling or
developing DRNSF.

 1. Install _Visual Studio_
 2. Install _Python 3_
 3. Install _CMake_
 4. Obtain the _DRNSF_ source code
 5. Configure the build system

## Step 1: Install Visual Studio ##
<https://www.visualstudio.com/>

VS 2017 comes in various "editions" offered at various price points.
You should be able to obtain the Community edition free-of-charge from
the above link.

Visual Studio 2017 itself requires Microsoft .NET Framework 4.6. You
may already have this installed. If not, you may find it at
<https://www.microsoft.com/en-us/download/details.aspx?id=48137>.

__Important:__ When you install VS 2017, be sure to enable __Desktop
development with C++__ on the "Workloads" tab. If you did not do this,
you can enable it later from the "Get Tools and Features..." option in
the "Tools" menu from within Visual Studio.

## Step 2: Install Python 3 ##
<https://www.python.org/downloads/>

 * x86 32-bit Python 3.8.0: <https://www.python.org/ftp/python/3.8.0/python-3.8.0.exe>
 * x86 64-bit Python 3.8.0: <https://www.python.org/ftp/python/3.8.0/python-3.8.0-amd64.exe>

There are two major versions of Python offered from the main download
page on the Python website: 2.x.x and 3.x.x.

DRNSF requires Python 3. You can download an installer from the above
link.

## Step 3: Install CMake ##
<https://cmake.org/download/>

 * x86 32-bit CMake 3.15.4: <https://github.com/Kitware/CMake/releases/download/v3.15.4/cmake-3.15.4-win32-x86.msi>
 * x86 64-bit CMake 3.15.4: <https://github.com/Kitware/CMake/releases/download/v3.15.4/cmake-3.15.4-win64-x64.msi>

You can download an installer from the above link. DRNSF requires
version 3.12 or later.

## Step 4: Obtain the DRNSF source code ##
There are two primary methods for retrieving the DRNSF source code.

 * (A.) as a ZIP Archive
 * (B.) via Git

If you intend to actively develop and contribute to DRNSF, you will
likely prefer to use Git as this will help you track your changes with
respect to eachother as well as the main DRNSF development repository.

### Method 4A: Download as a ZIP archive ###
At any time, you can obtain the absolute latest in-development version
in ZIP form from this link:
<https://github.com/cbhacks/drnsf/archive/master.zip>

Alternatively, you may wish to download a specific release of DRNSF
(e.g. v1.0.0, v2.3.0, etc). You can find a list of these releases here:
<https://github.com/cbhacks/drnsf/releases>

__At the time of writing, there are no release versions yet.__

Unzip the downloaded source code into a folder of your choice. We will
call this folder the "source folder". If you intend to develop with
DRNSF long-term, ensure this folder is in a semi-permanent location as
you will need to repeat some parts of step 5 "Configure the build
system" each time you move it.

### Method 4B: Download via Git ###
__TBD__

## Step 5: Configure build system ##
You should now create an empty "build folder" somewhere on your system.
It may have any name but must not be inside your source folder unless
it is named _build_ or is inside a folder named _build_. The build
folder will contain your Visual Studio project files, compiled EXE
files, personal VS preferences, etc. Your build folder will be linked
to the source folder from step 4 using the CMake application.

After creating your empty build folder, run "CMake (cmake-gui)". This
should be inside a folder named "CMake" in the start menu. You should
see a window similar to the one below:

![Basic empty cmake-gui window](img/cmake_gui_blank.png)

Next to "Where to build the binaries:", click "Browse Build..." and
choose your build folder.

Next to "Where is the source code:", click "Browse Source..." and
choose your source folder (from step 4).

![Build folder with cmake-gui](img/cmake_gui_bindir.png)
![Source folder with cmake-gui](img/cmake_gui_srcdir.png)

Click "Configure". You will be asked to specify a generator for your
project. You have the following options:

 * _Visual Studio 15 2017_ - This will create a 32-bit version of
 DRNSF.
 * _Visual Studio 15 2017 Win64_ - This will create a 64-bit version
 of DRNSF.

Click "Finish". You should receive an error message as shown in the
image below:

![PkgConfig error message in cmake-gui](img/cmake_gui_dep_error.png)

Check the box next to `AUTOMATIC_DEPS` and click "Configure" again.
This time you should _not_ receive an error message.

If you wish to set any custom build options for DRNSF (described in
`docs/build_options.md`) you should do so now. However, the default
settings are intended to meet typical user expectations.

Click "Generate". You should _not_ receive an error message.

Your VS solution should now be ready.

## Final steps ##
You can open the DRNSF VS solution from the "Open Project" button in
CMake or by opening it directly from the build folder (`DRNSF.sln`).

### Moving build or source folders ###
If you move the build or source folders at any point in the future,
you will need to re-generate the project files in CMake. Select both
folders in CMake and click "Generate".

### Changing build options ###
You can change any of your build options by selecting the build folder
again in CMake. Click "Generate" again after changing any settings.

### Deploying DRNSF ###
__TBD__
