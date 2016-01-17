Using Blendercam from github is a great way to try out the newest features and fixes.  The latest build (dailybuild) of Blender can be used with the latest Master branch of Blendercam and then you can live on the bleeding edge.

The easiest way to install is not to install but tell Blender where to find the add-on.  This way you don't have to worry about copying/moving files around.  You can keep Blendercam source files separate from Blender if using source control ie git for developement and still easily test your changes in Blender.

* [Зависимости BlenderCAM](#dependencies)
* [Получение из репозитария исходных кодов BlenderCAM](#get-blendercam-source-code)
* [Настройка  пути к пользовательским сриптам Blender'a](#setup-blender-scripts-alternate-file-path)
* [Активация BlenderCAM в списке аддоно Blender'a](#enable-blendercam-add-on)
* [Обновление BlenderCAM](#updating-blendercam)

## Dependencies
* Blendercam requires Shapely to be installed to the site packages of Blender Python.

## Get Blendercam source code
* The first step is to get the source code from the github repository.
  * Make a parent directory where blendercam from github will reside
  * Assuming that Git is installed on your machine, at the command prompt change into the directory where blendercam will be and then type:

  * `git clone https://github.com/vilemnovak/blendercam.git`

  * ![git clone](https://cloud.githubusercontent.com/assets/648108/12068782/8942a84a-afeb-11e5-86c4-31a60475fd27.png)

  * git will make a subdirectory called blendercam in the current directory and then download the most recent version of blendercam on github.

## Setup Blender scripts alternate file path
* The second step is to tell blender to also search an alternate path for add-ons.  When blender starts up it will search its own paths for add-ons and will also search the alternate path that you add.  This way an external source add-on can be used in Blender.
![user file preferences](https://cloud.githubusercontent.com/assets/648108/12068198/e83ba6a6-afde-11e5-8b30-861efd71c700.png)
  * **1** - select **User Preferences** panel
  * **2** - select **File** tab
  * **3** - select the file button on the **Scripts** input field and select the path to your *blendercam/scripts* directory
  * **4** - select **Save User Settings**
  * **5** - restart Blender

## Enable Blendercam add-on
* The third step is to enable the Blendercam add-on.
![enable addon](https://cloud.githubusercontent.com/assets/648108/12068363/350bbc2a-afe2-11e5-94c6-b9a26ae60d10.png)
  * **1** - select **User Preference** panel
  * **2** - select **Add-ons** tab
  * **3** - select **Scene** category
  * **4** - enable the CAM addon by left click on the check box. Note: for daily builds of Blender after 11 Jan 2016 the checkbox is on the left side.
  * **4a** - the file path should match your Blendercam git path
  * **5** - Optional: you can enable the experimental features
  * **6** - select **Save User Settings**

* Now when ever blender is started, the external source blendercam add-on will be enabled.

## Updating Blendercam
* Every once in a while, maybe even daily, you will want to update your copy of Blendercam to match what is on Github.
  * at the command line change to the directory of blendercam
  * tell git to pull all the latest changes from Github and update your copy

  `git pull`

After git finishes updating blendercam you can run blender.  If blender was already running then restart it ie close blender and then start it.


___