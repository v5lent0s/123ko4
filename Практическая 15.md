# practice-15
## 50 Смешанных заданий по работе с ключами



### Блок 1: Диагностика и устранение багов со стейтом (1–10)

## 1. **Список чекбоксов покупок:** Исправьте ошибку залипания галочек при удалении выполненных покупок из середины списка через `ValueKey(item.id)`.<img width="911" height="332" alt="image" src="https://github.com/user-attachments/assets/4772605e-4783-4460-85df-bfe41da8c473" />

## 2. **Сортируемые таймеры:** Сделайте 3 независимых секундомера в колонке, добавьте кнопку сортировки по времени и сохраните привязку таймеров к своим карточкам.<img width="920" height="441" alt="image" src="https://github.com/user-attachments/assets/c732448e-c201-45d9-a39e-a628d8f94019" />

## 3. **Поля ввода с масками телефонов:** Устраните перенос введенного текста на соседние поля при динамическом удалении строк из формы контактов.<img width="921" height="397" alt="image" src="https://github.com/user-attachments/assets/20bc4f56-773a-44ea-9e2b-754befad9879" />

## 4. **Рейтинг карточек со звездами:** Сделайте список товаров со звездочным рейтингом внутри `StatefulWidget`, исключив сдвиг звезд при фильтрации каталога.<img width="926" height="615" alt="image" src="https://github.com/user-attachments/assets/4aa9be04-bda1-491b-913c-d353c13cc645" />

## 5. **Список раскрывающихся аккордеонов:** Обеспечьте сохранение состояния «Раскрыт/Свернут» за конкретной статьей базы знаний при поиске.<img width="925" height="478" alt="image" src="https://github.com/user-attachments/assets/d16a960a-374b-4746-99ba-f4b450e23b45" />

## 6. **Цветные карточки с анимацией:** Сверстайте список из 4 анимированных цветных блоков, продемонстрировав корректный обмен позициями через `ValueKey`.<img width="914" height="437" alt="image" src="https://github.com/user-attachments/assets/0c3d87c3-964e-4e03-b908-f0b2d70da30a" />

## 7. **Индикатор ввода символов:** Устраните баг сброса счетчика оставшихся символов при динамическом добавлении нового поля ввода в форму.<img width="918" height="485" alt="image" src="https://github.com/user-attachments/assets/cece4c17-67b4-40e8-aa0c-c6367134be21" />

## 8. **Радио-группа с кастомным выбором:** Исправьте сброс выбранного способа доставки при смене адреса в корзине.<img width="932" height="570" alt="image" src="https://github.com/user-attachments/assets/554cfdf0-c12d-43ea-9c51-c4c86b3b7936" />

## 9. **Плеер аудио-семплов:** Устраните перескакивание прогресс-бара трека на чужую песню при удалении верхнего аудиофайла.<img width="928" height="485" alt="image" src="https://github.com/user-attachments/assets/fc0d9ba0-6dc7-4575-adf8-dd395eae4ea2" />

## 10. **Кастомный переключатель Switch:** Сделайте переключатели push-уведомлений в настройках стабильными при переключении системного языка.<img width="922" height="382" alt="image" src="https://github.com/user-attachments/assets/505fef44-c37c-4bb7-8eb8-677ed4f2380b" />


### Блок 2: Динамические списки и ReorderableListView (11–20)

## 11. **Перетаскивание треков в плейлисте:** Реализуйте экран воспроизведения, где пользователь может менять порядок песен через `ReorderableListView` с `ValueKey`.<img width="921" height="861" alt="image" src="https://github.com/user-attachments/assets/71fd9d26-cd68-4d70-b489-6a32b9050cc0" />

## 12. **Канбан-доска (Перемещение между колонками):** Сделайте перетаскивание задач между колонками «В работе» и «Готово» без потери данных карточки.<img width="914" height="467" alt="image" src="https://github.com/user-attachments/assets/2e08762d-2bb0-4e9c-88ac-f8a51d30d52b" />

## 13. **Список с удалением свайпом (Dismissible):** Настройте удаление писем из почтового ящика через `Dismissible` с обязательной привязкой `Key`.<img width="922" height="785" alt="image" src="https://github.com/user-attachments/assets/f52f71d9-8fa9-441d-9f5c-2d39cfb4ed7b" />

