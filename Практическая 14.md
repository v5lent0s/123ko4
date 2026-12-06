## 50 Смешанных заданий по стандартным виджетам

### Блок 1: Контейнеры, геометрия и отступы (1–10)

## 1. **Карточка баланса с неоновым свечением:** Сверстайте контейнер с градиентным фоном и размытой цветной тенью `BoxShadow(spreadRadius: 4, blurRadius: 16)`.<img width="422" height="881" alt="1" src="https://github.com/user-attachments/assets/3a9b5268-990e-4e23-9e02-29f226778b12" />

## 2. **Аватар с рамкой-вырезом:** Наложите фото пользователя в круглом контейнере поверх фоновой обложки профиля с отрицательным сдвигом.<img width="419" height="883" alt="2" src="https://github.com/user-attachments/assets/0380fd5f-dda6-40cb-81e0-0ed542919698" />

## 3. **Кнопка с фиксированным соотношением сторон:** Сделайте квадратную плитку действия с помощью виджета `AspectRatio(aspectRatio: 1.0)`.<img width="427" height="889" alt="3" src="https://github.com/user-attachments/assets/befb82fc-e64e-4740-a9b2-5e8b5a05a312" />

## 4. **Контейнер с пунктирной границей:** Сверстайте область для загрузки файлов с рамкой из штрихов через кастомную отрисовку или `DottedBorder`.<img width="418" height="883" alt="4" src="https://github.com/user-attachments/assets/ddeeb715-887d-4ec3-994c-ec2b11d44a81" />

## 5. **Адаптивный отступ под нижнюю панель:** Настройте отступ контента снизу через `MediaQuery.paddingOf(context).bottom` для телефонов без физических кнопок.<img width="425" height="884" alt="5" src="https://github.com/user-attachments/assets/f262fcd2-6bbe-4c29-80d5-af61871a68ea" />

## 6. **Ограничитель максимальной ширины:** Ограничьте ширину карточки на планшете до 400px с помощью виджета `ConstrainedBox(constraints: BoxConstraints(maxWidth: 400))`.<img width="427" height="884" alt="6" src="https://github.com/user-attachments/assets/f7684a8e-fcb1-4d2d-94dc-8f558ba08195" />

## 7. **Индикатор онлайн-статуса в Stack:** Разместите зеленый кружок строго в правом нижнем углу аватара 64x64.<img width="428" height="889" alt="7" src="https://github.com/user-attachments/assets/b85a7522-1a09-497a-a2d1-625799657233" />

## 8. **Центрирование с выталкиванием:** Разместите заголовок строго по центру экрана, а версию приложения прижмите к нижнему краю через `Column` и `Spacer`.<img width="437" height="892" alt="8" src="https://github.com/user-attachments/assets/d35ca8c5-9322-4296-8753-c1fb2cfae9c9" />

## 9. **Карточка тарифа с ярлыком "Хит":** Разместите ярлык акции, повернутый под углом 45 градусов, в углу карточки через `Transform.rotate` и `Positioned`.<img width="430" height="891" alt="9" src="https://github.com/user-attachments/assets/b4d5cae3-dbac-4763-99b1-b9b6c429e765" />

## 10. **Контейнер с фильтром размытия стекла (Glassmorphism):** Создайте эффект матового стекла с помощью `BackdropFilter(filter: ImageFilter.blur(sigmaX: 10, sigmaY: 10))`.<img width="435" height="887" alt="10" src="https://github.com/user-attachments/assets/19175a12-c719-48e0-b76b-be3416315d68" />


### Блок 2: Сложные строки, колонки и автоперенос (11–20)

## 11. **Чат-сообщение переменной ширины:** Облачко сообщения мессенджера расширяется под длину текста, но не превышает 75% ширины экрана (`ConstrainedBox`).<img width="425" height="885" alt="11" src="https://github.com/user-attachments/assets/8caff444-99fb-44af-9a05-059674ba984e" />

## 12. **Строка статуса рейса:** Горизонтальная строка: время вылета, линия с иконкой самолета посередине (`Expanded` с `Divider`) и время прилета.<img width="429" height="893" alt="12" src="https://github.com/user-attachments/assets/0987f943-b502-47b5-926a-9e11471c5631" />

