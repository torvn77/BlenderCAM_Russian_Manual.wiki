
Используя BlenderCAM с OpenCAMLib
OpenCAMLib является написанной Anders Wallin библиотекой с открытым исходным кодом. 
Он предлагает высокое качество ватерлинии поколения и отбрасывания резца выборки алгоритмов. 
Для отбрасывания резца алгоритмы это надежнее, чем Bullet Physics(Блендеры встроенные библиотеки обнаружения столкновений) и предлагает более высокую производительность (до 30 раз быстрее обычнго алгоритма на 24-ядерный компьютере).

Для работы BlenderCAM с библиотекой OpenCAMLib она должна быть установлена из исходников и должен быть установлен Python 2.7   

Building from source on Debian GNU/Linux (probably also Ubuntu):

Install dependecies:

    sudo aptitude install libboost-dev libomp-dev libpython-dev python-dev python-vtk6 g++ cmake

Get newest OpenCAMLib from repository(this version is patched for VTK6 compatibility):

    git clone https://github.com/ksuprynowicz/opencamlib.git

Configure and compile:

    mkdir opencamlib/build
    cd opencamlib/build
    cmake ..
    make

Install (by default in /usr/local):

    sudo make install

To use OpenCAMLib waterlines, select "Show experimental features" in Blender User Preferences / Addons / CAM - gcode generation tools. Then select Waterline strategy and "Use OpenCAMLib". Current version lacks dialog for waterline resolution and automatic determination of cutter length, those can be adjusted in "scripts/addons/cam/opencamlib/oclWaterline.py" file.
For "parallel" strategy and other drop cutter sampling operations select both "Use exact mode" and "Use OpenCAMLib".