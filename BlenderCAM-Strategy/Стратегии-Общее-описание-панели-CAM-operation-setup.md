![CAM-operation-setup.png](BlenderCAM-Strategy/CAM-operation-setup.png)
* **Number of axis**  число используемых в стратегии осей
* **Strategy**  
Выпадающий спиок для выбора реализуемой в операции стратегии.  
**Внимание!** Стратегии, в названии которых присутствует слово **EXPERIMENTAL!!** находятся в разработке и могут генерировать не корректный код, выполнение которого может приводить к **аварийным** ситуациям и **поломке** станка.  
Ни в коем случае не используйте их в повседневной работе!
    * [Стратегия "Circles"](Стратегия-Circles)
    * [Стратегия "Block"](Стратегия-Block)  
    * [Стратегия "Carve"](Стратегия-Carve)  
    * [Стратегия "Crazy path"](Стратегия-Crazy-path)  
    * [Стратегия "Cross"](Стратегия-Cross)  
    * [Стратегия "Curve to path"](Стратегия-Curve-to-Patch)  
    * [Стратегия "Drill"](Стратегия-Drill)  
    * [Стратегия "Outline fill"](Стратегия-Outline-fill)  
    * [Стратегия "Parallel"](Стратегия-Parallel)  
    * [Стратегия "Pocket"](Стратегия-Pocket)  
    * [Стратегия "Profile(Cutout)"](Стратегия-Profile(Coutout))  
    * [Стратегия "Pencil"](Стратегия-Pencil)  
    * [Стратегия "Projected curve"](Стратегия-Projected-curve)  
    * [Стратегия "Spiral"](Стратегия-Spiral)  
    * [Стратегия "Medial axis"](Стратегия-Medial-axis)  
    * [Стратегия "Waterline"](Стратегия-Waterline)  

### Параметры общие для различных стратегий
  * **distance between toolpaths**  - Шаг фрезерования или растояние между соседними траекториями(toolpath).  
  * **distance along toolpaths**  - Минимальная длинна сегмента траектории. 
не делайте этот параметр слишком маленьким, так как его уменьшение приводит к росту времени вычеслений и потребления памяти, вплоть до "краха" blender'a.
  * **angle of paths** - Угол меду траеториями созданными стратегиями "**parallel**" и "**cross**" и осью X в проекции на плоскость XY.  
Обратите внимание на то, что поворот на 90 градусов приведёт к такому же результату, как и замена осей X и Y местами.  
  * **Inverse milling** - used if you want to mill a form directly from positive of the object.  
Does not work in exact mode. only works for 3 axis strategies.  
  * **Skin** - припуск материала для финишной обработки(конкретно в этой операции или вообще?).  
  * **Use Array** - Позволяет один и тот же элемент "размножить" на один лист и сгенерировать код сразу для изготовления нескольких деталей за один раз.
Детали размещаются в виде таблицы с указанным в параметрах числом строк и столбцов.
    * **X count** Число столбцов
    * **Y count** Число строк
    * **X distance** расстояние между центрами деталей по X
    * **Y distance** расстояние между центрами деталей по X

### Этот параметр был в мануальнике, но его в самом Blendercam он мне не попадался, что с ним делать пока не знаю.
Этой опции ни в одной стратегии нет: **parallel step back** - this function is only for finishing pass, where you still have to cut some substantial amount of material,  
and want also to save the cutter. If you set up to climb movement, it goes with climb into material,  
then goes in the other direction one step back - this uses the back movement of the machine for finishing the surface.  
Note that this also means the cutting into material will happen with a rate which is 2x of distance between toolpaths If  
you don't know what this all means, don't use this function.



