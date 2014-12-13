[Home](Home) > [Setup](Setup)

Setting up Raconteur is a relatively simple process.

1. [Import Raconteur](#import)
2. [Add Ren'Py Projects](#renpy)
3. [Add Components](#components)
4. [Notes](#notes)

<a name="import" />
## Import Raconteur
There are a few different ways to include Raconteur in Unity. The first
and recommended option is to download the latest `.unitypackage` release from
the [releases](https://github.com/dpek/unity-raconteur/releases) page.

You can then import the package as you would with any other Unity package by
right clicking in the Project panel, `Import Package > Custom Package...`, and
then selecting the package you downloaded.

[[/images/import.png]]

Another option is to add the files manually yourself. You can get the files in
the repository by either making a clone or downloading a `.zip` from the [github
page](https://github.com/dpek/unity-raconteur).

The last option is to clone the repository directly into your Unity assets
folder. You may want to do this if you want to always get the latest updates.
You can also add the repository as a submodule instead to achieve the same
effect, but using submodules will not be covered in this guide. Pro Git has an
excellent [guide](http://git-scm.com/book/en/v2/Git-Tools-Submodules) that
explains submodules, if you are interested in learning more.

<a name="renpy" />
## Add Ren'Py Projects
Create a folder in Unity to store your Ren'Py projects and add any existing
Ren'Py projects you have into this folder.

[[/images/layout.png]]

For a better workflow, it is recommended that you set set the projects directory
in your Ren'Py settings to the folder containing the Ren'Py projects.

[[/images/renpy-path.png]]

Raconteur will automatically find the projects and create asset files for each
of the projects. These asset files are automatically generated and should not be
moved to a location different from its corresponding `script.rpy` file.

<a name="components" />
## Add Components
Create a new GameObject in the hierarchy and add the `RenPyDisplay` and
`RenPyViewBasic` components. In the `RenPyDisplay` component, set the `Ren Py
Script` property to the script you want to use. In the `RenPyViewBasic`
component, set the `Display` property to be the `RenPyDisplay` component we just
edited and set the `Auto Start` property to true.

[[/images/components.png]]

Now, when we press play, Raconteur should work and display the dialog in the
script.

<a name="notes" />
## Notes
* A panel with additional options can be seen by going to `Window > Raconteur`.
  This panel will let you turn on debugging for Raconteur, edit variables, and
  skip dialog.
* The `RenPyViewBasic.cs` script is responsible for displaying the script and
  for responding to input. It's not meant for actual production use and it is
  expected for you to provide your own way of displaying the script. It is there
  to provide an example of how to write such a script and how to interface with
  the `RenPyDisplay.cs` script.
* The `RenPyDisplay` and `RenPyViewBasic` components do not need to be on the
  same component