## 13. **Сетка выбора времени доставки:** Сверстайте временные слоты («10:00-12:00», «12:00-14:00», ...) в виде кликабельных чипсов через `Wrap`.<img width="426" height="886" alt="13" src="https://github.com/user-attachments/assets/24d973ef-4757-4fcc-9358-e06be6e0b4fd" />

## 14. **Информационная строка с обрезкой текста:** Название товара слева с длинным текстом (`TextOverflow.ellipsis`) и цена справа с фиксированной шириной.<img width="423" height="882" alt="14" src="https://github.com/user-attachments/assets/2c370174-3dcf-41be-b3ed-ef37db95ae0b" />

## 15. **Карточка отзыва со звездами и датой:** В первой строке имя и дата по краям, во второй строке рейтинг звездами, в третьей — текст комментария.<img width="427" height="885" alt="15" src="https://github.com/user-attachments/assets/ddd49ea2-7578-4583-bad5-f8ee8b972ab0" />

## 16. **Равномерное распределение 4 кнопок:** Разместите 4 круглые иконки действий с одинаковыми промежутками через `MainAxisAlignment.spaceEvenly`.<img width="452" height="892" alt="16" src="https://github.com/user-attachments/assets/27566ac2-f6d4-4d44-81b9-99580d84d037" />

## 17. **Колонка с прижатием содержимого по левому краю:** Настройте `CrossAxisAlignment.start` для всех дочерних элементов колонки профиля.<img width="452" height="892" alt="16" src="https://github.com/user-attachments/assets/e6b272ec-a45d-4560-8306-3fd2e5ae5b01" />

## 18. **Индикатор этапов заказа (Stepper):** Сверстайте горизонтальную цепочку из трех шагов с кружками номеров и соединительными линиями между ними.<img width="424" height="885" alt="18" src="https://github.com/user-attachments/assets/5b5cbfb4-bd21-4917-9a21-5cf11eed793c" />

## 19. **Сложный бейдж скидки:** Контейнер с зачеркнутой старой ценой мелким шрифтом и новой ценой крупным жирным шрифтом в один ряд.<img width="425" height="886" alt="19" src="https://github.com/user-attachments/assets/0e39cfa2-0d42-4071-a3d1-74aaa08ef730" />

## 20. **Список характеристик автомобиля:** Сверстайте ряд параметров (пробег, год, мотор), разделенных вертикальными черточками `VerticalDivider`.<img width="427" height="888" alt="20" src="https://github.com/user-attachments/assets/868d7a22-5b01-44ba-a6d2-35be2c0ece25" />


### Блок 3: Высокопроизводительные списки и сетки (21–30)

## 21. **Каталог интернет-магазина 2х2:** Сверстайте сетку товаров через `GridView.builder` с `SliverGridDelegateWithFixedCrossAxisCount`.<img width="425" height="890" alt="21" src="https://github.com/user-attachments/assets/8a532a13-f12f-476c-8304-3d333521c3ff" />

## 22. **Список контактов с алфавитными заголовками:** Реализуйте список диалогов с тонкими разделителями между именами через `ListView.separated`.<img width="428" height="884" alt="22" src="https://github.com/user-attachments/assets/c30afbb7-c8fe-4978-9840-d9efa730532b" />

## 23. **Горизонтальная карусель карточек:** Сделайте список акций с горизонтальной прокруткой и жесткой фиксацией высоты контейнера.<img width="429" height="890" alt="23" src="https://github.com/user-attachments/assets/9d9b6ded-c897-48c8-96a8-050d03b27415" />

## 24. **Список с удалением свайпом (Dismissible):** Сделайте удаление позиции из списка покупок с красным фоном и иконкой корзины при свайпе.<img width="432" height="888" alt="24" src="https://github.com/user-attachments/assets/6d45446c-d1e8-4dde-80c0-123d032692dc" />

## 25. **Автоматическая прокрутка к началу (ScrollToTop):** Добавьте плавающую кнопку со стрелкой вверх, плавно возвращающую список в начало через `controller.animateTo(0, ...)`.<img width="432" height="888" alt="24" src="https://github.com/user-attachments/assets/e6e8f1f6-eacd-4625-bd14-9c6a16fd5413" />

