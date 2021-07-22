### و كذلك احد الروبوتات turtelBot3في البدايه يجب ان يكون لديك احد عوالم الـ
## Gazeboو ايضا سوف نستخدم برنامج الـ
## Rivzو يجب ان يكون لديك خريطة محفوظه للمكان الذي سوف تشغل فيه برنامج الـ
## تستطيع ان تكمل باقي الخطوات Gazeboاذا وفرت الثلاث متطلبات الخريطة و الروبوت و برنامج الـ
## و قم بإدخال الاوامر التاليه termianlفي الخطوة الأولى قم بفتح الـ
## burger او waffle pi  في هذا الامر قم بوضع الروبوت الخاص بك سواء كان `$ export TURTLEBOT3_MODEL=burger`
## Gazebo في هذا السطر قمنا بتشغيل برنامج  `$ roslaunch turtlebot3_gazebo turtlebot3_world.launch`
## جديد terminal في الخطوة التاليه قم بفتح 
## و قم بادخال الاوامر التاليه
## قمنا باستدعاء الروبوت `$ export TURTLEBOT3_MODEL=burger`
## و ادخلنا في البرنامج الخريطة التي حفظناها Rviz وهنا قمنا بتشغيل برنامج  `$ roslaunch turtlebot3_navigation turtlebot3_navigation.launch map_file:=$HOME/map.yaml`
## 2D Nav Goal تجد في شريط المهام خيار Rvizفي الصفحه الرئيسية لموقع الـ
## قم بالضغط عليه و تحريك الفاره في أي تجاه و سوف يتحرك الروبوت الى المكان الذي حددته
## المرجع [TurtleBor3](https://emanual.robotis.com/docs/en/platform/turtlebot3/nav_simulation/)