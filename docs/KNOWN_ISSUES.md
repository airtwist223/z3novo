# Известные проблемы / Known issues

Исправления всегда входят в последнюю версию, сейчас это T2.3. **Версии T1, T1.1, T1.1r и T1.2 — ранние бета-версии с
известными ошибками: не ставьте их, берите T2.3.**

## Открытые

- **«Защита от неудачного разгона» сохраняется сразу.** Переключатель записывается в момент нажатия, поэтому в списке изменений
  его нет, а при выходе меню не предлагает ничего сохранить. В T2.3 так и должно быть: защита уже включена и начнёт работать со
  следующего запуска. В следующей версии переключатель пойдёт через обычное сохранение (F10), как остальные настройки.
- **После сброса CMOS жёлтая строка о сбросе не исчезает сама.** «Настройки BIOS сброшены на заводские (сброс CMOS)» видна при
  каждом включении, в том числе после обновления, пока вы хоть раз не сохраните настройки в меню (F10). Часы после сброса тоже
  сбиваются: поставьте дату и время.
- **Обычную планку и SO-DIMM в переходнике не ставьте в один канал.** С T2.3 память SO-DIMM работает с обычным образом, но в
  одном канале должны быть планки одного вида. На плате SO-DIMM с T2.3 ещё не проверяли.