## 26. **Список с индикатором обновления (RefreshIndicator):** Оберните `ListView` в виджет обновления свайпом сверху вниз с вызовом асинхронного обновления.<img width="443" height="891" alt="26" src="https://github.com/user-attachments/assets/6b74b615-7fb1-45b5-851a-57f27beedfc4" />

## 27. **Сетка адаптивной ширины (MaxCrossAxisExtent):** Настройте сетку, которая сама увеличивает число колонок с 2 до 4 при повороте смартфона в альбомную ориентацию.<img width="447" height="887" alt="27" src="https://github.com/user-attachments/assets/315d590b-3552-4e7f-8aa7-579926fb8e90" />

## 28. **Плитка настройки с раскрытием (ExpansionTile):** Сделайте раскрывающийся список ответов на частые вопросы (FAQ).<img width="430" height="890" alt="28" src="https://github.com/user-attachments/assets/b469b8d9-a6b5-4dd3-8b24-3cdc989313dd" />

## 29. **Список чатов со значком непрочитанных сообщений:** Сверстайте элемент `ListTile` с аватаром, жирным текстом последнего сообщения и зеленым бейджем справа.<img width="430" height="889" alt="29" src="https://github.com/user-attachments/assets/2ed0bcad-6274-41c8-b2da-bde8af1e0362" />

## 30. **Шапка со сжатием при скролле (SliverAppBar):** Создайте экран с фото профиля, плавно уменьшающимся при прокрутке ленты.<img width="437" height="892" alt="30" src="https://github.com/user-attachments/assets/7ae62930-56ff-4942-bb4d-39c437156b42" />


### Блок 4: Интерактивность, жесты и кнопки (31–40)

## 31. **Анимированная кнопка с индикатором прогресса:** Сделайте кнопку оплаты, которая при клике блокируется и показывает внутри круговой `CircularProgressIndicator`.<img width="427" height="885" alt="31" src="https://github.com/user-attachments/assets/f986e5b5-d09f-47fb-88bc-7ab9384825dc" />

## 32. **Интерактивный масштаб изображения (Pinch-to-Zoom):** Реализуйте просмотр фотографии с возможностью масштабирования двумя пальцами через `InteractiveViewer`.<img width="426" height="886" alt="32" src="https://github.com/user-attachments/assets/bd881c3e-bebe-4e11-84c5-a585c52e8160" />


## 33. **Кнопка-переключатель режимов (SegmentedButton):** Сверстайте выбор тарифа («День», «Месяц», «Год») через виджет `SegmentedButton`.<img width="429" height="890" alt="33" src="https://github.com/user-attachments/assets/6f64ac75-6c54-4b1a-aef8-bcfbfa743a51" />

## 34. **Перетаскивание элемента в корзину (Draggable):** Реализуйте перетаскивание карточки товара в нижнюю панель с помощью `Draggable` и `DragTarget`.<img width="433" height="890" alt="34" src="https://github.com/user-attachments/assets/5b0dad08-575f-42ec-bd2b-3f3ecf669f42" />

## 35. **Карточка со звуковым откликом при клике:** Добавьте вибрационный отклик смартфона (`HapticFeedback.lightImpact()`) при нажатии на карточку через `InkWell`.<img width="431" height="890" alt="35" src="https://github.com/user-attachments/assets/333ba8e8-9cdd-42eb-b42a-239355d16840" />

## 36. **Счетчик лайков с длительным удержанием:** По тапу прибавляется 1 лайк, по длительному удержанию (`onLongPress`) — сразу 10 лайков.<img width="434" height="886" alt="36" src="https://github.com/user-attachments/assets/64d7edc6-1f1a-41c2-93d9-1fa6db1019e3" />


## 37. **Кнопка подтверждения свайпом (Slide to Pay):** Сделайте слайдер разблокировки платежа с перетаскиванием ползунка слева направо.<img width="436" height="887" alt="37" src="https://github.com/user-attachments/assets/874fe775-b508-4dff-a363-979707a8b6d5" />

## 38. **Перехватчик кликов на фоне модального окна:** Создайте полупрозрачный слой `ModalBarrier`, блокирующий нажатия на контент под диалогом.<img width="428" height="885" alt="38" src="https://github.com/user-attachments/assets/3ff96b00-fda4-4463-a612-e1b2a81d3883" />

