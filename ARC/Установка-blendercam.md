Blendercam в гит репозитории содержит самые последние возможности и находящийся в разработке функционал.
Предполагается, что вы используете его совместно с последними версими 3D редактора Blender.
 
Самым простым способом установки BlenderCAM является помещение её в папку(директорию) 
прописанную в Blender как папака для пользовательских скриптов.
Это позволяет избегать дополнительных действий по интеграции CAM в Blender и позволяет 
приступить к использованию сразу после синхронизации с GitHub, 
а также выполнить её повторно в удобный момент времени. (Но лично я просто предпочту снести папку и закачать BlenderCaM заново)

* [Зависимости BlenderCAM](#dependencies)
* [Получение из репозитария исходных кодов BlenderCAM](#get-blendercam-source-code)
* [Настройка  пути к пользовательским сриптам Blender'a](#setup-blender-scripts-alternate-file-path)
* [Активация BlenderCAM в списке аддоно Blender'a](#enable-blendercam-add-on)
* [Обновление BlenderCAM](#updating-blendercam)

## Требуемые для работы программы и библиотеки(Dependencies)
* Python версия Shapely.

## Get Blendercam source code  
* Первым делом надо получить актуальные исходники из github  
  * Создайте директорию(папку) в которой будет размещена директория со скаченными из github исходниками  
`mkdir Git`  
  * Перейдите в эту директорию  
 `cd Git`  
  * Выполните операцию клонирования git репозитория  
 `git clone https://github.com/vilemnovak/blendercam.git`  
  * В процессе работы будет создана директория(папка) c названием состоящим из имени репозитория и текущей ветки разработки(branch)  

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