## 14. **Пакетное удаление выбранных строк:** Реализуйте удаление сразу 5 выделенных галочками позиций из каталога без смещения оставшихся чекбоксов.<img width="919" height="880" alt="image" src="https://github.com/user-attachments/assets/31888a0f-51df-4b44-8b5e-898417c01ddd" />

## 15. **Двумерная сетка с перестановкой плиток:** Сверстайте дашборд виджетов главного экрана с возможностью изменения расположения плиток.<img width="917" height="804" alt="image" src="https://github.com/user-attachments/assets/2ab51f74-ef6f-4789-b804-fa034b69f6ff" />

## 16. **Сортировка каталога по 3 критериям:** Реализуйте переключение сортировки списка товаров (по цене, по рейтингу, по новизне) с гарантией сохранения локального состояния избранного.<img width="924" height="591" alt="image" src="https://github.com/user-attachments/assets/f7240ae5-cce4-4f2b-a081-ebbd96fd2751" />

## 17. **Анимированное добавление строки в начало:** Добавьте новый элемент на нулевой индекс списка без визуальных скачков старых элементов.<img width="929" height="600" alt="image" src="https://github.com/user-attachments/assets/ed53f01d-3dd0-4fb7-aa36-4282993b6293" />

## 18. **Многоуровневый древовидный список:** Сверстайте иерархический каталог категорий с поддержкой сворачивания папок через `ObjectKey`.    <img width="916" height="670" alt="image" src="https://github.com/user-attachments/assets/93e47684-2b20-4d87-9983-1529534f54b4" />

## 19. **Карусель промо-баннеров с автопрокруткой:** Сохраните текущий индекс выбранного слайда при обновлении данных с сервера.<img width="925" height="577" alt="image" src="https://github.com/user-attachments/assets/a26b3822-0121-4fb7-84a2-2a7ba2d1302f" />

## 20. **Список сообщений чата с пагинацией:** Подгружайте историю сообщений вверх без сброса выделения текста и фокуса клавиатуры.<img width="917" height="621" alt="image" src="https://github.com/user-attachments/assets/b2d55cba-1cb4-4af4-b0c3-d21e64fc0f70" />


### Блок 3: GlobalKey, формы и вычисление геометрии (21–30)

## 21. **Интерактивный туториал (Spotlight Onboarding):** Найдите абсолютные экранные координаты кнопки «Добавить в корзину» и подсветите её затемняющим оверлеем.<img width="923" height="799" alt="image" src="https://github.com/user-attachments/assets/5ac73b82-5804-4a42-9fe5-bc4ae4c46cf9" />

## 22. **Валидация многостраничной анкеты:** Свяжите три независимых шага анкеты с единым `GlobalKey<FormState>` для сквозной валидации перед отправкой.<img width="931" height="719" alt="image" src="https://github.com/user-attachments/assets/b13e6130-8549-4912-bbb5-053a0526780c" />

## 23. **Программная прокрутка к полю с ошибкой:** При неудачной валидации формы автоматически вычислите координаты первого невалидного поля и выполните `Scrollable.ensureVisible()`.<img width="913" height="830" alt="image" src="https://github.com/user-attachments/assets/f7c8606c-3064-4082-b229-197a5cf4f230" />

## 24. **Контекстное меню над элементом по тапу:** Определите позицию карточки на экране и откройте кастомное меню `showMenu` точно под ней.<img width="923" height="528" alt="image" src="https://github.com/user-attachments/assets/d7048a05-8507-4d73-bb6b-ff31253de226" />

## 25. **Экспорт визитки в графический файл:** Оберните визитную карточку в `RepaintBoundary` с `GlobalKey` и сохраните её в файл PNG.<img width="918" height="527" alt="image" src="https://github.com/user-attachments/assets/0c74bfdd-7d97-4380-b297-f1ce2a92cb3d" />

## 26. **Программное открытие бокового меню (ScaffoldState):** Создайте `GlobalKey<ScaffoldState>()` и откройте `Drawer` из внешнего сервиса.<img width="920" height="849" alt="image" src="https://github.com/user-attachments/assets/d035dfc7-cac3-4b06-832d-93dddbf2360e" />