## 39. **Кнопка с таймером блокировки повторных нажатий:** Реализуйте отключение кнопки на 2 секунды после каждого клика для защиты от спама.<img width="429" height="887" alt="39" src="https://github.com/user-attachments/assets/c57d3647-ac34-4478-a6db-acda90d41f33" />

## 40. **Жест смахивания экрана назад:** Настройте обработку горизонтального свайпа от левого края экрана для закрытия текущей страницы.<img width="437" height="889" alt="40" src="https://github.com/user-attachments/assets/27358f72-0fe7-4319-ad5f-e269169a7dc4" />


### Блок 5: Формы, валидация и комплексные экраны (41–50)

## 41. **Экран регистрации с комплексной валидацией:** Сверстайте форму: ФИО, телефон, пароль, подтверждение пароля и галочка согласия с офертой.<img width="429" height="886" alt="41" src="https://github.com/user-attachments/assets/d117c28a-52f0-4a54-a8b3-dc952c5086aa" />

## 42. **Кастомный радио-баттон выбора способа оплаты:** Сверстайте список плиток с выбором карты, СБП или наличных через `RadioListTile`.<img width="430" height="884" alt="42" src="https://github.com/user-attachments/assets/68d383ce-4d46-4761-9354-f202b72833f7" />

## 43. **Поле ввода пин-кода из 4 квадратов:** Сверстайте 4 раздельных поля `TextFormField` с автоматической сменой фокуса через `FocusNode.requestFocus()`.<img width="439" height="885" alt="43" src="https://github.com/user-attachments/assets/aac681f4-e534-4f86-ae9f-5c1bd39b5b36" />

## 44. **Форма отзыва с динамическим рейтингом:** Поле многострочного текста `maxLines: 5`, селектор из 5 звезд и кнопка прикрепления фото.<img width="439" height="885" alt="43" src="https://github.com/user-attachments/assets/bf1a5172-7516-45ac-93c8-580a5d4d8086" />

## 45. **Поле поиска с кнопкой очистки:** Настройте `TextField` с иконкой крестика в конце, которая появляется только при наличии введенного текста и очищает поле по клику.<img width="439" height="881" alt="45" src="https://github.com/user-attachments/assets/3f7e4d2b-9108-4d3f-8bdc-aeda5649ed7c" />

## 46. **Калькулятор кредита с ползунком:** Сверстайте ползунок выбора суммы кредита `Slider` с шагом в 10 000 руб. и текстовое поле срока выплат.<img width="429" height="890" alt="46" src="https://github.com/user-attachments/assets/8bff1c43-60c1-44f3-bd36-58226d90dfb2" />

## 47. **Выбор даты через ShowDatePicker:** Сделайте нередактируемое поле ввода, при клике на которое открывается системный календарь выбора даты рождения.<img width="435" height="888" alt="47" src="https://github.com/user-attachments/assets/8f534542-9b94-42e5-bdcf-f301db8401a3" />

## 48. **Экран оформления заказа с проверкой:** Блокируйте кнопку «Оформить заказ» до тех пор, пока не заполнены адрес, время доставки и способ оплаты.<img width="435" height="889" alt="48" src="https://github.com/user-attachments/assets/80a63c4f-e55a-45d5-b064-35fb1c3a0d3c" />

## 49. **Форма обратной связи с выпадающим списком:** Сверстайте форму с селектором категории проблемы, полем email и переключателем «Срочный вопрос».<img width="451" height="894" alt="49" src="https://github.com/user-attachments/assets/ba366334-ef1d-4912-8406-be0f87213ef9" />

## 50. **Итоговый комплексный экран корзины маркетплейса (Production Screen):**
    - `ListView.builder` с товарами: мини-фотография, название, счетчик количества `[-] 1 [+]`, кнопка удаления свайпом.
    - Блок промокода: поле ввода и кнопка «Применить» в один ряд (`Row` с `Expanded`).
    - Карточка детализации счета: сумма товаров, скидка, доставка, итоговая сумма.
    - Фиксированный нижний бар с кнопкой «Перейти к оплате» на всю ширину.
<img width="433" height="882" alt="50" src="https://github.com/user-attachments/assets/439c3207-2271-4612-9b6f-fb6e1a8ce2cf" />

---
