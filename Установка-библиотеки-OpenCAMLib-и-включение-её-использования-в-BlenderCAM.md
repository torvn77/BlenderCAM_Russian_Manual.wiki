OpenCAMLib является написанной Anders Wallin библиотекой с открытым исходным кодом.  
Данная библиотека позволяет получать более оптимальные пути инструмента, чем оригинальные соедства BlenderCAM.  
Она более надёжна чем встроенная в Blender библиотека обнаружения столкновений Bullet Physics и развивает более высокую производительность, до 30 раз быстрее на 24-ядерном компьютере против стандартных библиотек.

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

Для активации установленноq библиотеки активируйте чекбокс "Use OpenCAMLib" в секции "CAM optimisation"