## 27. **Анимация перелета товара в корзину (Fly Animation):** Вычислите начальные координаты товара и конечные координаты иконки корзины в `AppBar` через два `GlobalKey`.<img width="926" height="709" alt="image" src="https://github.com/user-attachments/assets/881c9657-6ef9-4460-b605-aada84e8135f" />

## 28. **Доступ к контроллеру видеоплеера:** Получите доступ к внутреннему стейту плеера через `GlobalKey<_VideoPlayerState>()` для принудительной паузы.<img width="921" height="819" alt="image" src="https://github.com/user-attachments/assets/9963df1d-be0e-4b43-960f-a82825279794" />

## 29. **Динамический тултип с указателем:** Нарисуйте треугольный указатель подсказки, направленный строго в центр целевой кнопки.<img width="902" height="847" alt="image" src="https://github.com/user-attachments/assets/6e3c7b1f-b43c-4369-969f-f51c055d646a" />

## 30. **Замер реальной высоты контента:** Определите фактическую высоту отрендеренного виджета отзыва до его отображения на экране.<img width="910" height="510" alt="image" src="https://github.com/user-attachments/assets/470d4d8c-02b6-429b-be53-0ce4df3fd6aa" />


### Блок 4: Reparenting, анимации и сложные структуры (31–40)

## 31. **Плавающее видео «Картинка в картинке» (PiP):** Переместите виджет видеоплеера из центра страницы в правый нижний угол при скролле без прерывания звука через `GlobalKey`.<img width="905" height="836" alt="image" src="https://github.com/user-attachments/assets/6664638b-ee2a-4a19-87f1-f1b99907c9ce" />

## 32. **Смена ориентации с перестройкой дерева:** Переместите блок фильтров из боковой панели планшета в нижнюю шторку смартфона с сохранением выбранных чекбоксов.<img width="908" height="854" alt="image" src="https://github.com/user-attachments/assets/c63954a4-1e62-41db-b437-903edba96253" />

## 33. **Анимация героя (Hero Animation) с кастомным ключом:** Настройте бесшовный перелет обложки книги из каталога на детальный экран.<img width="916" height="855" alt="image" src="https://github.com/user-attachments/assets/c8037ad8-4f49-476c-a940-811ccd04ad0a" />

## 34. **Переключение между режимами таблицы и списка:** Измените отображение каталога с `ListView` на `GridView` без перезагрузки изображений из сети.<img width="906" height="675" alt="image" src="https://github.com/user-attachments/assets/4a9c7b04-bc55-4568-8c52-c69fa9b398e0" />

## 35. **Сброс формы по таймауту:** При неактивности пользователя более 2 минут сбросьте состояние калькулятора кредита через подмену `UniqueKey`.<img width="929" height="658" alt="image" src="https://github.com/user-attachments/assets/79646c90-3621-4fa9-a3ba-20b68d09952a" />

## 36. **Перемещение текстового редактора:** Переместите активное поле ввода текста из ленты комментариев в закрепленный футер без закрытия экранной клавиатуры.<img width="916" height="815" alt="image" src="https://github.com/user-attachments/assets/bc2aefbc-b820-428b-8dd5-88e46b79f5f1" />

## 37. **Интерактивная игра «Пятнашки»:** Сверстайте поле 4х4 с перемещением костяшек через `ValueKey` с проверкой условия победы.<img width="891" height="778" alt="image" src="https://github.com/user-attachments/assets/176306da-30d8-4bb0-988c-5aee41758a03" />

## 38. **Перезапуск Lottie-анимации салюта:** Перезапустите векторную анимацию победы кликом по экрану через `key = UniqueKey()`.<img width="910" height="807" alt="image" src="https://github.com/user-attachments/assets/d16b6037-d597-4374-9693-3b8965fcc99b" />

## 39. **Кастомный слайдер сравнения двух экранов:** Реализуйте шторку разделения двух интерактивных виджетов с сохранением их внутреннего стейта.<img width="938" height="866" alt="image" src="https://github.com/user-attachments/assets/c707d907-88bb-4548-9907-df54b17a07ae" />