- **Трёхпиновые вентиляторы не регулируются.** На всех четырёх разъёмах вентиляторов этой платы всегда 12 В, а обороты
  меняются только по проводу ШИМ четырёхпиновых вентиляторов. Трёхпиновый вентилятор на любом разъёме крутится на полных
  оборотах — так устроена плата, прошивка этого не изменит. Разъёмы AUX1_FAN и AUX2_FAN работают от одного выхода (FAN3)
  и настраиваются только вместе ([подробнее](LIMITS.md#10-вентиляторы)).
- **«Минимум» ниже 20 %.** Не всякий вентилятор держит низкие обороты, а при 0 % вентилятор может остановиться.
  Вентилятор, обороты которого видит плата, защита от остановки раскрутит и до перезагрузки поднимет ему минимум;
  вентилятор, обороты которого плата не видит (в окне «Состояние» его нет или там 0), может так и стоять — поставьте ему
  минимум повыше ([подробнее](DIAGNOSTICS.md#вентиляторы)).
- **С некоторыми накопителями NVMe в слоте M.2 Windows зависает** (одно сообщение: Ryzen 5 PRO 4650G, T1.2, накопитель
  Western Digital; с диском SATA зависаний нет). В T2.0 тактовый сигнал слота M.2 сделан как в родном BIOS Lenovo, но
  помогает ли это, ещё не проверено. Если у вас так — пришлите отчёт F11 и модель накопителя.
- **Пассивный переходник DisplayPort → HDMI: нет высокой частоты кадров.** Оба разъёма платы работают как настоящие
  DisplayPort (как у Lenovo), и с пассивным переходником драйвер AMD ограничивает частоту его паспортным пределом: для
  1440p обычно 60–75 Гц. Для 144 Гц возьмите кабель DP→DP (если у монитора есть вход DisplayPort) или активный
  переходник DP 1.4 → HDMI 2.0. В T2.0 второй разъём можно переключить в «HDMI» (Классика → Устройства → «Второй разъём
  DisplayPort»). На Ryzen 5 PRO 5655G (T2.2) это проверено с пассивным кабелем и телевизором: 4K 60 Гц есть, HDR — при
  4K 30 Гц. Больше 60 Гц в этом режиме ещё никто не проверял. Первый разъём остаётся DisplayPort.
- **Windows может попросить активацию заново.** Новый BIOS называет компьютер по-другому, и в нём нет ключа Windows,
  который Lenovo записала в родной BIOS. С T2.0 имя меняется ещё раз (см. следующий пункт), поэтому Windows может
  попросить подтвердить активацию и после обновления с T1.x. Windows 11: Параметры → Система → Активация → «Устранение
  неполадок» → «Я недавно изменил оборудование на этом устройстве» (нужна учётная запись Microsoft, к которой привязана
  лицензия); в Windows 10 тот же пункт — в «Обновление и безопасность» → «Активация». Или введите свой ключ. Ваш ключ
  остаётся в сохранённой копии родного BIOS.
- **Компьютер называется по-другому.** С T2.0 сведения о системе показывают Z3NOVO Labs ThinkCentre M715s Reborn, плату —
  AM4P2MS Unlocked, версию BIOS — Z3NOVO и номер версии (на T1.x — имя платы Biostar, с которой взята основа прошивки).
  Серийный номер и модель машины пустые. Программы Lenovo (Vantage, System Update) эту машину не узнают и ничего для неё
  не предлагают: драйверы берите у AMD и производителей устройств. На работу это не влияет.
- **Программы, показывающие температуры и обороты.** С процессором Ryzen 3 2200G связь с микросхемой датчиков на плате
  (ITE IT8738) иногда сбоит — это особенность процессора, прошивка её обходит. Не включайте в таких программах датчики
  этой микросхемы (раздел ITE в HWiNFO и AIDA64, драйвер it87 в Linux): они покажут ерунду и могут мешать вентилятору.
  Температуру процессора смотрите по датчику самого процессора («CPU» в HWiNFO, k10temp в Linux). Термозона ACPI
  («ACPI Thermal Zone» в Windows, acpitz в Linux) всегда показывает 0 °C: это заглушка, настоящих показаний в ней нет.
  +12 В и +5 В эти программы на этой плате показывают неверно всегда: такие входы не подключены
  ([подробнее](DIAGNOSTICS.md#напряжения-aida64-и-hwinfo)).
- **DASH** (удалённое управление). Встроенная программа сетевой карты 2016 года, в ней есть известные дыры.
  Не включайте DASH без надобности. Если нужен — только на прямом кабеле к своему компьютеру или в отдельной сети без
  выхода в интернет. Вход в DASH защищён заводским паролем, одинаковым у всех таких карт, а сменить его в нашем меню
  пока нельзя: любой, кто подключён к той же сети, может управлять компьютером.
- **DASH: ISO по сети и удалённое питание в Linux.** Подключение ISO по сети работает, но не со всяким HTTP-сервером:
  карта ждёт, что заголовок ответа и начало файла придут одним пакетом (простой `python3 -m http.server` так не делает, и
  карта бросает подключение). Готовый скрипт: [tools/dash](../tools/dash/README.md). Драйвер SMBus в Linux (`i2c_piix4`)
  трогает ту же шину, по которой карта DASH передаёт команды питания; с T2.0 прошивка, когда DASH включён, прячет эту шину
  от Linux сама, и параметр ядра `module_blacklist=i2c_piix4` больше не должен быть нужен (на плате автора удалённые
  выключение и перезагрузка в Linux без него ещё не проверены). На T1.x этот параметр нужен.
- **DASH после пропадания питания.** С T2.0, если DASH включён, а «Автовключение» — «Не включаться», компьютер после
  возвращения питания сам включается на несколько секунд, готовит DASH и выключается — так и задумано. Если в эти секунды нажать кнопку питания,
  компьютер может выключиться сам — нажмите кнопку ещё раз. При «Автовключение: Как было» компьютер, который был выключен,
  когда пропало питание, по DASH не включится, пока его хоть раз не включат кнопкой или по сети (Wake-on-LAN).
- **DASH может замолчать после сна** (видели один раз: Ryzen 3 2200G, Linux, два сна подряд и перезагрузка). Сам компьютер
  работает, не отвечает только DASH. Помогает выключить компьютер и вынуть шнур из розетки на 30 секунд.
- **Батарейка стирает больше, чем кажется.** Если вынуть батарейку (или заменить процессор), прошивка сбрасывает все
  настройки BIOS, а записи Windows и Linux в меню загрузки пропадают. С T2.2 со следующего запуска встают заводские
  значения Z3NOVO: CSM выключен, «Две видеокарты сразу» — «Авто»; Windows или Linux, установленные в режиме MBR, тогда
  не загрузятся, пока не включите CSM (Классика → Загрузка → «Поддержка старых систем»). Зависший компьютер выключайте
  кнопкой (держать 5 секунд) или вынимайте шнур на 30 секунд; батарейку — только если компьютер совсем не включается
  ([что делать](DIAGNOSTICS.md#если-компьютер-не-включается-совсем)).
- **Код 43 у встроенной графики рядом с видеокартой.** После смены деления слота x16 или процессора Windows может
  показать у встроенной графики AMD жёлтый значок (код 43): устройства получили новые номера. Переустановите драйверы
  чипсета и видео AMD. Встроенная графика рядом с видеокартой работает только с видео UEFI (CSM выключен, как по
  умолчанию с T2.2); со старым режимом видео у неё бывает код 43.
- **Старая видеокарта без UEFI-драйвера и процессор со встроенной графикой.** Если CSM выключен, изображение при
  включении выводит встроенная графика, а на мониторе видеокарты до загрузки Windows пусто: страховка CSM не
  срабатывает, потому что UEFI-драйвер у встроенной графики есть. Включите CSM (Классика → Загрузка → «Поддержка старых
  систем») или подключите монитор к разъёму на плате. С T2.3 меню при открытии само находит такую видеокарту и предлагает
  включить CSM одной кнопкой (на плате ещё не проверено).
- **Resizable BAR и Radeon RX 6400: видеокарта перестала давать изображение** (одно сообщение: Ryzen 7 5700X, T2.2). Двое
  суток всё работало, потом после выключения и включения изображения не стало, а Windows показала у видеокарты код 12. С
  выключенным Resizable BAR карта работает. Причина пока не найдена. В T2.3 есть страховка: если изображения нет или видеокарте
  не хватило адресов, прошивка сама выключает Resizable BAR и один раз перезапускает компьютер (на плате ещё не проверено). На
  T2.2, если меню BIOS не видно, выключить Resizable BAR можно с другой видеокартой.
- **Windows просит задать PIN-код заново** (два сообщения; подробный журнал есть с Ryzen 7 2700, T2.2). После установки
  Z3NOVO безопасная загрузка выключена, а ключи в TPM могут стереться, и Windows больше не принимает PIN. Перед установкой
  вспомните пароль своей учётной записи: по нему можно войти и задать PIN снова. Если это повторяется, выключите быстрый
  запуск Windows (Панель управления → Электропитание → «Действия кнопок питания») или заходите в меню BIOS только через
  «Перезагрузку»: в этом журнале сбои TPM были только после быстрого запуска, после обычного сна — ни одного. В T2.3 прошивка
  бережнее к TPM: выход из меню без изменений больше не перезапускает компьютер, а после сохранения настроек Windows загружается
  заново, а не продолжает старый сеанс. Помогло ли это, на плате ещё не проверено.
- **Linux и драйвер NVIDIA: компьютер может не проснуться** (Ryzen 5 5600, GeForce GTX 1050 Ti, Zorin OS 18, драйвер 580,
  T2.2). В сеансе Wayland экран становился чёрным ещё до сна; в сеансе Xorg короткий сон работал, а после почти 10 часов
  система зависла при пробуждении. С драйвером nouveau компьютер проспал 8 часов и проснулся. Похоже на драйвер NVIDIA, но
  причина ещё не доказана.
- **Athlon 3000G, Athlon PRO 300GE и Ryzen 3 3200G: иногда лишний перезапуск при перезагрузке.** Экран остаётся чёрным на
  секунду-две дольше, потом компьютер запускается как обычно. Это делает код AMD, вреда нет. В T2.3 он остался, но отчёт F11
  теперь прямо называет его перезапуском AMD, а не сбоем (на T2.2 — «не дошёл до ОС»). Один компьютер с Athlon 3000G (T2.2) при перезагрузке однажды завис, помогло вынуть шнур;
  причина не найдена.
- **Первый запуск с неподходящей памятью: потом нет ни изображения, ни сигналов** (одно сообщение: Ryzen 3 2200G, T2.2).
  Первый запуск завис с одной из планок, и компьютер замолчал даже без памяти; батарейка не помогла. Помогло записать
  Z3NOVO программатором ещё раз и включить с другой планкой. Причина ещё не найдена, в T2.3 это не исправлено.
- **«Какие системы загружать» однажды само сменилось на «Только старые»** (одно сообщение): после сохранения «Только
  UEFI» и перезагрузки пункт показал «Только старые», со второго раза значение сохранилось. Ни прошивка, ни меню этот
  пункт сами не меняют, причина пока не найдена. Если у вас так — сразу сделайте отчёт F11 и пришлите его.
- **PCIe 4.0 на Ryzen 3000 и 5000 без графики не включается:** слоты работают как PCIe 3.0 (8 ГТ/с), даже если видеокарта
  или накопитель умеют 4.0. Это не ошибка прошивки: AMD запрещает PCIe 4.0 на платах с чипсетом B350, и обойти это
  нельзя. Почему и что проверено — [ограничения, раздел 12](LIMITS.md#12-pcie-40).
- **«Точное управление частотой» = «Вкл» на Ryzen 4000G: сон и синий экран** (одно сообщение: Ryzen 5 PRO 4650G,
  T2.2). С «Вкл» компьютер не уходит в сон (экран гаснет, вентиляторы крутятся, компьютер не просыпается), а Windows
  падает с синим экраном; с «Авто» всё работает. Оставьте «Авто» (Классика → Процессор → «Точное управление
  частотой»); с T2.3 об этом предупреждает и само меню. Вопреки описанию T2.0, с «Авто» драйвер amd-pstate в Linux на этом процессоре пока не запускается:
  частотой управляет acpi-cpufreq, буст работает как обычно.
- **Перед выпуском каждая версия проверяется только с Ryzen 3 2200G** на плате AM4P2MS ревизии 1.1. T2.3 перед выпуском
  проверена в Linux, в Windows — ещё нет. T2.2 после выпуска проверили ещё с Ryzen 7 2700 и Ryzen 5 5600. Что проверено на других процессорах — в [списке проверенного](TESTED.md).
  О проверке на других ревизиях платы сообщений нет.
- **Не всякая память заводится на этой плате.** Одноранговый модуль 16 ГБ на чипах 16 Гбит (AMD R7 16G DDR4-2666, чипы
  Nanya) не стартует на ней ни с одной прошивкой, включая родную Lenovo: писки и перезагрузка по кругу. Не помогает и
  пониженная частота (2133, 2T). На платах Intel тот же модуль работает. Обычные модули (на чипах 8 Гбит) работают.
  В паре с другой планкой компьютер запускается, но этот модуль не используется: Windows показывает всю память как
  установленную, а доступна только память второй планки, и работает один канал. В отчёте F11 это видно по строке
  «видно в карте памяти» (с T2.0 — прямо: «планка стоит, но не используется»).
- **«3G» памяти для графики при включённом CSM** опасен — см. [ограничения платы](LIMITS.md), раздел 4. Наше меню на
  Ryzen 2000G/3000G не предлагает 3, 6 и 12 ГБ.

## Исправлено в T2.3

Где на плате ещё не проверено, так и написано. Если у вас была такая проблема, обновитесь на T2.3 и напишите, ушла ли она.

- **Меню тормозило с видеокартой** (Ryzen 5 5600 и GeForce GTX 1050 Ti). Прошивка не включала быстрый режим записи в
  видеопамять. Проверено на этом компьютере пробной сборкой: кадр рисуется за 3 мс вместо 42.
- **Производитель памяти «Unknown».** Goodram, SK hynix, Netac, Lexar, KingSpec и ещё около 40 марок теперь названы по имени.
  Подтверждено на Ryzen 3 2200G с планками Goodram.
- **Старая видеокарта без UEFI-драйвера и Ryzen без встроенной графики** (одно сообщение: Ryzen 3 1200 и Radeon HD 4650,
  T2.2). После сброса настроек или замены процессора при каждом включении было слышно 8 коротких сигналов, меню BIOS не было
  видно, а изображение появлялось только при входе в Windows: прошивка включала для такой карты CSM, но на следующем запуске сама
  его выключала. В T2.3 CSM остаётся включённым. Исправлено в T2.3, подтверждения с живой платы ещё нет.
- **`shutdown /r /fw` в первый раз — ошибка 203.** Команда Windows «перезагрузиться в настройки BIOS» в первый раз
  заканчивалась ошибкой. Исправлено в T2.3, подтверждения из Windows ещё нет.
- **«Сколько ядер включено» на Ryzen 1000 и 2000 становилось серым** (T2.2) после отката неудачного разгона. Варианты теперь
  подписаны с раскладкой по блокам ядер, например «4 ядра (2 + 2)». Перед следующим выбором выключайте компьютер совсем. Исправлено
  в T2.3, подтверждения с живой платы ещё нет.
- **Меню тормозило на мониторе 4K.** Теперь оно рисует в 1920×1080 и увеличивает картинку вдвое. Исправлено в T2.3,
  подтверждения с живой платы ещё нет.
- **Ryzen 1000 и 2000 без встроенной графики: медленный канал к чипсету** — 2,5 ГТ/с вместо 8, через него идут USB, SATA и сеть.
  Исправлено в T2.3, подтверждения с живой платы ещё нет. Если после обновления USB, SATA или сеть начнут сбоить, поставьте
  «Скорость слотов PCIe» = «Gen 2» и напишите нам.
- **XMP нельзя было выбрать с парой Kingston HyperX FURY и Kingston FURY** (KHX… и KF…): это одна и та же планка под старым и
  новым названием. Исправлено в T2.3, подтверждения с живой платы ещё нет.
- **Свои числа PBO (PPT, TDC, EDC) сохранялись, но не действовали:** нужно было ещё поставить PBO «Вручную». Теперь меню делает это
  само. Исправлено в T2.3, подтверждения с живой платы ещё нет.
- **Разгон встроенной графики был закрыт** у Ryzen 5 PRO 5655G, Ryzen 7 PRO 5755G и ещё нескольких моделей: меню их не знало.
  Исправлено в T2.3, подтверждения с живой платы ещё нет.
- **Видеокарты на мобильных чипах назывались номером,** например «NVIDIA 249D». Исправлено в T2.3, подтверждения с живой платы ещё
  нет.
- **Вентиляторы не регулировались там, где система не включает ACPI** (memtest86+, UEFI Shell, Linux с `acpi=off`): обороты
  застывали на скорости момента запуска. Исправлено в T2.3, подтверждения с живой платы ещё нет.

## Исправлено в T2.2

- **Ryzen без встроенной графики: видеокарта пропадала перед запуском системы** (Ryzen 1000, 2000, 3000 и 5000 без
  буквы G; все версии до T2.1 включительно). На мониторе застывала заставка BIOS, хотя Windows или Linux загружались:
  прошивка перед загрузчиком выключала тактовый сигнал слота x16. Лекарство — обновиться на T2.3; меню BIOS (Del) с
  видеокартой при этом работает, обновиться можно из него.
- **Процессоры со встроенной графикой с видеокартой** (Ryzen 2000G–5000G, Athlon; T2.0 и T2.1). При «Две видеокарты
  сразу: Выкл» не было изображения, Athlon перезапускался по кругу, а Ryzen 4000G и 5000G могли перестать запускаться
  вовсе, даже без видеокарты. Прошивка стирала отметку, которой AMD выключает встроенную графику. Лекарство — обновиться
  на T2.3. Пока стоит T2.0 или T2.1, до установки видеокарты поставьте «Две видеокарты сразу» = «Авто». Если плата с
  Ryzen 4000G или 5000G уже не запускается и без видеокарты, обновитесь на T2.3 с другим процессором, с которым она
  запускается: при обновлении меню запишет блок настроек памяти процессора из файла. Другого процессора нет — запишите
  T2.3 программатором ([как](FLASHING.md#первая-установка)).
- **Вентиляторы AUX сами разгонялись** (T2.1). Защита от остановки принимала сбойное чтение оборотов (у трёхпинового
  вентилятора на AUX2 их бывает много) за остановку: выход FAN3 время от времени получал 2 секунды полных оборотов и до
  перезагрузки поднимался на 10 % — за несколько часов с 25 % до полных оборотов. Лекарство — обновиться на T2.3.
- **Перед нашим окном мелькал текст родного BIOS** — «No option to boot to», «System Configuration Changed» или «Memory
  OC fail», после сброса CMOS и неудачной частоты памяти ещё и с ожиданием 10 секунд. В T2.2 этих надписей нет; о сбросе
  CMOS и неудачном разгоне памяти говорит жёлтая строка под логотипом.
- **Windows и Linux показывали дату BIOS 08/31/2025.** В T2.2 — дата версии.

## Исправлено в T2.1

- **Вентиляторы после сна не регулировались.** В T2.0 после пробуждения они оставались на средних оборотах (около
  56–60 %) до перезагрузки. В T2.1 через несколько секунд после пробуждения прошивка снова ведёт их по температуре, до обычных оборотов они опускаются плавно — от полуминуты до пары минут, пока процессор остывает (подтверждено на Ryzen 3 2200G, Ryzen 5 PRO 4650G и Ryzen 5 5600G); в режиме
  «Микросхемой» прошивка проверяет, что микросхема опрашивает температуру, иначе ставит полные обороты.
- **Корпусные вентиляторы на T2.0 громче, чем на T1.2.** В T2.1 в простое «Тихо» — 20 %, «Авто» — 25 % (было 30 и 35 %);
  «Тихо» вентилятора процессора тоже тише.
- **Окно «Состояние» показывало скважность вентилятора неверно** — например, «22 %» вместо настоящих 37,5 %.
- **Вентилятор на разъёме AUX2_FAN нигде не показывался.** В T2.1 его обороты видны в «Состоянии», на главном экране и в
  отчёте F11.
- **Второй курсор мыши поверх нашего меню,** когда меню открывалось само (система не загрузилась, нет диска для
  загрузки). Исправлено в T2.1 (проверено в эмуляторе).
- **GPU-Z и диспетчер устройств показывали производителя Biostar** (код 1565:170B / 1565:370B). В T2.1 — Lenovo
  (17AA:36C7), как в родном BIOS.
- **Меню прошивки не показывало новый файл,** если в папке `\Z3NOVO` на флешке скопилось много копий `Z3BACKUP-….BIN`.
  Исправлено в T2.1: в списке до 64 файлов, файлы из корня флешки — первыми. Чтобы обновиться с T2.0 или T1.x, сначала
  перенесите старые копии на компьютер ([подробнее](FLASHING.md#обновление)).

## Исправлено в T2.0

- **Ryzen 4000G и 5000G: компьютер засыпал, но не просыпался** (экран чёрный, вентиляторы крутятся, помогало только
  выдернуть шнур). Исправлено в T2.0 и подтверждено тестерами: с Ryzen 5 PRO 4650G работают сон и гибернация, с Ryzen 5
  5600G компьютер засыпает и просыпается от кнопки питания и клавиатуры. Если сон у вас всё же не работает — выдерните
  шнур из розетки на 30 секунд, включите, нажмите Del и F11 и пришлите этот отчёт в бот
  [@z3novo_bot](https://t.me/z3novo_bot) или в Issues.
- **Режим памяти «Авто» и планки разной скорости.** «Авто» могло выставить скорость быстрой планки, и медленная работала
  выше своей паспортной скорости. В T2.0 частота — по более медленной планке (на плате автора ещё не проверено).
- **Ручная частота памяти: лишняя перезагрузка перед каждым запуском системы.** В T2.0 компьютер перезапускается сам
  только один раз — сразу после сохранения новых настроек памяти или после обновления прошивки (подтверждено на Ryzen 5
  5600 с памятью на 3600). На одном компьютере с Ryzen 5 PRO 4650G и двумя разными планками лишние перезапуски бывали и на
  T2.1, причина не найдена.
- **Меню загрузки F9: диск (например, Windows Boot Manager) запускался через перезагрузку.** В T2.0 — сразу (подтверждено
  на Ryzen 3 2200G).
- **Linux писал при загрузке `irq 7: nobody cared`** (безвредно). В T2.0 неиспользуемый контроллер GPIO снова скрыт.
- **Разгон процессора и графики был закрыт.** В T2.0 он открыт вместе с защитой от неудачного разгона
  ([пределы](LIMITS.md#6-разгон-процессора)).
- **Настройки иногда переставали сохраняться** (окно «Сохранено не всё» при каждом сохранении, часть изменений не
  записывалась), а включённая безопасная загрузка не сохранялась вовсе. Исправлено в T2.0 (безопасная загрузка —
  подтверждено на Ryzen 7 2700 с T2.2).
- **Пустая вкладка «Питание»** при очень раннем нажатии Del. Исправлено в T2.0 (на плате автора не воспроизводится,
  поэтому не проверено).
- **Ryzen без встроенной графики без видеокарты перезагружался по кругу**, если загрузиться было не с чего. Исправлено в
  T2.0 (на плате автора ещё не проверено).
- **Экран BIOS в текстовой консоли DASH не работал.** В T2.0 Del и F9 в консоли открывают наше меню текстом.
- **DASH после выдёргивания шнура не включал компьютер** и иногда замолкал до выдёргивания шнура. Исправлено в T2.0
  (оговорки — в пунктах «DASH после пропадания питания» и «DASH может замолчать после сна» выше).

## Исправлено раньше

Всё ниже — про ранние бета-версии T1.x. Если у вас стоит одна из них, обновитесь сразу на T2.3.

- **T1 и Windows: синий экран ACPI_BIOS_ERROR — исправлено в T1.1.** Если у вас T1, обновитесь из меню с флешки на T2.3.
  Если после синего экрана компьютер завис на заставке, держите кнопку питания 5 секунд, включите снова, нажмите Del и
  обновитесь.
- **Ryzen 4000G и 5000G: перезагрузка из Windows — исправлено в T1.1r.** В T1.1 после «Перезагрузки» Windows на
  Ryzen 4000G грузила процессор впустую, а «Время работы» в Диспетчере задач показывало около 10675199 дней; на 5000G
  перезагрузка зависала. Пока стоит T1.1, вместо «Перезагрузки» выключайте компьютер и включайте снова.
- **При включении три перезапуска подряд, потом не работают передние USB и два задних под сетевым разъёмом** — если
  в памяти CMOS платы остался мусор от прежней прошивки (такое было на одной плате). Наша прошивка принимала один из этих
  байтов за свою тестовую команду. Батарейка и шнур этот мусор не стирают. **Исправлено в T1.2:** при первом запуске
  прошивка сама стирает свои служебные байты, если их записала не она.

---

# Known issues

Fixes always go into the latest version, now T2.3. **T1, T1.1, T1.1r and T1.2 are early beta versions with known bugs: do not
install them, take T2.3.**

## Open

- **"Failed overclock protection" is saved at once.** The switch is written the moment you press it, so it is not in the list of
  changes, and the menu does not offer to save anything when you leave. In T2.3 that is how it should be: the protection is already
  on and starts working from the next start. In the next version the switch will go through the usual save (F10) like the other
  settings.
- **After a CMOS reset the yellow line about it does not go away by itself.** It says the BIOS settings were reset to factory (CMOS
  reset) and shows at every power-on, after an update too, until you save the settings in the menu once (F10). The clock is lost in
  a reset as well: set the date and time.
- **Do not put an ordinary stick and a SO-DIMM in an adapter into the same channel.** From T2.3 SO-DIMM memory works with the
  ordinary image, but one channel must hold sticks of one kind. SO-DIMM with T2.3 has not been tested on the board yet.
- **3-pin fans are not controlled.** All four fan headers of this board always carry 12 V, and the speed changes only
  through the PWM wire of 4-pin fans. A 3-pin fan on any header runs at full speed: that is how the board is built, and no
  firmware can change it. The AUX1_FAN and AUX2_FAN headers run on one output (FAN3) and can only be set together
  ([details](LIMITS.md#10-fans)).
- **A minimum under 20 %.** Not every fan holds a low speed, and at 0 % a fan may stop. A fan whose speed the board can see
  is spun up by the stall guard, which also raises its minimum until a restart; a fan whose speed the board cannot see
  (it is missing from the Health window or shows 0 there) may just stay stopped — give it a higher minimum
  ([details](DIAGNOSTICS.md#fans)).
- **With some NVMe drives in the M.2 slot Windows hangs** (one report: Ryzen 5 PRO 4650G, T1.2, a Western Digital drive;
  no hangs with a SATA disk). In T2.0 the M.2 slot's reference clock works as in Lenovo's own BIOS, but whether this helps
  has not been tested yet. If you see this, send the F11 report and the drive's model.
- **Passive DisplayPort → HDMI adapter: no high refresh rate.** Both of the board's sockets work as real DisplayPort (as
  Lenovo has them), and with a passive adapter the AMD driver caps the refresh rate at the adapter's rated limit: for
  1440p usually 60–75 Hz. For 144 Hz use a DP→DP cable (if the monitor has a DisplayPort input) or an active DP 1.4 →
  HDMI 2.0 adapter. In T2.0 the second socket can be switched to "HDMI" (Classic → Devices → "Second DisplayPort
  socket"). On a Ryzen 5 PRO 5655G (T2.2) this was tested with a passive cable and a TV: 4K 60 Hz works, HDR at 4K 30 Hz.
  Nobody has tried more than 60 Hz in this mode yet. The first socket stays DisplayPort.
- **Windows may ask to be activated again.** The new BIOS gives the computer a different name and does not carry the
  Windows key Lenovo put in its BIOS. From T2.0 the name changes once more (see the next item), so Windows may ask to
  confirm activation after updating from T1.x too. Windows 11: Settings → System → Activation → Troubleshoot → "I changed
  hardware on this device recently" (you need the Microsoft account the licence is linked to); on Windows 10 the same is
  under Update & Security → Activation. Or enter your key. Your key stays in the saved copy of Lenovo's BIOS.
- **The computer has a different name.** From T2.0 system information shows a Z3NOVO Labs ThinkCentre M715s Reborn, the
  board as AM4P2MS Unlocked and the BIOS version as Z3NOVO and the version number (on T1.x: the name of the Biostar board
  the firmware is based on). The machine's serial number and model are blank. Lenovo's tools (Vantage, System Update) do
  not recognise the machine and offer nothing for it: get drivers from AMD and the device makers. It does not affect how
  anything works.
- **Programs that show temperatures and fan speeds.** With the Ryzen 3 2200G, talking to the board's sensor chip
  (ITE IT8738) sometimes fails. That is a quirk of the processor, and the firmware works around it. Do not turn on that
  chip's sensors in such programs (the ITE section in HWiNFO and AIDA64, the it87 driver on Linux): they will show
  nonsense and can get in the fan's way. Read the processor temperature from the processor's own sensor ("CPU" in
  HWiNFO, k10temp on Linux). The ACPI thermal zone ("ACPI Thermal Zone" in Windows, acpitz on Linux) always reads 0 °C:
  it is a placeholder with no real reading behind it. +12 V and +5 V are always wrong in these programs on this board:
  those inputs are not connected ([details](DIAGNOSTICS.md#voltages-aida64-and-hwinfo)).
- **DASH** (remote management). The network card's built-in program is from 2016 and has known holes. Do not turn DASH
  on unless you need it. If you do, use it only on a direct cable to your own computer or on a separate network with no
  internet access. DASH sign-in uses the factory password that every such card shares, and our menu cannot change it
  yet: anyone on the same network can control the computer.
- **DASH: ISO over the network and remote power on Linux.** Attaching an ISO over the network works, but not with every
  HTTP server: the card expects a reply's headers and the start of the file in one packet (a plain
  `python3 -m http.server` does not do that, and the card gives up). A ready script: [tools/dash](../tools/dash/README.md).
  Linux's SMBus driver (`i2c_piix4`) touches the same bus the DASH card sends its power commands over; from T2.0 the
  firmware hides that bus from Linux by itself while DASH is on, and the kernel parameter `module_blacklist=i2c_piix4`
  should no longer be needed (remote power-off and restart on Linux without it have not been tested on the author's board
  yet). On T1.x the parameter is needed.
- **DASH after a power cut.** From T2.0, with DASH on and Auto power-on at Stay off, the computer turns on by itself for a
  few seconds when power comes back, gets DASH ready and turns off again — that is intended. If you press the power button during
  those seconds, the computer may turn itself off: press the button again. With Auto power-on at As it was, a computer
  that was off when the power went cannot be turned on over DASH until it has been turned on once with the button or over
  the network (Wake-on-LAN).
- **DASH may go silent after sleep** (seen once: Ryzen 3 2200G, Linux, two sleeps in a row and a restart). The computer
  itself works, only DASH does not answer. Shutting down and unplugging the cord for 30 seconds helps.
- **The battery clears more than it seems.** Taking the battery out (or changing the processor) makes the firmware reset
  every BIOS setting, and the Windows and Linux entries in the boot menu disappear. From T2.2 Z3NOVO's factory values
  come in from the next start: CSM off, "Both graphics at once" Auto; Windows or Linux installed in MBR mode then do not
  start until you turn CSM on (Classic → Boot → "Legacy system support"). Turn a frozen computer off with the power
  button (hold it for 5 seconds) or unplug it for 30 seconds; take the battery out only if the computer does not start
  at all ([what to do](DIAGNOSTICS.md#if-the-computer-does-not-start-at-all)).
- **Code 43 on the built-in graphics next to a card.** After changing the x16 slot bifurcation or the processor, Windows
  may show a yellow mark (code 43) on AMD's built-in graphics: the devices got new numbers. Reinstall the AMD chipset and
  graphics drivers. The built-in graphics next to a card work only with UEFI video (CSM off, the default from T2.2); with the
  legacy video mode they may show code 43.
- **An old card without a UEFI driver and a processor with built-in graphics.** With CSM off the built-in graphics give
  the picture at power-on, and the card's monitor stays blank until Windows starts: the CSM safety net does not fire,
  because the built-in graphics have a UEFI driver. Turn CSM on (Classic → Boot → "Legacy system support") or plug the
  monitor into a socket on the board. From T2.3 the menu finds such a card by itself when it opens and offers to turn CSM on with
  one button (not tested on the board yet).
- **Resizable BAR and a Radeon RX 6400: the card stopped giving a picture** (one report: Ryzen 7 5700X, T2.2). It worked for
  two days, then after a shutdown and a start there was no picture, and Windows showed code 12 on the card. With Resizable
  BAR off the card works. The cause has not been found yet. T2.3 has a safety net: if there is no picture or the card did not get
  enough addresses, the firmware turns Resizable BAR off by itself and restarts the computer once (not tested on the board yet). On
  T2.2, if the BIOS menu is not visible, another graphics card lets you turn Resizable BAR off.
- **Windows asks to set the PIN again** (two reports; a detailed log comes from a Ryzen 7 2700, T2.2). After installing
  Z3NOVO Secure Boot is off, and the keys in the TPM may be erased, so Windows no longer accepts the PIN. Before
  installing, recall your account password: it lets you sign in and set the PIN again. If it keeps happening, turn Windows
  Fast Startup off (Control Panel → Power Options → "Choose what the power buttons do") or open the BIOS menu only through
  Restart: in that log the TPM errors came only after Fast Startup, never after ordinary sleep. In T2.3 the firmware is gentler with
  the TPM: leaving the menu without changes no longer restarts the computer, and after settings are saved Windows starts afresh
  instead of going on with its old session. Whether this helps has not been tested on the board yet.
- **Linux and the NVIDIA driver: the computer may not wake up** (Ryzen 5 5600, GeForce GTX 1050 Ti, Zorin OS 18, driver
  580, T2.2). In a Wayland session the screen went black before the sleep even began; in an Xorg session short sleeps
  worked, but after almost 10 hours the system hung on waking. With the nouveau driver the computer slept for 8 hours and
  woke up. It looks like the NVIDIA driver, but that has not been proved yet.
- **Athlon 3000G, Athlon PRO 300GE and Ryzen 3 3200G: sometimes an extra restart during a restart.** The screen stays black
  for a second or two longer, then the computer starts as usual. AMD's code does this and it is harmless. T2.3 still has it, but
  the F11 report now plainly calls it AMD's restart and not a fault (on T2.2: a start that did not reach the OS). One computer with an Athlon 3000G (T2.2) once hung on a restart, and
  pulling the cord helped; the cause has not been found.
- **First start with memory that does not suit: then neither picture nor beeps** (one report: Ryzen 3 2200G, T2.2). The
  first start hung with one of the sticks, and the computer went silent even without memory; the battery did not help.
  Writing Z3NOVO with the programmer once more and starting with another stick did. The cause has not been found yet, and T2.3
  does not fix it.
- **"Which systems to boot" once changed to Legacy only by itself** (one report): after saving UEFI only and restarting,
  the item showed Legacy only; the second time the value stayed. Neither the firmware nor the menu changes this item by
  itself, and the cause has not been found yet. If it happens to you, make an F11 report right away and send it.
- **PCIe 4.0 does not turn on with the Ryzen 3000 and 5000 without graphics:** the slots run as PCIe 3.0 (8 GT/s) even
  when the graphics card or drive supports 4.0. This is not a firmware bug: AMD forbids PCIe 4.0 on boards with a B350
  chipset, and there is no way around it. Why, and what was checked: [limits, section 12](LIMITS.md#12-pcie-40-1).
- **"Fine clock control" = "On" with the Ryzen 4000G: sleep and a blue screen** (one report: Ryzen 5 PRO 4650G,
  T2.2). With "On" the computer does not go to sleep (the screen goes dark, the fans keep spinning, and it does not wake
  up), and Windows crashes with a blue screen; with "Auto" everything works. Leave it at "Auto" (Classic → Processor →
  "Fine clock control"); from T2.3 the menu itself warns about it too. Contrary to the T2.0 notes, with "Auto" the Linux amd-pstate driver does not start on this
  processor yet: acpi-cpufreq drives the clocks, and boost works as usual.
- **Before release every version is tested only with a Ryzen 3 2200G** on an AM4P2MS revision 1.1 board. Before
  its release T2.3 was tested on Linux, not in Windows yet. T2.2 was also tested after its release with a Ryzen 7 2700 and a Ryzen 5 5600. What has been checked on other processors is in
  [the tested list](TESTED.md). There are no reports about other board revisions.
- **Not every memory stick starts on this board.** A single-rank 16 GB stick built on 16 Gbit chips (AMD R7 16G
  DDR4-2666, Nanya chips) does not start on it with any firmware, Lenovo's own included: beeps and a restart in a loop.
  A lower speed (2133, 2T) does not help either. The same stick works on Intel boards. Ordinary sticks (on 8 Gbit chips)
  work. Paired with another stick the computer starts, but this stick is not used: Windows lists all the memory as
  installed, only the other stick's memory is available, and one channel works. The F11 report shows it in the
  "visible in the memory map" line (from T2.0 directly: "stick present, not in use").
- **"3G" of graphics memory with CSM on** is dangerous, see [board limits](LIMITS.md), section 4. On the Ryzen 2000G/3000G
  our menu does not offer 3, 6 or 12 GB.

## Fixed in T2.3

Where something has not been tested on the board yet, the text says so. If you had one of these problems, update to T2.3 and tell
us whether it is gone.

- **The menu was slow with a graphics card** (Ryzen 5 5600 and GeForce GTX 1050 Ti). The firmware did not turn on the fast write
  mode for video memory. Checked on that computer with a test build: a frame takes 3 ms to draw instead of 42.
- **The memory maker was "Unknown".** Goodram, SK hynix, Netac, Lexar, KingSpec and some 40 more brands are now shown by name.
  Confirmed on a Ryzen 3 2200G with Goodram sticks.
- **An old card without a UEFI driver and a Ryzen without built-in graphics** (one report: Ryzen 3 1200 and Radeon HD 4650,
  T2.2). After a settings reset or a processor change there were 8 short beeps at every power-on, the BIOS menu was not visible,
  and the picture appeared only at the Windows sign-in: the firmware turned CSM on for such a card but turned it off again at the
  next start. In T2.3 CSM stays on. Fixed in T2.3, not confirmed on a real board yet.
- **`shutdown /r /fw` failed with error 203 the first time.** The Windows command "restart into the BIOS settings" ended with an
  error the first time. Fixed in T2.3, not confirmed in Windows yet.
- **"Active cores" went grey on the Ryzen 1000 and 2000** (T2.2) after the rollback of a failed overclock. The choices now also
  show how the cores are split between the core blocks, for example "4 cores (2 + 2)". Shut the computer down completely before
  choosing again. Fixed in T2.3, not confirmed on a real board yet.
- **The menu was slow on a 4K monitor.** It now draws at 1920×1080 and doubles the picture. Fixed in T2.3, not confirmed on a real
  board yet.
- **Ryzen 1000 and 2000 without built-in graphics: a slow link to the chipset**, 2.5 GT/s instead of 8; USB, SATA and the network
  go through it. Fixed in T2.3, not confirmed on a real board yet. If USB, SATA or the network start to fail after the update, set
  "PCIe slot speed" to "Gen 2" and write to us.
- **XMP could not be chosen with a pair of Kingston HyperX FURY and Kingston FURY** (KHX… and KF…): it is the same stick under its
  old and new name. Fixed in T2.3, not confirmed on a real board yet.
- **Your own PBO numbers (PPT, TDC, EDC) were saved but did nothing:** PBO also had to be set to Manual. The menu now does that by
  itself. Fixed in T2.3, not confirmed on a real board yet.
- **Overclocking the built-in graphics was closed** on the Ryzen 5 PRO 5655G, Ryzen 7 PRO 5755G and a few more models: the menu did
  not know them. Fixed in T2.3, not confirmed on a real board yet.
- **Graphics cards on mobile chips were shown by number,** for example "NVIDIA 249D". Fixed in T2.3, not confirmed on a real board
  yet.
- **The fans were not controlled where the system does not turn ACPI on** (memtest86+, UEFI Shell, Linux with `acpi=off`): they
  froze at the speed they had at that moment. Fixed in T2.3, not confirmed on a real board yet.

## Fixed in T2.2

- **Ryzen without built-in graphics: the card dropped off before the system started** (the Ryzen 1000, 2000, 3000 and 5000
  without the G; every version up to T2.1). The BIOS splash froze on the monitor although Windows or Linux went on
  loading: the firmware switched the x16 slot's reference clock off before the boot loader. The cure is updating to T2.3;
  the BIOS menu (Del) works with the card meanwhile, so you can update from it.
- **Processors with built-in graphics and a card** (Ryzen 2000G–5000G, Athlon; T2.0 and T2.1). With "Both graphics at
  once: Off" there was no picture, an Athlon restarted in a loop, and a Ryzen 4000G or 5000G could stop starting at all,
  even without the card. The firmware erased the mark AMD turns the built-in graphics off with. The cure is updating to
  T2.3. While T2.0 or T2.1 is on, set "Both graphics at once" to Auto before putting the card in. If a board with a Ryzen
  4000G or 5000G no longer starts even without the card, update to T2.3 with another processor the board starts with:
  the update writes the processor's memory settings block from the file. No other processor at hand — write T2.3 with a
  programmer ([how](FLASHING.md#first-install)).
- **The AUX fans sped up by themselves** (T2.1). The stall guard took a failed speed reading (a 3-pin fan on AUX2 gives
  many) for a stop: the FAN3 output now and then got 2 seconds at full speed and was raised by 10 % until a restart —
  from 25 % to full speed within a few hours. The cure is updating to T2.3.
- **Stock BIOS text flashed up before our window**: "No option to boot to", "System Configuration Changed" or "Memory OC
  fail", after clearing CMOS and a failed memory speed with a 10-second wait as well. T2.2 shows none of it; a yellow line
  under the logo tells about a CMOS reset and a failed memory overclock.
- **Windows and Linux showed the BIOS date 08/31/2025.** In T2.2 it is the version's date.

## Fixed in T2.1

- **The fans were not controlled after sleep.** In T2.0, after waking up, they stayed at a medium speed (about 56–60 %)
  until a restart. In T2.1 the firmware drives them by the temperature again a few seconds after waking; they come down to their usual speed smoothly, within half a minute to a couple of minutes as the processor cools (confirmed on the Ryzen 3 2200G, Ryzen 5 PRO 4650G and Ryzen 5 5600G); in "By the chip" mode the
  firmware checks that the chip polls the temperature and sets full speed otherwise.
- **The case fans were louder on T2.0 than on T1.2.** In T2.1 at idle Quiet is 20 % and Auto 25 % (it was 30 and 35 %);
  the processor fan's Quiet is quieter too.
- **The Health window showed the fan's duty wrongly**, for example "22 %" for a real 37.5 %.
- **A fan on the AUX2_FAN header was shown nowhere.** In T2.1 its speed is in the Health window, on the home screen and in
  the F11 report.
- **A second mouse pointer over our menu** when the menu opened by itself (the system did not start, no disk to boot).
  Fixed in T2.1 (tested in an emulator).
- **GPU-Z and Device Manager showed Biostar as the maker** (ID 1565:170B / 1565:370B). In T2.1 it is Lenovo (17AA:36C7),
  as in Lenovo's own BIOS.
- **The firmware menu did not show a new file** when many `Z3BACKUP-….BIN` copies had piled up in the stick's `\Z3NOVO`
  folder. Fixed in T2.1: up to 64 files in the list, the files in the stick's root first. To update from T2.0 or T1.x,
  move the old copies to a computer first ([details](FLASHING.md#updating)).

## Fixed in T2.0

- **Ryzen 4000G and 5000G: the computer went to sleep but did not wake up** (black screen, fans spinning, only pulling the
  cord helped). Fixed in T2.0 and confirmed by testers: with a Ryzen 5 PRO 4650G sleep and hibernation work, with a
  Ryzen 5 5600G the computer goes to sleep and wakes up with the power button and the keyboard. If sleep still does not
  work for you, pull the cord out of the wall socket for 30 seconds, power on, press Del and F11, and send that report to
  the bot [@z3novo_bot](https://t.me/z3novo_bot) or under Issues.
- **Memory mode Auto with sticks of different speeds.** Auto could set the faster stick's speed, and the slower one then
  ran above its rated speed. In T2.0 the speed follows the slower stick (not yet tested on the author's board).
- **Manual memory speed: an extra restart before every start of the system.** In T2.0 the computer restarts by itself
  only once, right after you save new memory settings or after a firmware update (confirmed on a Ryzen 5 5600 with memory at
  3600). One computer with a Ryzen 5 PRO 4650G and two different sticks still had extra restarts on T2.1; the cause has not
  been found.
- **F9 boot menu: a disk (Windows Boot Manager, for example) started through a restart.** In T2.0 it starts at once
  (confirmed on the Ryzen 3 2200G).
- **Linux printed `irq 7: nobody cared` at boot** (harmless). In T2.0 the unused GPIO controller is hidden again.
- **Processor and graphics overclocking was closed.** In T2.0 it is open together with the protection against a failed
  overclock ([limits](LIMITS.md#6-processor-overclocking)).
- **Settings sometimes stopped being saved** ("Not everything was saved" at every save, some changes never written), and
  Secure Boot turned on was not saved at all. Fixed in T2.0 (Secure Boot: confirmed on a Ryzen 7 2700 with T2.2).
- **An empty Power tab** after a very early Del. Fixed in T2.0 (it does not happen on the author's board, so it has not
  been tested).
- **A Ryzen without built-in graphics and no graphics card restarted in a loop** when there was nothing to boot. Fixed in
  T2.0 (not yet tested on the author's board).
- **The BIOS screen in the DASH text console did not work.** In T2.0 Del and F9 in the console open our menu as text.
- **DASH did not turn the computer on after the power cord was out**, and sometimes went silent until the cord was
  pulled. Fixed in T2.0 (caveats: the "DASH after a power cut" and "DASH may go silent after sleep" items above).

## Fixed earlier

Everything below is about the early beta versions T1.x. If you have one of them, update straight to T2.3.

- **T1 and Windows: blue screen ACPI_BIOS_ERROR — fixed in T1.1.** If you have T1, update to T2.3 from the menu with a USB stick.
  If the computer hangs on the logo after the blue screen, hold the power button for 5 seconds, turn it on again, press
  Del and update.
- **Ryzen 4000G and 5000G: restart from Windows — fixed in T1.1r.** On T1.1, after Restart, Windows on a Ryzen 4000G
  kept the processor busy for nothing and Task Manager showed an uptime of about 10675199 days; on a 5000G the restart
  hung. While you are on T1.1, shut the computer down and turn it on again instead of Restart.
- **Three restarts in a row at power-on, then the front USB sockets and the two rear ones under the network socket do
  not work** — when the board's CMOS memory still holds leftovers from a previous firmware (seen on one board). Our
  firmware took one of those bytes for its own test command. The battery and the cord do not clear it. **Fixed in
  T1.2:** at its first start the firmware clears its own service bytes if it did not write them itself.
