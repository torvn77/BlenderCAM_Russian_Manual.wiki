
Используя BlenderCAM с OpenCAMLib
OpenCAMLib является написанной Anders Wallin библиотекой с открытым исходным кодом. 
Он предлагает высокое качество ватерлинии поколения и отбрасывания резца выборки алгоритмов. 
Для отбрасывания резца алгоритмы это надежнее, чем Bullet Physics(Блендеры встроенные библиотеки обнаружения столкновений) и предлагает более высокую производительность (до 30 раз быстрее обычнго алгоритма на 24-ядерный компьютере).

Для работы BlenderCAM с библиотекой OpenCAMLib она должна быть установлена из исходников и должен быть установлен Python 2.7   

Установка из исходников для Debian GNU/Linux (возможно так же и Ubuntu):

Установка зависимостей:

    sudo aptitude install libboost-dev libomp-dev libpython-dev python-dev python-vtk6 g++ cmake

Получение последней версии из git репозитория версии OpenCAMLib совместимой с VTK6 :  

    git clone https://github.com/ksuprynowicz/opencamlib.git

Конфигурирование и компиляция:

    mkdir opencamlib/build
    cd opencamlib/build
    cmake ..
    make

Установка (По умолчанию в /usr/local):

    sudo make install

To use OpenCAMLib waterlines, select "Show experimental features" in Blender User Preferences / Addons / CAM - gcode generation tools. Then select Waterline strategy and "Use OpenCAMLib". Current version lacks dialog for waterline resolution and automatic determination of cutter length, those can be adjusted in "scripts/addons/cam/opencamlib/oclWaterline.py" file.
For "parallel" strategy and other drop cutter sampling operations select both "Use exact mode" and "Use OpenCAMLib".