## 40. **Перенос виджета между вкладками таббара:** Переместите черновик письма из первой вкладки во вторую без потери введенного текста.<img width="906" height="704" alt="image" src="https://github.com/user-attachments/assets/2ebf36e8-0926-41c5-a2ba-6eec1dffb036" />


### Блок 5: PageStorageKey, кэширование скролла и архитектура (41–50)

## 41. **Сохранение скролла в 4 вкладках BottomNavigationBar:** Обеспечьте независимое сохранение положения лент «Главная», «Поиск», «Уведомления» и «Профиль» через `PageStorageKey`.<img width="922" height="857" alt="image" src="https://github.com/user-attachments/assets/e529852c-06a9-4856-8ed9-6a79f739aa7e" />


## 42. **Вложенные горизонтальные карусели:** Сверстайте вертикальную ленту онлайн-кинотеатра с 10 горизонтальными подборками фильмов, сохранив скролл каждой подборки.<img width="922" height="861" alt="image" src="https://github.com/user-attachments/assets/77561a70-2084-4d33-87bb-3890309f533b" />

## 43. **Очистка сохраненного скролла при логауте:** Очистите кэш `PageStorage` при выходе пользователя из учетной записи.<img width="911" height="849" alt="image" src="https://github.com/user-attachments/assets/2427215b-2540-4adc-8986-fd11b1ed09e8" />

## 44. **Сохранение раскрытых категорий каталога:** Примените `PageStorageKey` к раскрывающимся блокам `ExpansionTile`, чтобы они оставались раскрытыми при возврате на экран.<img width="887" height="834" alt="image" src="https://github.com/user-attachments/assets/fbafe9da-0754-494d-973a-e7980dfe415f" />

## 45. **Кэш введенных фильтров в модальном окне:** Сохраните выбранные параметры фильтра цен при многократном открытии диалогового окна.<img width="900" height="836" alt="image" src="https://github.com/user-attachments/assets/7b224355-bb60-4374-bc52-edd27a81b358" />

## 46. **Оптимизация производительности вложенных списков:** Замените медленные `GlobalKey` на `ValueKey` в списке из 1000 элементов и сравните время рендеринга кадра.<img width="916" height="831" alt="image" src="https://github.com/user-attachments/assets/5a6d9de9-c09a-497e-afeb-42d687acfacf" />

## 47. **Служебный KeyedSubtree для внешнего виджета:** Оберните веб-вью виджет сторонней библиотеки в `KeyedSubtree` для корректного переключения вкладок.<img width="925" height="599" alt="image" src="https://github.com/user-attachments/assets/90faa8e7-c4a1-44bd-a316-5053421074ee" />

## 48. **Динамический генератор ключей сущностей:** Разработайте утилитный класс `KeyFactory`, генерирующий типобезопасные ключи на основе составных ID сущностей.<img width="918" height="481" alt="image" src="https://github.com/user-attachments/assets/2b7b4283-6e44-49a4-bf06-0823faaa573b" />

## 49. **Тестирование виджетов с использованием Keys:** Напишите виджет-тест, находящий кнопку оформления заказа по ее уникальному ключу: `find.byKey(const ValueKey('btn_checkout'))`.<img width="923" height="615" alt="image" src="https://github.com/user-attachments/assets/d5035791-2acf-41a9-8872-c6a3dafa27ed" />

## 50. **Итоговый архитектурный модуль интерактивного конструктора дашборда:**<img width="919" height="864" alt="image" src="https://github.com/user-attachments/assets/22192b09-dc15-4646-96ff-556ffb2df5e2" />
<img width="920" height="771" alt="image" src="https://github.com/user-attachments/assets/8fe65943-14aa-40dc-a412-9c25f6bde734" />


    - Экран с динамическим добавлением, удалением и перетаскиванием аналитических карточек (`ValueKey`).
    - Каждая карточка хранит собственное интерактивное состояние (период: день/неделя/месяц).
    - Возможность развернуть любую карточку на полный экран с помощью Reparenting (`GlobalKey`) без потери графика.
    - Независимое сохранение скролла при переключении между дашбордами через `PageStorageKey`.

---
