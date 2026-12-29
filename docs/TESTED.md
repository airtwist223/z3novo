# Что проверено / What has been tested

Дополняется по мере проверок автора и тестеров (форма «Всё работает» в Issues).
Updated as the author's checks and testers' reports (the "Everything works" form in Issues) come in.

T2.3 пока проверена только на Ryzen 3 2200G в Linux. Версии T1, T1.1, T1.1r и T1.2 — ранние бета-версии: в таблице они остались как
история проверок, ставить их не нужно, берите T2.3.

| Процессор | Поколение | Версии | Итог |
|---|---|---|---|
| [Ryzen 5 1400](#ryzen-5-1400) | Summit Ridge | T2.1, T2.2 | ✅ работает с видеокартой GT 630 на T2.2 |
| [Ryzen 5 1500X](#ryzen-5-1500x) | Summit Ridge | T2.1, T2.2 | ✅ работает с видеокартой GT 710 на T2.2 |
| [Ryzen 5 1600](#ryzen-5-1600) | Summit Ridge | T2.2 | ✅ работает с видеокартой RX 6400 на T2.2, Linux, четыре планки памяти |
| [Ryzen 3 2200G](#ryzen-3-2200g) | Raven Ridge | T1, T1.1, T1.2, T2.0, T2.1, T2.2, T2.3 | ✅ работает: сон, долгая нагрузка, память до 2866; разгон ядер до 3900 МГц; T2.3 проверена в Linux, в Windows ещё нет |
| [Ryzen 5 2400G](#ryzen-5-2400g) | Raven Ridge | T1.1 | ✅ работает, 2 × 16 ГБ до 3200 |
| [Ryzen 5 2600](#ryzen-5-2600) | Pinnacle Ridge | T2.1, T2.2 | ✅ работает, деление слота x16 на четыре x4 |
| [Ryzen 7 2700](#ryzen-7-2700) | Pinnacle Ridge | T2.2 | ✅ работает с видеокартами GT 710, GTX 1050 Ti и RTX 5050, четыре планки памяти до 3200; ⚠️ на T2.2 меню тормозит в 4K (исправлено в T2.3, на плате ещё не проверено) |
| [Ryzen 3 3200G](#ryzen-3-3200g) | Picasso | T1.1 | ✅ работает, память до 2933 |
| [Ryzen 5 3400G](#ryzen-5-3400g) | Picasso | T1.1 | ✅ работает, сон и включения |
| [Athlon PRO 300GE](#athlon-pro-300ge) | Picasso | T2.1, T2.2 | ✅ работает, на T2.2 вместе с видеокартой RX 6400 |
| [Athlon 3000G](#athlon-3000g) | Picasso | T2.2 | ✅ работает, Windows 10; ⚠️ один раз завис при перезагрузке, причина не найдена |
| [Ryzen 3 3100](#ryzen-3-3100) | Matisse | T1.1, T1.2, T2.1, T2.2 | ✅ работает с видеокартой GTX 470 на T2.2 |
| [Ryzen 3 3300X](#ryzen-3-3300x) | Matisse | T2.1, T2.2 | ✅ работает с видеокартой RX 6400 на T2.2; ⚠️ слот x16 только PCIe 3.0 |
| [Ryzen 5 3500](#ryzen-5-3500) | Matisse | T2.2 | ✅ работает с видеокартой RTX 3070 Laptop GPU на T2.2: сон, четыре планки памяти на 2667 |
| [Ryzen 5 3600](#ryzen-5-3600) | Matisse | T2.2 | ✅ работает с видеокартой RX 6400 на T2.2 (проверен тест-флешкой, без Windows) |
| [Ryzen 3 4300GE](#ryzen-3-4300ge) | Renoir | T1.1r, T2.2 | ✅ работает, память до 3200; предел мощности можно поднять до 65 Вт |
| [Ryzen 3 PRO 4350G](#ryzen-3-pro-4350g) | Renoir | T1.2, T2.0, T2.2 | ✅ работает: сон, четыре планки памяти, Resizable BAR, встроенная графика вместе с видеокартой; ⚠️ не работает PS/2 |
| [Ryzen 5 4600G](#ryzen-5-4600g) | Renoir | T1.1, T1.2 | ✅ работает: перезагрузки, USB, четыре планки памяти на 3600 |
| [Ryzen 5 PRO 4650G](#ryzen-5-pro-4650g) | Renoir | T1.2, T2.0, T2.1, T2.2 | ✅ работает: Windows и Linux, сон, 2 × 16 ГБ на 3200, видеокарта вместе со встроенной графикой; ⚠️ в Linux частотой процессора управляет старый драйвер |
| [Ryzen 5 5600](#ryzen-5-5600) | Vermeer | T2.2 | ✅ работает с видеокартой GTX 1050 Ti на T2.2: память на 3600, долгая нагрузка без сброса частоты, сон; ⚠️ на T2.2 меню тормозит с видеокартой (исправлено в T2.3); в Linux с драйвером NVIDIA компьютер может не проснуться |
| [Ryzen 5 5600XT](#ryzen-5-5600xt) | Vermeer | T2.2 | ✅ работает с видеокартой RTX 3070 Laptop GPU на T2.2: сон, четыре планки памяти на 2667, долгая проверка без ошибок |
| [Ryzen 7 5700X](#ryzen-7-5700x) | Vermeer | T2.2 | ✅ работает с видеокартой RX 6400, 64 ГБ памяти; ⚠️ с включённым Resizable BAR видеокарта перестала давать изображение |
| [Ryzen 5 5600G](#ryzen-5-5600g) | Cezanne | T1.1, T1.1r, T1.2, T2.0, T2.1, T2.2 | ✅ работает: сон, четыре планки памяти, видеокарта вместе со встроенной графикой, деление слота x16 |
| [Ryzen 5 PRO 5655G](#ryzen-5-pro-5655g) | Cezanne | T2.2 | ✅ работает: память на 3600, второй DisplayPort в режиме HDMI (4K 60 Гц), Curve Optimizer |

[English version](#what-has-been-tested)

## Ryzen 5 1400

> Summit Ridge · 4 ядра / 8 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.1, T2.2 |
| **Системы** | Windows 11 |
| **Память** | 2 × 4 ГБ, «Авто» |
| ✅ **Работает** | на T2.2 с видеокартой GeForce GT 630 компьютер запускается, изображение не застывает |
| ⚠️ **Особенности** | на T2.1 с этой видеокартой картинка застывала при запуске (исправлено в T2.2, подтверждено) |

## Ryzen 5 1500X

> Summit Ridge · 4 ядра / 8 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.1, T2.2 |
| **Системы** | Windows, Linux (тест-флешка) |
| **Память** | 1 × 4 ГБ Micron 2400 |
| ✅ **Работает** | на T2.2 видеокарта GeForce GT 710 в слоте x16 даёт изображение · тест-флешка на T2.1: 15 стартов подряд дошли до системы или меню, сбоев нет · звук (кодек Realtek) · USB, 16 портов из 16 |
| ⚠️ **Особенности** | на T2.1 видеокарта пропадала перед запуском системы и застывала заставка (исправлено в T2.2, подтверждено) |

## Ryzen 5 1600

> Summit Ridge · 6 ядер / 12 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Linux (Fedora 45) |
| **Память** | 4 × 8 ГБ Samsung M378A1K43CB2, вручную 2133 |
| ✅ **Работает** | видеокарта Radeon RX 6400, изображение по HDMI на видеокарте · включение и перезагрузки · USB · сеть · SATA · частота памяти вручную · окно «Состояние» · 3 дня работы |

## Ryzen 3 2200G

> Raven Ridge · 4 ядра / 4 потока · встроенная Vega 8

| | |
|---|---|
| **Версии** | T1, T1.1, T1.2, T2.0, T2.1, T2.2, T2.3 |
| **Системы** | Windows 11, Windows 11 Pro, Linux |
| **Память** | 2 × 8 ГБ DDR4-2666 (Crucial + Kingston) · 2 × 4 ГБ разные (2666 + 2400) — вместе работают на 2400 · 2 × 8 ГБ Goodram IRDM PRO (набор DDR4-3600), вручную на 2866 и на «Авто» (2133) |
| ✅ **Работает** | перезагрузки, сон, включение по таймеру, по сети и после пропадания света · оба DisplayPort · USB 3.0 · сеть 1 Гбит/с · SATA · звук · TPM 2.0 · вентиляторы · обновление BIOS из меню · DASH: консоль, веб-страница, удалённое питание, ISO по сети |
| ✅ **Новое в T2.0** | обновление из меню и возврат на предыдущую версию · заставка с подсказками Del/F9 · F6 «Сбросить всё на заводские» и его отмена · F12 снимок экрана · строка F-клавиш и окно F1 с QR-кодами · окно «Состояние» · вкладка «Другое» · сервисный режим · сон и пробуждение в Windows и Linux · DASH: включение после выдёргивания шнура, меню BIOS в консоли · разгон ядер 3900 МГц при 1,375 В · откат разгона после трёх неудачных запусков (проверен до последней доработки защиты) · «Память для графики» 11 ГБ · новое имя компьютера · нет «irq 7: nobody cared» в Linux |
| ✅ **Новое в T2.1** | вентилятор после сна: два сна подряд, после каждого снова по кривой (около 900 об/мин в простое), под нагрузкой 2616 об/мин при 69 °C · защита от сбоя таймера после сна · «Тихо»: штатный кулер Lenovo 894 об/мин в простое вместо 1298 · четырёхпиновые вентиляторы на SYS_FAN, AUX1_FAN и AUX2_FAN, обороты AUX2 · трёхпиновые на CPU_FAN, SYS_FAN и AUX2_FAN не регулируются (так устроена плата) · защита от остановки: пинок полными оборотами и выход на 10 % выше · в Linux у устройств коды Lenovo (17AA:36C7) |
| ✅ **Новое в T2.2** | заставка без цифр и надписей родного BIOS · в системе верная дата BIOS · F9: Windows запускается сразу, без лишней перезагрузки · сон: 3 из 3 в Windows 11 и два подряд в Linux, вентилятор через 3 секунды снова по кривой · «Тихо»: 878 об/мин (25 %) при 32 °C · Windows 11: 51 минута нагрузки на все ядра и память, проверено 488 ГБ, ошибок нет · память на 2866 (16-20-20-48): два полных прохода memtest86+ без ошибок · VGA |
| ✅ **Новое в T2.3** | обновление из меню с флешки, отчёт F11 без замечаний · Linux: проверка памяти 9,5 минуты (12,5 ГБ, 2 полных прохода), ошибок нет · температура: 34,5 °C в простое, 56 °C после 2 минут нагрузки на все ядра, до 69 °C под нагрузкой на память и процессор вместе · вентилятор «Авто»: 1320 об/мин (38 %) при 34 °C, 1912 (49 %) при 55 °C, 2884 (67 %) при 65 °C, после нагрузки снова тихо · сон 2 из 2, сеть возвращается через 3 секунды · перезагрузки 3 из 3 · сеть 1 Гбит/с, около 117 МБ/с в обе стороны · встроенная графика и DisplayPort · производитель памяти Goodram показан по имени · **Windows на T2.3 ещё не проверяли** |
| ⚠️ **Особенности** | COM-порт в Windows иногда не определяется · на 4000 МГц ядра зависают при любом напряжении · разгон графики 1200 МГц / 1,200 В под нагрузкой зависал · память Goodram на 3000 с задержками «Авто» не запустилась · DASH после двух снов в Linux замолчал до выдёргивания шнура ([известные проблемы](KNOWN_ISSUES.md)) · что ещё не проверено — в [истории версий](../CHANGELOG.md) |

**Опыты**
- Серии перезагрузок: 25, 10 и 100 подряд без зависаний.
- Windows 11: после перезагрузки часы всех ядер совпадают (расхождение меньше 1 мкс).
- Шторма прерываний от контроллера GPIO в Windows нет (0 % времени на прерывания).

## Ryzen 5 2400G

> Raven Ridge · 4 ядра / 8 потоков · встроенная Vega 11

| | |
|---|---|
| **Версии** | T1.1 |
| **Системы** | Windows 10 |
| **Память** | 2 × 16 ГБ Apacer NOX (комплект DDR4-3600), проверено на 2133 и 3200 |
| ✅ **Работает** | включение и перезагрузки · двухканальная память · DisplayPort · USB · сеть · звук · M.2 · частота памяти вручную · вентилятор · вычислительная видеокарта P106-100 вместе со встроенной графикой |
| ⚠️ **Особенности** | на T1.1 разгон процессора был закрыт (открыт с T2.0, на этом процессоре не проверялся) |

## Ryzen 5 2600

> Pinnacle Ridge · 6 ядер / 12 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.1, T2.2 |
| **Системы** | Windows |
| **Память** | 1 × 8 ГБ Crucial 2400 |
| ✅ **Работает** | деление слота x16 на x4+x4+x4+x4 через переходник: меню BIOS видит сразу видеокарту Radeon RX 6400 (x4), NVMe Micron (x4) и Intel Optane (x2) · запуск с видеокартой GeForce GT 1030 |
| ⚠️ **Особенности** | на T2.1 при запуске Windows застывала картинка: видеокарта пропадала перед запуском системы (исправлено в T2.2; на этом процессоре после исправления ещё не проверяли) |

## Ryzen 7 2700

> Pinnacle Ridge · 8 ядер / 16 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Windows 11, Linux (тест-флешка) |
| **Память** | 2 × 8 ГБ Kingston DDR4-3200, работают на 3200 · 4 × 8 ГБ DDR4-3200 (1,2 В): на 2933, а на 3200 — только с «Подача команд» 2T и «Gear Down» · 4 × 8 ГБ разные (Kingston + Samsung) на 2667 |
| ✅ **Работает** | видеокарты GeForce GT 710 и GeForce RTX 5050 (низкопрофильная): изображение с самого включения и в Windows · видеокарта GeForce GTX 1050 Ti (низкопрофильная): 15 минут нагрузки, не выше 74 °C при открытом корпусе, слот работает как PCIe 3.0 x16 · перезагрузки · сон (тест-флешка: 5 из 5, Windows 11: 2 из 2) · USB · сеть · звук · SATA · M.2 · частота памяти вручную или XMP · четыре планки на 3200: ночь проверки TestMem5 без ошибок · Secure Boot · долгая проверка тест-флешкой без ошибок · проверка в системе (z3test) без замечаний |
| ⚠️ **Особенности** | на T2.2 меню BIOS на мониторе 4K само выбирает 3840×2160 и сильно тормозит; в 1920×1080 (выбор разрешения в меню) работает нормально (в T2.3 меню рисует в 1920×1080 и увеличивает картинку, на плате ещё не проверено) · на T2.2 звено к чипсету работает на 2,5 ГТ/с вместо 8: USB, SATA и сеть за чипсетом медленнее, чем могли бы (исправлено в T2.3, на плате ещё не проверено) · в корпусе штекеры HDMI и DisplayPort низкопрофильной RTX 5050 упирались в металл и не входили до конца — изображения не было (8 коротких сигналов) · под нагрузкой на все ядра частота около 3300 МГц — это обычно для этого процессора · Windows могла попросить задать PIN-код заново ([известные проблемы](KNOWN_ISSUES.md)) |

## Ryzen 3 3200G

> Picasso · 4 ядра / 4 потока · встроенная Vega 8

| | |
|---|---|
| **Версии** | T1.1 |
| **Системы** | Windows 10 |
| **Память** | 2 × 8 ГБ Crucial Ballistix DDR4-3200, работают на 2933 |
| ✅ **Работает** | включение и перезагрузки, холодный старт с первого раза · включение после пропадания света · USB · сеть · DisplayPort · SATA · M.2 · обновление BIOS из меню · частота памяти вручную: **2933** — штатный предел этого процессора по AMD · три дня без зависаний |
| ⚠️ **Особенности** | на 3200 при 1,2 В память не работает (напряжение памяти на этой плате не поднять) · планка AMD 16 ГБ на чипах Nanya не заводится ([известные проблемы](KNOWN_ISSUES.md)) · через пассивный переходник DP→HDMI нет 144 Гц ([известные проблемы](KNOWN_ISSUES.md)) |

## Ryzen 5 3400G

> Picasso · 4 ядра / 8 потоков · встроенная Vega 11

| | |
|---|---|
| **Версии** | T1.1 |
| **Системы** | Windows 11 |
| **Память** | 2 × 8 ГБ Crucial DDR4-2400, разгон до 2866 |
| ✅ **Работает** | перезагрузки · сон · включение после пропадания света · USB · сеть · звук · DisplayPort · SATA · M.2 · частота памяти вручную; включения стабильнее, чем на прошивках Acer и AFOX |
| ⚠️ **Особенности** | на T1.1 с ручной частотой памяти перед запуском Windows бывает одна лишняя перезагрузка (в T2.0 исправлено, на этом процессоре не проверяли) |

## Athlon PRO 300GE

> Picasso · 2 ядра / 4 потока · встроенная Vega 3

| | |
|---|---|
| **Версии** | T2.1, T2.2 |
| **Системы** | Windows 10 |
| **Память** | 1 × 8 ГБ Crucial 2400 |
| ✅ **Работает** | встроенная графика · звук (кодек Realtek и HDMI) · USB, 17 портов из 17 · на T2.2 с видеокартой Radeon RX 6400: запуск без перезапусков; «Две видеокарты сразу» = «Авто» — работают обе, «Выкл» — встроенная графика выключается чисто |
| ⚠️ **Особенности** | на T2.1 с видеокартой перезапускался по кругу (исправлено в T2.2, подтверждено) · после установки видеокарты у встроенной графики был код 43 — ушёл после переустановки драйверов чипсета и видео AMD |

## Athlon 3000G

> Picasso · 2 ядра / 4 потока · встроенная Vega 3

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Windows 10 |
| **Память** | 1 × 4 ГБ Patriot DDR4-2666, «Авто», работает на 2667 |
| ✅ **Работает** | Windows запускается · встроенная графика, монитор через переходник DisplayPort → HDMI |
| ⚠️ **Особенности** | один раз компьютер завис при перезагрузке, помогло вынуть шнур; причина не найдена · иногда при перезагрузке бывает лишний перезапуск на 1–2 секунды, это безвредно ([известные проблемы](KNOWN_ISSUES.md)) |

## Ryzen 3 3100

> Matisse · 4 ядра / 8 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T1.1, T1.2, T2.1, T2.2 |
| **Системы** | Windows |
| **Память** | 2 × 16 ГБ Apacer, 2133 |
| ✅ **Работает** | на T2.2 с видеокартой GeForce GTX 470 запускается Windows |
| ⚠️ **Особенности** | до T2.2 при запуске Windows застывала заставка: видеокарта пропадала перед запуском системы (исправлено в T2.2, подтверждено) |

## Ryzen 3 3300X

> Matisse · 4 ядра / 8 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.1, T2.2 |
| **Системы** | Windows, Linux (тест-флешка) |
| **Память** | 2 × 16 ГБ Kingston: HyperX Fury KHX3200C16D4/16GX и FURY Beast KF3200C16D4/16GX, работают на 2400 |
| ✅ **Работает** | на T2.2 с видеокартой Radeon RX 6400: изображение с самого включения (UEFI) и в системе · 15 стартов подряд дошли до системы или меню, сбоев нет · звук: система видит кодек Realtek и звук HDMI видеокарты · USB |
| ⚠️ **Особенности** | на T2.1 видеокарта пропадала перед запуском системы и застывала заставка (исправлено в T2.2, подтверждено) · слот x16 работает на PCIe 3.0 (8 ГТ/с), PCIe 4.0 нет: так AMD ограничивает процессоры на платах этого класса (чипсет B350) · на T2.2 XMP нельзя выбрать: меню разрешает его только для одинаковых планок, а у этих разные названия, хотя обе — Kingston DDR4-3200 CL16 на 16 ГБ (исправлено в T2.3, на этом компьютере ещё не проверено) |

## Ryzen 5 3500

> Matisse · 6 ядер / 6 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Windows 11, Linux (тест-флешка) |
| **Память** | 4 × 4 ГБ: три Micron 4ATF51264AZ-2G3H1R и одна A-DATA AM2P24HC4U1-B9QS (все DDR4-2400), вместе работают на 2667, выставлено вручную |
| ✅ **Работает** | на T2.2 с видеокартой GeForce RTX 3070 Laptop GPU (настольная видеокарта на мобильном чипе): изображение с самого включения (UEFI) и в системе · включения и перезагрузки · сон: на тест-флешке 10 раз из 10, и в Windows · USB · сеть · накопитель M.2 NVMe · звук: система видит кодек Realtek и звук HDMI видеокарты · проверка памяти тест-флешкой (дважды по 15 минут) и 15 минут нагрузки на все ядра и память — ошибок нет |
| ⚠️ **Особенности** | под долгой нагрузкой процессор нагревался до 94–95 °C, одну долгую проверку тест-флешка остановила на 95 °C; частота держалась около 3990 МГц, ошибок нет. Во всех заводских режимах вентилятора прошивка с 85 °C крутит вентилятор процессора на полную, так что, скорее всего, не хватает кулера или пора сменить термопасту · на T2.2 видеокарта в меню названа «NVIDIA 249D»: имён мобильных чипов NVIDIA меню не знало (исправлено в T2.3, на плате ещё не проверено) |

## Ryzen 5 3600

> Matisse · 6 ядер / 12 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Linux (тест-флешка) |
| **Память** | 1 × 8 ГБ Crucial CT8G4DFS824A, 2400 |
| ✅ **Работает** | на T2.2 с видеокартой Radeon RX 6400: изображение по HDMI с самого включения (UEFI) · USB, 16 портов из 16 · звук: система видит кодек Realtek и звук HDMI видеокарты · диск SATA · накопитель M.2 NVMe (Micron 2400) · вся проверка тест-флешкой без замечаний |
| ⚠️ **Особенности** | сеть не проверяли: кабель не был подключён · один компьютер с этим процессором и видеокартой Intel Arc A750 через удлинитель слота на T2.2 не доходит до заставки; с другими прошивками было так же, причина не найдена |

## Ryzen 3 4300GE

> Renoir · 4 ядра / 8 потоков · встроенная Vega 5

| | |
|---|---|
| **Версии** | T1.1r, T2.2 |
| **Системы** | Windows 10 |
| **Память** | 2 × 8 ГБ Crucial (2666 + 2400) |
| ✅ **Работает** | перезагрузки · все USB · сеть · оба DisplayPort и VGA · звук и микрофон спереди и сзади · M.2 NVMe (Samsung 970 EVO) |
| ⚠️ **Особенности** | на T1.1r с ручной частотой памяти при старте бывает лишняя перезагрузка (в T2.0 исправлено, на этом процессоре не проверяли) · под долгой нагрузкой процессор держит 35 Вт, и «Свои пределы мощности (PBO)» этого не меняют; с T2.3 45 и 65 Вт выбираются в «Режиме мощности» (через этот пункт на плате ещё не проверено) |

**Опыты**
- Память на **3000** и **3200** с задержками «Авто»: на 3200 вышло CL 24-23-23-52, 1T, Gear Down; память, Infinity Fabric
  и контроллер памяти 1:1:1 (1600 МГц), напряжение SoC 0,99 В — без повышения.
- Разные планки в разных каналах (двухранговая 2666 и одноранговая 2400): каждый канал получил свои задержки из своей
  планки — CL 24-23-23 и CL 22-22-22 при общей частоте 3200.
  AIDA64 (FPU, кэш, память) 15 минут и TestMem5 3 цикла — без ошибок.
- T2.2, класс 65 Вт в меню AMD CBS ([как](LIMITS.md#3-питание-процессора-и-охлаждение)): Cinebench R23 на все ядра 5664 вместо
  5525–5561, частота 3,92 ГГц вместо 3,83, мощность около 42 Вт вместо 35, температура 69 °C.

## Ryzen 3 PRO 4350G

> Renoir · 4 ядра / 8 потоков · встроенная Vega 6

| | |
|---|---|
| **Версии** | T1.2, T2.0, T2.2 |
| **Системы** | Windows 10, Windows 11 |
| **Память** | 2 × 16 ГБ с XMP 3200 · четыре планки на 3200 вручную · 4 × 4 ГБ разные: две Ramaxel и две Micron, все на 2400 |
| ✅ **Работает** | Resizable BAR с видеокартой Intel Arc A380 · встроенная графика вместе с видеокартой (Arc A380, RX 550, на T2.2 — CMP 30HX) · тест-флешка: память и нагрузка без ошибок · на T1.2: все USB, все слоты PCIe, M.2 (NVMe), звук сзади · на T2.0: включение и перезагрузки, сон, USB, сеть, звук, DisplayPort, VGA, частота памяти вручную, обновление BIOS из меню, сброс F6 · на T2.2: включение и перезагрузки, сон (тест-флешка: 5 из 5), включение после пропадания света, USB, DisplayPort, VGA, SATA, M.2, обновление BIOS из меню, вентиляторы FAN2 и FAN3, сброс F6, долгая проверка тест-флешкой без ошибок |
| ⚠️ **Особенности** | на T1.2 компьютер не просыпался из сна (исправлено в T2.0, подтверждено) · кружок загрузки Windows задевал логотип (в T2.0 новая заставка) · на T2.2 не работает PS/2 (питание на разъём идёт) |

## Ryzen 5 4600G

> Renoir · 6 ядер / 12 потоков · встроенная Vega 7

| | |
|---|---|
| **Версии** | T1.1, T1.2 |
| **Системы** | Windows 10 |
| **Память** | 1 × 8 ГБ Crucial 2400 · 4 × 8 ГБ: две Crucial 2400 и две TeamGroup 3200 — вместе на 3600 |
| ✅ **Работает** | на T1.2: запуск Windows, перезагрузки из Windows, USB, VGA, DisplayPort, четыре планки памяти на 3600 |
| ⚠️ **Особенности** | на T1.1 после «Перезагрузки» Windows тормозила (исправлено в T1.1r, подтверждено) · на T1.2 компьютер не просыпался из сна (исправлено в T2.0; подтверждено на других Ryzen 4000G и 5000G, на этом процессоре не проверяли) · через пассивный переходник DP→HDMI картинка то пропадала, то шла с красными полосами — помогло поправить переходник в разъёме |

## Ryzen 5 PRO 4650G

> Renoir · 6 ядер / 12 потоков · встроенная Vega 7

| | |
|---|---|
| **Версии** | T1.2, T2.0, T2.1, T2.2 |
| **Системы** | Debian 13, Windows |
| **Память** | 2 × 16 ГБ (Apacer + Crucial) на 3200 |
| ✅ **Работает** | двое суток без зависаний и отвалов USB · Linux и Windows · переключение загрузочных дисков · сон и гибернация с T2.0 (в журнале запусков — удачные выходы из сна) · на T2.1: вентилятор после сна сам возвращается к кривой, корпусные вентиляторы (FAN2, AUX1, AUX2) идут по кривой, «Тихо» и «Минимум» у каждого вентилятора · на T2.2: видеокарта RX 560 и встроенная графика работают одновременно, сон 5 из 5, нагрузка на память и процессор без ошибок (тест-флешка), включение после пропадания света, сеть, звук, DisplayPort, SATA, M.2 (NVMe WD SN740), частота памяти вручную, вентиляторы FAN2 и FAN3 |
| ⚠️ **Особенности** | на T1.2 с накопителем NVMe Western Digital в M.2 Windows зависала, с SATA — нет; в T2.0 тактовый сигнал слота M.2 сделан как в BIOS Lenovo, помогло ли — ещё не проверено · в Linux частотой процессора управляет старый драйвер (так и на T2.2), буст работает · иногда не сохранялись настройки (исправлено в T2.0) |

## Ryzen 5 5600

> Vermeer · 6 ядер / 12 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Windows 11, Linux (Zorin OS 18) |
| **Память** | 2 × 4 ГБ Samsung M378A5244CB0-CTD (DDR4-2666), работают на 3600, выставлено вручную |
| ✅ **Работает** | на T2.2 с видеокартой GeForce GTX 1050 Ti (низкопрофильная): изображение в меню и в Windows, слот x16 на PCIe 3.0 x16, драйвер NVIDIA · память на 3600: 15 минут проверки памяти, ошибок нет · в закрытом корпусе с блоком питания 210 Вт: 15 минут нагрузки на все ядра (84–85 °C, около 4170 МГц, частота не сбрасывалась), 15 минут нагрузки на видеокарту и 10 минут на процессор и видеокарту вместе — без перегрева и выключений · сон в Linux с памятью на 3600: 13 пробуждений подряд; с драйвером nouveau компьютер проспал 8 часов и проснулся |
| ⚠️ **Особенности** | на T2.2 меню с этой видеокартой тормозит: прошивка не включала быстрый режим записи в видеопамять (исправлено в T2.3; проверено на этом компьютере пробной сборкой, на самой T2.3 ещё нет) · Windows без пакета драйверов чипсета AMD показывает два устройства без драйвера, ставятся из пакета · в Linux с драйвером NVIDIA 580 компьютер может не проснуться ([известные проблемы](KNOWN_ISSUES.md)) |

## Ryzen 5 5600XT

> Vermeer · 6 ядер / 12 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Windows 11, Linux (тест-флешка) |
| **Память** | 4 × 4 ГБ: три Micron 4ATF51264AZ-2G3H1R и одна A-DATA AM2P24HC4U1 (все DDR4-2400), вместе на 2667, вручную |
| ✅ **Работает** | на T2.2 с видеокартой GeForce RTX 3070 Laptop GPU (настольная карта на мобильном чипе): изображение с самого включения (UEFI) и в системе, слот работает как PCIe 3.0 x16 · включение и перезагрузки · сон (тест-флешка: 5 из 5) · USB, 16 портов из 16 · сеть · накопитель M.2 NVMe (SK hynix PC611) · сброс F6 · часовая проверка тест-флешкой: память и 15 минут нагрузки на процессор, ошибок нет |
| ⚠️ **Особенности** | под нагрузкой процессор держит около 4740 МГц и греется до 86 °C: ему нужен хороший кулер · два раза Windows не смогла продолжить быстрый запуск и записала в журнал внезапное выключение; это не зависание, помогает выключить быстрый запуск |

## Ryzen 7 5700X

> Vermeer · 8 ядер / 16 потоков · без встроенной графики

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Windows |
| **Память** | 64 ГБ |
| ✅ **Работает** | видеокарты Radeon RX 6400 и GeForce GT 710 · вентилятор процессора по своей кривой: шум ушёл · Curve Optimizer −20, заданный программой Ryzen Master |
| ⚠️ **Особенности** | после установки процессора компьютер пару раз перезапустился сам, это нормально · с включённым Resizable BAR видеокарта RX 6400 через двое суток перестала давать изображение, с выключенным работает; причина не найдена ([известные проблемы](KNOWN_ISSUES.md)) |

## Ryzen 5 5600G

> Cezanne · 6 ядер / 12 потоков · встроенная Vega 7

| | |
|---|---|
| **Версии** | T1.1, T1.1r, T1.2, T2.0, T2.1, T2.2 |
| **Системы** | Windows 10, Proxmox VE 9.2 |
| **Память** | 4 × 8 ГБ разные (две 2400, две 2666) — вместе на 2667 · 4 × 8 ГБ: две Crucial 2400 и две TeamGroup 3200 — вместе на 3600 · 2 × 16 + 8 + 4 ГБ, четыре разные планки от 2400 до 3200 — вместе на 2667 · 1 × 8 ГБ Crucial 2400 |
| ✅ **Работает** | запуск Windows · перезагрузки из Windows (с T1.1r) · четыре планки памяти · сон с T2.0: лампа мигает, будят кнопка питания и любая клавиша · на T2.1: вентилятор после сна сам возвращается к кривой (до обычных оборотов — плавно, за пару минут), GPU-Z показывает производителя Lenovo · на T2.2: Proxmox VE 9.2 четыре дня, включение и перезагрузки, включение после пропадания света, USB, сеть, DisplayPort, SATA, частота памяти вручную, окно «Состояние», F6 «Сбросить всё на заводские» · на T2.2 с видеокартой Radeon RX 6400: «Две видеокарты сразу» = «Авто» — работают обе, «Выкл» — только видеокарта · на T2.2 деление слота x16 на x8+x4+x4 через переходник: видеокарта Radeon RX 6400, NVMe Micron и Intel Optane работают одновременно, Windows видит оба накопителя |
| ⚠️ **Особенности** | на T1.1 перезагрузка из Windows зависала (исправлено в T1.1r, подтверждено) · на T1.1 на одной из плат при включении было три перезапуска подряд, а передние USB и два задних под сетевым разъёмом не работали: в памяти CMOS остались данные прежней прошивки (исправлено в T1.2, подтверждено) · до T2.0 выход из сна зависал (исправлено в T2.0, подтверждено) · на T2.0 после сна вентилятор не возвращался к кривой, GPU-Z показывал производителя Biostar, в меню бывал второй курсор мыши (исправлено в T2.1) · после обновления на T2.1 Windows один раз поставила стандартный видеодрайвер (у устройств новые коды), драйвер AMD переустановили · на T2.1 с видеокартой не было изображения, а потом компьютер перестал запускаться, пока прошивку не записали заново (исправлено в T2.2, подтверждено) · после включения деления слота у встроенной графики в Windows был код 43 ([известные проблемы](KNOWN_ISSUES.md)) |

## Ryzen 5 PRO 5655G

> Cezanne · 6 ядер / 12 потоков · встроенная Vega 7

| | |
|---|---|
| **Версии** | T2.2 |
| **Системы** | Windows 11 |
| **Память** | 2 × 8 ГБ Hynix CJR на 3600, вручную |
| ✅ **Работает** | включение и перезагрузки · USB · DisplayPort · SATA · M.2 · частота памяти вручную · окно «Состояние» · вентиляторы на FAN2 и FAN3 · Curve Optimizer −30: по словам тестера, частоты под нагрузкой не падают · «Второй разъём DisplayPort» = «HDMI» с пассивным кабелем DP→HDMI: 4K 60 Гц (YCbCr 4:2:0), HDR при 4K 30 Гц |
| ⚠️ **Особенности** | HDR при 4K 60 Гц не включился: такого формата телевизор и драйвер не предложили · на T2.2 разгон встроенной графики в меню закрыт: этой модели не было в нашем списке (открыт в T2.3, на плате ещё не проверен) |

---

# What has been tested

So far T2.3 has been tested only on a Ryzen 3 2200G under Linux. T1, T1.1, T1.1r and T1.2 are early beta versions: they stay in the
table as a record of the tests, do not install them, take T2.3.

| Processor | Family | Versions | Result |
|---|---|---|---|
| [Ryzen 5 1400](#ryzen-5-1400-1) | Summit Ridge | T2.1, T2.2 | ✅ works with a GT 630 card on T2.2 |
| [Ryzen 5 1500X](#ryzen-5-1500x-1) | Summit Ridge | T2.1, T2.2 | ✅ works with a GT 710 card on T2.2 |
| [Ryzen 5 1600](#ryzen-5-1600-1) | Summit Ridge | T2.2 | ✅ works with an RX 6400 card on T2.2, Linux, four memory sticks |
| [Ryzen 3 2200G](#ryzen-3-2200g-1) | Raven Ridge | T1, T1.1, T1.2, T2.0, T2.1, T2.2, T2.3 | ✅ works: sleep, long load, memory up to 2866; core overclock up to 3900 MHz; T2.3 tested on Linux, not in Windows yet |
| [Ryzen 5 2400G](#ryzen-5-2400g-1) | Raven Ridge | T1.1 | ✅ works, 2 × 16 GB up to 3200 |
| [Ryzen 5 2600](#ryzen-5-2600-1) | Pinnacle Ridge | T2.1, T2.2 | ✅ works, the x16 slot split into four x4 |
| [Ryzen 7 2700](#ryzen-7-2700-1) | Pinnacle Ridge | T2.2 | ✅ works with GT 710, GTX 1050 Ti and RTX 5050 cards, four memory sticks up to 3200; ⚠️ on T2.2 the menu is slow at 4K (fixed in T2.3, not tested on the board yet) |
| [Ryzen 3 3200G](#ryzen-3-3200g-1) | Picasso | T1.1 | ✅ works, memory up to 2933 |
| [Ryzen 5 3400G](#ryzen-5-3400g-1) | Picasso | T1.1 | ✅ works, sleep and power-ons |
| [Athlon PRO 300GE](#athlon-pro-300ge-1) | Picasso | T2.1, T2.2 | ✅ works, on T2.2 together with an RX 6400 card |
| [Athlon 3000G](#athlon-3000g-1) | Picasso | T2.2 | ✅ works, Windows 10; ⚠️ hung once on a restart, cause not found |
| [Ryzen 3 3100](#ryzen-3-3100-1) | Matisse | T1.1, T1.2, T2.1, T2.2 | ✅ works with a GTX 470 card on T2.2 |
| [Ryzen 3 3300X](#ryzen-3-3300x-1) | Matisse | T2.1, T2.2 | ✅ works with an RX 6400 card on T2.2; ⚠️ the x16 slot is PCIe 3.0 only |
| [Ryzen 5 3500](#ryzen-5-3500-1) | Matisse | T2.2 | ✅ works with an RTX 3070 Laptop GPU card on T2.2: sleep, four memory sticks at 2667 |
| [Ryzen 5 3600](#ryzen-5-3600-1) | Matisse | T2.2 | ✅ works with an RX 6400 card on T2.2 (checked with the test stick, not in Windows) |
| [Ryzen 3 4300GE](#ryzen-3-4300ge-1) | Renoir | T1.1r, T2.2 | ✅ works, memory up to 3200; the power limit can be raised to 65 W |
| [Ryzen 3 PRO 4350G](#ryzen-3-pro-4350g-1) | Renoir | T1.2, T2.0, T2.2 | ✅ works: sleep, four memory sticks, Resizable BAR, built-in graphics together with a card; ⚠️ PS/2 does not work |
| [Ryzen 5 4600G](#ryzen-5-4600g-1) | Renoir | T1.1, T1.2 | ✅ works: restarts, USB, four memory sticks at 3600 |
| [Ryzen 5 PRO 4650G](#ryzen-5-pro-4650g-1) | Renoir | T1.2, T2.0, T2.1, T2.2 | ✅ works: Windows and Linux, sleep, 2 × 16 GB at 3200, a card together with the built-in graphics; ⚠️ on Linux the older driver controls the processor clock |
| [Ryzen 5 5600](#ryzen-5-5600-1) | Vermeer | T2.2 | ✅ works with a GTX 1050 Ti card on T2.2: memory at 3600, long load without clock drops, sleep; ⚠️ on T2.2 the menu is slow with the card (fixed in T2.3); on Linux with the NVIDIA driver the computer may not wake up |
| [Ryzen 5 5600XT](#ryzen-5-5600xt-1) | Vermeer | T2.2 | ✅ works with an RTX 3070 Laptop GPU card on T2.2: sleep, four memory sticks at 2667, the long test without errors |
| [Ryzen 7 5700X](#ryzen-7-5700x-1) | Vermeer | T2.2 | ✅ works with an RX 6400 card, 64 GB of memory; ⚠️ with Resizable BAR on, the card stopped giving a picture |
| [Ryzen 5 5600G](#ryzen-5-5600g-1) | Cezanne | T1.1, T1.1r, T1.2, T2.0, T2.1, T2.2 | ✅ works: sleep, four memory sticks, a card together with the built-in graphics, x16 slot bifurcation |
| [Ryzen 5 PRO 5655G](#ryzen-5-pro-5655g-1) | Cezanne | T2.2 | ✅ works: memory at 3600, the second DisplayPort socket in HDMI mode (4K 60 Hz), Curve Optimizer |

## Ryzen 5 1400

> Summit Ridge · 4 cores / 8 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.1, T2.2 |
| **Systems** | Windows 11 |
| **Memory** | 2 × 4 GB, Auto |
| ✅ **Works** | on T2.2 the computer starts with a GeForce GT 630 card and the picture does not freeze |
| ⚠️ **Notes** | on T2.1 the picture froze at start with this card (fixed in T2.2, confirmed) |

## Ryzen 5 1500X

> Summit Ridge · 4 cores / 8 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.1, T2.2 |
| **Systems** | Windows, Linux (test stick) |
| **Memory** | 1 × 4 GB Micron 2400 |
| ✅ **Works** | on T2.2 a GeForce GT 710 card in the x16 slot gives a picture · test stick on T2.1: 15 starts in a row reached the system or the menu, no faults · sound (Realtek codec) · USB, 16 ports out of 16 |
| ⚠️ **Notes** | on T2.1 the card dropped off before the system started and the splash froze (fixed in T2.2, confirmed) |

## Ryzen 5 1600

> Summit Ridge · 6 cores / 12 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Linux (Fedora 45) |
| **Memory** | 4 × 8 GB Samsung M378A1K43CB2, set by hand to 2133 |
| ✅ **Works** | a Radeon RX 6400 card, picture over HDMI on the card · power-on and restarts · USB · network · SATA · manual memory speed · the Health window · 3 days of use |

## Ryzen 3 2200G

> Raven Ridge · 4 cores / 4 threads · Vega 8 graphics

| | |
|---|---|
| **Versions** | T1, T1.1, T1.2, T2.0, T2.1, T2.2, T2.3 |
| **Systems** | Windows 11, Windows 11 Pro, Linux |
| **Memory** | 2 × 8 GB DDR4-2666 (Crucial + Kingston) · 2 × 4 GB of different kinds (2666 + 2400), together at 2400 · 2 × 8 GB Goodram IRDM PRO (a DDR4-3600 kit), set by hand to 2866 and on Auto (2133) |
| ✅ **Works** | restarts, sleep, power-on by timer, over the network and after a power cut · both DisplayPort sockets · USB 3.0 · 1 Gbit/s network · SATA · sound · TPM 2.0 · fans · BIOS update from the menu · DASH: console, web page, remote power, ISO over the network |
| ✅ **New in T2.0** | updating from the menu and going back to the previous version · the boot screen with Del/F9 hints · F6 "Reset all to factory" and cancelling it · F12 screenshots · the F-key line and the F1 window with QR codes · the Health window · the Other tab · service mode · sleep and wake on Windows and Linux · DASH: power-on after the cord was out, the BIOS menu in the console · core overclock at 3900 MHz and 1.375 V · the overclock rollback after three failed starts (tested before the protection's last rework) · "Memory for graphics" at 11 GB · the new computer name · no "irq 7: nobody cared" on Linux |
| ✅ **New in T2.1** | the fan after sleep: two sleeps in a row, back on the curve after each (about 900 rpm at idle), 2616 rpm at 69 °C under load · the timer guard after sleep · Quiet: Lenovo's stock cooler at 894 rpm at idle instead of 1298 · 4-pin fans on SYS_FAN, AUX1_FAN and AUX2_FAN, AUX2's speed · 3-pin fans on CPU_FAN, SYS_FAN and AUX2_FAN are not controlled (the board is built that way) · the stall guard: a kick at full speed and the output 10 % higher · Lenovo device IDs (17AA:36C7) on Linux |
| ✅ **New in T2.2** | the boot screen without the stock BIOS digits and text · the right BIOS date in the system · F9: Windows starts at once, with no extra restart · sleep: 3 of 3 in Windows 11 and two in a row on Linux, the fan back on its curve after 3 seconds · Quiet: 878 rpm (25 %) at 32 °C · Windows 11: 51 minutes of load on all cores and the memory, 488 GB checked, no errors · memory at 2866 (16-20-20-48): two full memtest86+ passes, no errors · VGA |
| ✅ **New in T2.3** | updating from the menu with a USB stick, a clean F11 report · Linux: a 9.5-minute memory test (12.5 GB, 2 full passes), no errors · temperature: 34.5 °C at idle, 56 °C after 2 minutes of load on all cores, up to 69 °C with the memory and the processor loaded together · the fan on Auto: 1320 rpm (38 %) at 34 °C, 1912 (49 %) at 55 °C, 2884 (67 %) at 65 °C, quiet again after the load · sleep 2 of 2, the network back in 3 seconds · restarts 3 of 3 · 1 Gbit/s network, about 117 MB/s both ways · the built-in graphics and DisplayPort · the memory maker, Goodram, shown by name · **T2.3 has not been tested in Windows yet** |
| ⚠️ **Notes** | the COM port is sometimes not detected in Windows · at 4000 MHz the cores freeze at any voltage · a graphics overclock of 1200 MHz / 1.200 V froze under load · the Goodram memory did not start at 3000 with delays on Auto · DASH went silent after two sleeps on Linux until the cord was pulled ([known issues](KNOWN_ISSUES.md#known-issues)) · what has not been tested yet: see the [version history](../CHANGELOG.md) |

**Experiments**
- Restart series: 25, 10 and 100 in a row without a hang.
- Windows 11: after a restart the clocks of all cores agree (less than 1 µs apart).
- No interrupt storm from the GPIO controller in Windows (0 % interrupt time).

## Ryzen 5 2400G

> Raven Ridge · 4 cores / 8 threads · Vega 11 graphics

| | |
|---|---|
| **Versions** | T1.1 |
| **Systems** | Windows 10 |
| **Memory** | 2 × 16 GB Apacer NOX (a DDR4-3600 kit), tested at 2133 and 3200 |
| ✅ **Works** | power-on and restarts · dual-channel memory · DisplayPort · USB · network · sound · M.2 · manual memory speed · fan · a P106-100 compute card alongside the built-in graphics |
| ⚠️ **Notes** | on T1.1 processor overclocking was locked (open from T2.0, not tested on this processor) |

## Ryzen 5 2600

> Pinnacle Ridge · 6 cores / 12 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.1, T2.2 |
| **Systems** | Windows |
| **Memory** | 1 × 8 GB Crucial 2400 |
| ✅ **Works** | the x16 slot split as x4+x4+x4+x4 through an adapter: the BIOS menu sees a Radeon RX 6400 card (x4), a Micron NVMe drive (x4) and an Intel Optane (x2) at the same time · starting with a GeForce GT 1030 card |
| ⚠️ **Notes** | on T2.1 the picture froze while Windows started: the card dropped off before the system started (fixed in T2.2; not yet retested on this processor after the fix) |

## Ryzen 7 2700

> Pinnacle Ridge · 8 cores / 16 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Windows 11, Linux (test stick) |
| **Memory** | 2 × 8 GB Kingston DDR4-3200, running at 3200 · 4 × 8 GB DDR4-3200 (1.2 V): at 2933, and at 3200 only with Command rate 2T and Gear Down · 4 × 8 GB of different kinds (Kingston + Samsung) at 2667 |
| ✅ **Works** | GeForce GT 710 and GeForce RTX 5050 (low profile) cards: a picture from power-on and in Windows · a GeForce GTX 1050 Ti card (low profile): 15 minutes of load, no more than 74 °C with the case open, the slot runs as PCIe 3.0 x16 · restarts · sleep (test stick: 5 out of 5, Windows 11: 2 out of 2) · USB · network · sound · SATA · M.2 · a manual memory speed or XMP · four sticks at 3200: a night of TestMem5 without errors · Secure Boot · the test stick's long test without errors · the in-system test (z3test) with no notes |
| ⚠️ **Notes** | on T2.2 the BIOS menu picks 3840×2160 by itself on a 4K monitor and is very slow; at 1920×1080 (the resolution list in the menu) it works normally (in T2.3 the menu draws at 1920×1080 and enlarges the picture, not tested on the board yet) · on T2.2 the link to the chipset runs at 2.5 GT/s instead of 8: USB, SATA and the network behind the chipset are slower than they could be (fixed in T2.3, not tested on the board yet) · in the case the HDMI and DisplayPort plugs of the low-profile RTX 5050 hit the metal and did not go all the way in, so there was no picture (8 short beeps) · with all cores loaded the clock is about 3300 MHz, which is normal for this processor · Windows could ask to set the PIN again ([known issues](KNOWN_ISSUES.md#known-issues)) |

## Ryzen 3 3200G

> Picasso · 4 cores / 4 threads · Vega 8 graphics

| | |
|---|---|
| **Versions** | T1.1 |
| **Systems** | Windows 10 |
| **Memory** | 2 × 8 GB Crucial Ballistix DDR4-3200, running at 2933 |
| ✅ **Works** | power-on and restarts, a cold start at the first try · power-on after a power cut · USB · network · DisplayPort · SATA · M.2 · BIOS update from the menu · manual memory speed: **2933**, AMD's stated limit for this processor · three days without a hang |
| ⚠️ **Notes** | at 3200 and 1.2 V the memory does not work (this board cannot raise the memory voltage) · an AMD 16 GB stick on Nanya chips does not start ([known issues](KNOWN_ISSUES.md)) · no 144 Hz through a passive DP→HDMI adapter ([known issues](KNOWN_ISSUES.md)) |

## Ryzen 5 3400G

> Picasso · 4 cores / 8 threads · Vega 11 graphics

| | |
|---|---|
| **Versions** | T1.1 |
| **Systems** | Windows 11 |
| **Memory** | 2 × 8 GB Crucial DDR4-2400, overclocked to 2866 |
| ✅ **Works** | restarts · sleep · power-on after a power cut · USB · network · sound · DisplayPort · SATA · M.2 · manual memory speed; power-ons are steadier than with the Acer and AFOX firmware |
| ⚠️ **Notes** | on T1.1 with a manual memory speed there is one extra restart before Windows starts (fixed in T2.0, not tested on this processor) |

## Athlon PRO 300GE

> Picasso · 2 cores / 4 threads · Vega 3 graphics

| | |
|---|---|
| **Versions** | T2.1, T2.2 |
| **Systems** | Windows 10 |
| **Memory** | 1 × 8 GB Crucial 2400 |
| ✅ **Works** | built-in graphics · sound (Realtek codec and HDMI) · USB, 17 ports out of 17 · on T2.2 with a Radeon RX 6400 card: starts without restarts; with "Both graphics at once" = "Auto" both work, with "Off" the built-in graphics turns off cleanly |
| ⚠️ **Notes** | on T2.1 it restarted in a loop with a card (fixed in T2.2, confirmed) · after the card went in, the built-in graphics showed code 43; it went away after reinstalling AMD's chipset and graphics drivers |

## Athlon 3000G

> Picasso · 2 cores / 4 threads · Vega 3 graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Windows 10 |
| **Memory** | 1 × 4 GB Patriot DDR4-2666, Auto, running at 2667 |
| ✅ **Works** | Windows starts · built-in graphics, a monitor through a DisplayPort → HDMI adapter |
| ⚠️ **Notes** | once the computer hung on a restart, pulling the cord helped; the cause has not been found · a restart sometimes includes an extra one of 1–2 seconds, which is harmless ([known issues](KNOWN_ISSUES.md#known-issues)) |

## Ryzen 3 3100

> Matisse · 4 cores / 8 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T1.1, T1.2, T2.1, T2.2 |
| **Systems** | Windows |
| **Memory** | 2 × 16 GB Apacer, 2133 |
| ✅ **Works** | on T2.2 Windows starts with a GeForce GTX 470 card |
| ⚠️ **Notes** | before T2.2 the splash froze while Windows started: the card dropped off before the system started (fixed in T2.2, confirmed) |

## Ryzen 3 3300X

> Matisse · 4 cores / 8 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.1, T2.2 |
| **Systems** | Windows, Linux (test stick) |
| **Memory** | 2 × 16 GB Kingston: HyperX Fury KHX3200C16D4/16GX and FURY Beast KF3200C16D4/16GX, running at 2400 |
| ✅ **Works** | on T2.2 with a Radeon RX 6400 card: a picture from power-on (UEFI) and in the system · 15 starts in a row reached the system or the menu, no faults · sound: the system sees the Realtek codec and the card's HDMI sound · USB |
| ⚠️ **Notes** | on T2.1 the card dropped off before the system started and the splash froze (fixed in T2.2, confirmed) · the x16 slot runs at PCIe 3.0 (8 GT/s), not 4.0: that is how AMD limits processors on boards of this class (B350 chipset) · on T2.2 XMP cannot be chosen: the menu allows it only for identical sticks, and these two have different names, though both are Kingston DDR4-3200 CL16 16 GB (fixed in T2.3, not tested on this computer yet) |

## Ryzen 5 3500

> Matisse · 6 cores / 6 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Windows 11, Linux (test stick) |
| **Memory** | 4 × 4 GB: three Micron 4ATF51264AZ-2G3H1R and one A-DATA AM2P24HC4U1-B9QS (all DDR4-2400), together at 2667, set by hand |
| ✅ **Works** | on T2.2 with a GeForce RTX 3070 Laptop GPU card (a desktop card built on the mobile chip): a picture from power-on (UEFI) and in the system · power-ons and restarts · sleep: 10 of 10 on the test stick, and in Windows · USB · network · an M.2 NVMe drive · sound: the system sees the Realtek codec and the card's HDMI sound · the test stick's memory check (twice for 15 minutes) and 15 minutes of load on all cores and the memory: no errors |
| ⚠️ **Notes** | under long load the processor heated up to 94–95 °C, and the test stick stopped one long test at 95 °C; the clock held at about 3990 MHz, with no errors. In every factory fan mode the firmware runs the processor fan at full speed from 85 °C, so most likely the cooler is not enough or the thermal paste needs renewing · on T2.2 the menu shows the card as "NVIDIA 249D": it did not know the names of NVIDIA mobile chips (fixed in T2.3, not tested on the board yet) |

## Ryzen 5 3600

> Matisse · 6 cores / 12 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Linux (test stick) |
| **Memory** | 1 × 8 GB Crucial CT8G4DFS824A, 2400 |
| ✅ **Works** | on T2.2 with a Radeon RX 6400 card: a picture over HDMI from power-on (UEFI) · USB, 16 ports out of 16 · sound: the system sees the Realtek codec and the card's HDMI sound · a SATA drive · an M.2 NVMe drive (Micron 2400) · the whole test stick run with no notes |
| ⚠️ **Notes** | the network was not tested: no cable was plugged in · one computer with this processor and an Intel Arc A750 card on a slot extension does not reach the boot screen on T2.2; it was the same with other firmware, and the cause has not been found |

## Ryzen 3 4300GE

> Renoir · 4 cores / 8 threads · Vega 5 graphics

| | |
|---|---|
| **Versions** | T1.1r, T2.2 |
| **Systems** | Windows 10 |
| **Memory** | 2 × 8 GB Crucial (2666 + 2400) |
| ✅ **Works** | restarts · every USB socket · network · both DisplayPort sockets and VGA · sound and microphone front and back · M.2 NVMe (Samsung 970 EVO) |
| ⚠️ **Notes** | on T1.1r with a manual memory speed there can be an extra restart at power-on (fixed in T2.0, not tested on this processor) · under long load the processor holds 35 W, and "Own power limits (PBO)" does not change that; from T2.3 45 and 65 W are chosen in "Power mode" (not tested on the board through that item yet) |

**Experiments**
- Memory at **3000** and **3200** with timings on Auto: at 3200 that gave CL 24-23-23-52, 1T, Gear Down; memory,
  Infinity Fabric and memory controller 1:1:1 (1600 MHz), SoC voltage 0.99 V, not raised.
- Different sticks in the two channels (dual-rank 2666 and single-rank 2400): each channel got its own timings from its
  stick, CL 24-23-23 and CL 22-22-22, at a common 3200.
  AIDA64 (FPU, cache, memory) for 15 minutes and TestMem5 for 3 cycles, no errors.
- T2.2, the 65 W class in the AMD CBS menu ([how](LIMITS.md#3-processor-power-and-cooling)): Cinebench R23 on all cores 5664
  instead of 5525–5561, 3.92 GHz instead of 3.83, about 42 W instead of 35, 69 °C.

## Ryzen 3 PRO 4350G

> Renoir · 4 cores / 8 threads · Vega 6 graphics

| | |
|---|---|
| **Versions** | T1.2, T2.0, T2.2 |
| **Systems** | Windows 10, Windows 11 |
| **Memory** | 2 × 16 GB with XMP 3200 · four sticks at 3200 set by hand · 4 × 4 GB of different kinds: two Ramaxel and two Micron, all at 2400 |
| ✅ **Works** | Resizable BAR with an Intel Arc A380 card · built-in graphics together with a card (Arc A380, RX 550, on T2.2 a CMP 30HX) · test stick: memory and load without errors · on T1.2: all USB sockets, all PCIe slots, M.2 (NVMe), rear sound · on T2.0: power-on and restarts, sleep, USB, network, sound, DisplayPort, VGA, a manual memory speed, BIOS update from the menu, the F6 reset · on T2.2: power-on and restarts, sleep (test stick: 5 out of 5), power-on after a power cut, USB, DisplayPort, VGA, SATA, M.2, BIOS update from the menu, fans on FAN2 and FAN3, the F6 reset, the test stick's long test without errors |
| ⚠️ **Notes** | on T1.2 the computer did not wake from sleep (fixed in T2.0, confirmed) · the Windows loading circle touched the logo (T2.0 has a new boot screen) · on T2.2 PS/2 does not work (the socket does get power) |

## Ryzen 5 4600G

> Renoir · 6 cores / 12 threads · Vega 7 graphics

| | |
|---|---|
| **Versions** | T1.1, T1.2 |
| **Systems** | Windows 10 |
| **Memory** | 1 × 8 GB Crucial 2400 · 4 × 8 GB: two Crucial 2400 and two TeamGroup 3200, together at 3600 |
| ✅ **Works** | on T1.2: Windows starts, restarts from Windows, USB, VGA, DisplayPort, four memory sticks at 3600 |
| ⚠️ **Notes** | on T1.1 Windows slowed down after Restart (fixed in T1.1r, confirmed) · on T1.2 the computer did not wake from sleep (fixed in T2.0; confirmed on other Ryzen 4000G and 5000G, not tested on this processor) · through a passive DP→HDMI adapter the picture sometimes vanished or came with red stripes; reseating the adapter in the socket helped |

## Ryzen 5 PRO 4650G

> Renoir · 6 cores / 12 threads · Vega 7 graphics

| | |
|---|---|
| **Versions** | T1.2, T2.0, T2.1, T2.2 |
| **Systems** | Debian 13, Windows |
| **Memory** | 2 × 16 GB (Apacer + Crucial) at 3200 |
| ✅ **Works** | two days without hangs or USB drop-outs · Linux and Windows · switching boot disks · sleep and hibernation from T2.0 (the boot log shows successful wakes from sleep) · on T2.1: the fan goes back to its curve by itself after sleep, the case fans (FAN2, AUX1, AUX2) follow their curve, Quiet and a minimum for each fan · on T2.2: an RX 560 card and the built-in graphics work at the same time, sleep 5 out of 5, memory and processor load without errors (test stick), power-on after a power cut, network, sound, DisplayPort, SATA, M.2 (a WD SN740 NVMe drive), a manual memory speed, fans on FAN2 and FAN3 |
| ⚠️ **Notes** | on T1.2 Windows hung with a Western Digital NVMe drive in M.2, with SATA it did not; in T2.0 the M.2 slot clock works as in Lenovo's BIOS, whether that helps has not been tested yet · on Linux the older driver controls the processor clock (still so on T2.2), boost works · settings were sometimes not saved (fixed in T2.0) |

## Ryzen 5 5600

> Vermeer · 6 cores / 12 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Windows 11, Linux (Zorin OS 18) |
| **Memory** | 2 × 4 GB Samsung M378A5244CB0-CTD (DDR4-2666), running at 3600, set by hand |
| ✅ **Works** | on T2.2 with a GeForce GTX 1050 Ti card (low profile): a picture in the menu and in Windows, the x16 slot at PCIe 3.0 x16, the NVIDIA driver · memory at 3600: a 15-minute memory check, no errors · in a closed case with a 210 W power supply: 15 minutes of load on all cores (84–85 °C, about 4170 MHz, the clock never dropped), 15 minutes of load on the card and 10 minutes on the processor and the card together, with no overheating and no shutdowns · sleep on Linux with the memory at 3600: 13 wake-ups in a row; with the nouveau driver the computer slept for 8 hours and woke up |
| ⚠️ **Notes** | on T2.2 the menu is slow with this card: the firmware did not turn on the fast write mode for video memory (fixed in T2.3; checked on this computer with a test build, not on T2.3 itself yet) · without AMD's chipset driver package Windows shows two devices with no driver; they install from the package · on Linux with the NVIDIA 580 driver the computer may not wake up ([known issues](KNOWN_ISSUES.md#known-issues)) |

## Ryzen 5 5600XT

> Vermeer · 6 cores / 12 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Windows 11, Linux (test stick) |
| **Memory** | 4 × 4 GB: three Micron 4ATF51264AZ-2G3H1R and one A-DATA AM2P24HC4U1 (all DDR4-2400), together at 2667, set by hand |
| ✅ **Works** | on T2.2 with a GeForce RTX 3070 Laptop GPU card (a desktop card built on the mobile chip): a picture from power-on (UEFI) and in the system, the slot runs as PCIe 3.0 x16 · power-on and restarts · sleep (test stick: 5 out of 5) · USB, 16 ports out of 16 · network · an M.2 NVMe drive (SK hynix PC611) · the F6 reset · an hour of the test stick: the memory and 15 minutes of processor load, no errors |
| ⚠️ **Notes** | under load the processor holds about 4740 MHz and heats up to 86 °C: it needs a good cooler · twice Windows could not resume Fast Startup and logged an unexpected shutdown; that is not a hang, and turning Fast Startup off helps |

## Ryzen 7 5700X

> Vermeer · 8 cores / 16 threads · no built-in graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Windows |
| **Memory** | 64 GB |
| ✅ **Works** | Radeon RX 6400 and GeForce GT 710 cards · the processor fan on a custom curve: the noise is gone · Curve Optimizer −20, set with Ryzen Master |
| ⚠️ **Notes** | after the processor went in the computer restarted by itself a couple of times, which is normal · with Resizable BAR on, the RX 6400 card stopped giving a picture after two days; with it off the card works; the cause has not been found ([known issues](KNOWN_ISSUES.md#known-issues)) |

## Ryzen 5 5600G

> Cezanne · 6 cores / 12 threads · Vega 7 graphics

| | |
|---|---|
| **Versions** | T1.1, T1.1r, T1.2, T2.0, T2.1, T2.2 |
| **Systems** | Windows 10, Proxmox VE 9.2 |
| **Memory** | 4 × 8 GB, all different (two 2400, two 2666), together at 2667 · 4 × 8 GB: two Crucial 2400 and two TeamGroup 3200, together at 3600 · 2 × 16 + 8 + 4 GB, four different sticks from 2400 to 3200, together at 2667 · 1 × 8 GB Crucial 2400 |
| ✅ **Works** | Windows starts · restarts from Windows (from T1.1r) · four memory sticks · sleep from T2.0: the light blinks, the power button and any key wake it · on T2.1: the fan goes back to its curve by itself after sleep (down to its usual speed smoothly, within a couple of minutes), GPU-Z shows Lenovo as the maker · on T2.2: Proxmox VE 9.2 for four days, power-on and restarts, power-on after a power cut, USB, network, DisplayPort, SATA, a manual memory speed, the Health window, F6 "Reset everything to factory" · on T2.2 with a Radeon RX 6400 card: with "Both graphics at once" = "Auto" both work, with "Off" only the card · on T2.2 the x16 slot split as x8+x4+x4 through an adapter: a Radeon RX 6400 card, a Micron NVMe drive and an Intel Optane work at the same time, Windows sees both drives |
| ⚠️ **Notes** | on T1.1 a restart from Windows hung (fixed in T1.1r, confirmed) · on T1.1 one board restarted three times in a row at power-on, and the front USB sockets and the two rear ones under the network socket did not work: the CMOS memory held another firmware's leftovers (fixed in T1.2, confirmed) · before T2.0 waking from sleep hung (fixed in T2.0, confirmed) · on T2.0 the fan did not go back to its curve after sleep, GPU-Z showed Biostar as the maker, and a second mouse pointer sometimes showed in the menu (fixed in T2.1) · after the update to T2.1 Windows once put in its standard display driver (the devices have new IDs), AMD's driver was reinstalled · on T2.1 with a card there was no picture, and then the computer stopped starting until the firmware was written again (fixed in T2.2, confirmed) · after the slot was split, the built-in graphics showed code 43 in Windows ([known issues](KNOWN_ISSUES.md)) |

## Ryzen 5 PRO 5655G

> Cezanne · 6 cores / 12 threads · Vega 7 graphics

| | |
|---|---|
| **Versions** | T2.2 |
| **Systems** | Windows 11 |
| **Memory** | 2 × 8 GB Hynix CJR at 3600, set by hand |
| ✅ **Works** | power-on and restarts · USB · DisplayPort · SATA · M.2 · a manual memory speed · the Health window · fans on FAN2 and FAN3 · Curve Optimizer −30: the tester says the clocks hold under load · "Second DisplayPort socket" = "HDMI" with a passive DP→HDMI cable: 4K 60 Hz (YCbCr 4:2:0), HDR at 4K 30 Hz |
| ⚠️ **Notes** | HDR did not turn on at 4K 60 Hz: the TV and the driver did not offer such a format · on T2.2 overclocking the built-in graphics is closed in the menu: this model was missing from our list (open in T2.3, not tested on the board yet) |
