# driver_si4463 wiki

Данная вики посвящена проекту ***driver_si4463***, реализующему драйвер Si4463 для микроконтроллеров STM32. С минимальными изменениями данный драйвер может быть портирован на другие платформы.

## Используемые модули в тестовом проекте
1. Модуль Si4463
2. Отладочная плата STM32

## Ссылки для скачивания софта
1. [EZRadio Software](http://www.silabs.com/support/resources.ct-software.p-wireless_proprietary_ezradio). Также доступна страница с актульным софтом [Wireless Development Suite](http://www.silabs.com/products/development-tools/software/wireless-development-suite)
2. [SW4STM32](http://www.openstm32.org/Downloading+the+System+Workbench+for+STM32+installer) (необходима регистрация)
3. [STM32 CubeMX](http://www.st.com/en/development-tools/stm32cubemx.html) (необходима регистрация)

## Модуль Si4463
1. [Ссылка на продавца модуля](https://ru.aliexpress.com/item/2PC-Lot-Original-CDSENET-SI4463-E10-433MD-TH-433MHz-20dBm-Long-Range-1-8km-Wireless-Trasceiver/32800582627.html?spm=2114.13010608.0.0.CEgrgp)
1. [Ссылка на скачивание даташита на модуль](http://www.cdebyte.com/en/product-view-news.aspx?id=118)
1. [Даташит Si4463](https://www.silabs.com/documents/public/data-sheets/Si4464-63-61-60.pdf)
1. [API Si4xxx](http://www.silabs.com/documents/public/application-notes/EZRadioPRO_REVB1_API.zip)
1. [Описание API Si4463](http://community.silabs.com/mgrfq63796/attachments/mgrfq63796/BluetoothandWiFi/8086/1/Si446X%20API%20DESCRIPTIONS.pdf)
1. [Руководство разработчика Si4463](http://www.silabs.com/documents/public/application-notes/AN633.pdf)
1. [Si4463 Programmer's Guide](http://d1.amobbs.com/bbs_upload782111/files_52/ourdev_719804UMAFBO.pdf)
1. [SI4463 Mathching RX](http://xhl.com.cn/upfile/Image/2012/3/20120324095839.pdf)
1. [Packet Handled Operation](http://www.silabs.com/documents/public/application-notes/AN626.pdf)

### Характеристики модуля Si4463
* Питание - 3.3 В
* Частота кварца - 26 МГц
* Диапазон частот - 433 МГц
* Ревизия трансивера - 1B

### Распиновка модуля Si4463
Пины модуля нумеруются против часовой стрелки. Первый пин находится справа вверху.
1. GND
2. SDN
3. GPIO3
4. GPIO2
5. nSEL
6. MOSI
7. MISO
8. SCK
9. nIRQ
10. GPIO1. По умолчанию данный пин является CTS
11. GPIO0
12. VCC

## Отладочная плата STM32
1. [Ссылка на продавца отладочной платы](https://ru.aliexpress.com/item/Cortex-M3-STM32F103C8T6-STM32-Development-Board-w-SWD-Socket-ST-LINK-V2-Programmer-Emulator/32495902134.html?spm=2114.13010608.0.0.LjvIbx)
1. *Даташит на плату не обнаружен*
1. [Даташит на микроконтроллер STM32F103C8T6](http://www.st.com/content/ccc/resource/technical/document/datasheet/33/d4/6f/1d/df/0b/4c/6d/CD00161566.pdf/files/CD00161566.pdf/jcr:content/translations/en.CD00161566.pdf)
1. [Описание HAL STM32F10x](http://www.st.com/content/ccc/resource/technical/document/user_manual/72/52/cc/53/05/e3/4c/98/DM00154093.pdf/files/DM00154093.pdf/jcr:content/translations/en.DM00154093.pdf)

### Характеристики отладочной платы STM32
* Модель микроконтроллера -  STM32F103C8Tx
* Питание - 3.3 В
* Частота кварца - 8 МГц

## Соответствие пинов тестового проекта
Формат записи - [Функция] <-> [Пин STM32]
* SPI1_MISO <-> PA6
* SPI1_MOSI <-> PA7
* SPI1_SCK <-> PA5
* SI4463_nIRQ <-> PB0
* SI_4463_nSEL <-> PB1
* SI_4463_CTS(GPIO1) <-> PA2
* SI_4463_SHUTDOWN <-> PA3
* USART1_RX <-> PA10
* USART1_TX <-> PA9
* LED_ONBOARD <-> PC13

## Интеграция драйвера в проект

Драйвер состоит из 3-х файлов:

* ***driver_si4463.c***

* ***driver_si4463.h***

* ***radio_config_Si4463.h*** - заголовочный файл, генерируемый WDS.

### Последовательность интеграции модуля Si4463 и его драйвера

### 1. Физическое подключение модуля

Подключить модуль к микроконтроллеру, используя следующие пины:

* ***MISO***

* ***MOSI***

* ***SCK***

* ***nSEL***

* ***nIRQ*** - пин генерации прерываний.

* ***SHUTDOWN*** - пин выключения Si4463. Используется также и для хардварного резета.

* ***CTS*** (по умолчанию выводится на GPIO1) - используется для получения статуса исполнения команды. Реализовать работу без поллинга данного пина не получится в виду того, что модуль очень критичен к таймингам.

### 2. Генерация конфигурации с помощью WDS

С помощью WDS сгенерировать конфигурационный файл, соответствующий вашей задаче.

Основные параметры модуля Si4463, используемые в демо-проекте, которые необходимо знать при генерации конфигурационного файла:

* Версия кристалла - Si4463 B1

* Высокочастотный кварц - 26 МГц, настройки генератора оставляет без изменений (нагрузочные конденсаторы и т.д.)

* Диапазон рабочих частот - 400-500 МГц.

После этого сохранить файл с помощью кнопки в нижнем правом углу "Save custom header file" в каталог, где находится заголовочный файл "si4463_driver.h", не изменяя имени по умолчанию - ***radio_config_Si4463.h***

### 3. Имплементация функций для драйвера

Для драйвера необходимо реализовать ряд функций для его работы со следующими сигнатурами (имена функций могут быть изменены):

* `bool SI4463_IsCTS(void)` - функция проверки статуса пина ***CTS***. Должна возвращать `true` в случае, если на пине ***CTS*** разрешающий сигнал (если по умолчанию используется GPIO1, то это - поллинг высокого уровня).

* `void SI4463_WriteRead(uint8_t * pTxData, uint8_t * pRxData, uint16_t sizeTxData)` - передача по SPI, к которому подключен Si4463 массива `pTxData` длиной `sizeTxData` с возвратом считанного с линии в `pRxData`.

* `void SI4463_Select(void)` - выбор Si4463 на линии SPI. Реализуется притяжкой линии ***nSEL*** к земле.

* `void SI4463_Deselect(void)` - отмена выбора Si4463 на линии SPI. Реализуется притяжкой линии ***nSEL*** к питанию.

* `void SI4463_SetShutdown(void)` - установка Si4463 в состояние *Shutdown*. Реализуется подтяжкой линии ***SHUTDOWN*** к питанию.

* `void SI4463_ClearShutdown(void)` - вывод Si4463 из состояния *Shutdown*. Реализуется притяжкой линии ***SHUTDOWN*** к земле.

* `void DelayMS(uint32_t ms)` - задержка в миллисекундах. Обычно такая функция есть в HAL для выбранного микроконтроллера.

### 4. Инициализация драйвера

Перед стартом работы с драйвером необходимо провести его инициализацию функцией `void SI4463_Init(si4463_t * si4463)`:

```C
/* Create sctructure var for Si4463 */
si4463_t si4463;

...

/* Assign functions */
si4463.IsCTS = SI4463_IsCTS;
si4463.WriteRead = SI4463_WriteRead;
si4463.Select = SI4463_Select;
si4463.Deselect = SI4463_Deselect;
si4463.SetShutdown = SI4463_SetShutdown;
si4463.ClearShutdown = SI4463_ClearShutdown;
si4463.DelayMs = HAL_Delay;

/* Init */
SI4463_Init(&si4463);
```

Обычно переменная `si4463` должна быть в глобальной области видимости для удобства работы с драйвером.

**На время инициализации Si4463 нужно отключить прерывания по пину nIRQ модуля или включить прерывание после инициализации с последующим вызовом** `SI4463_ClearAllInterrupts()`

### 5. Si4463 - реализация передачи данных

Передача пакета данных происходит с помощью функции `SI4463_Transmit(&si4463, outgoingBuffer, RADIO_CONFIGURATION_DATA_RADIO_PACKET_LENGTH);`, где:

* `&si4463` - адрес инициализированной переменной типа `si4463_t`.

* `outgoingBuffer` - массив `uint8_t outgoingBuffer[RADIO_CONFIGURATION_DATA_RADIO_PACKET_LENGTH];`

* `RADIO_CONFIGURATION_DATA_RADIO_PACKET_LENGTH` - литерал, определяющий длину пакета. Задается в файле ***radio_config_Si4463.h***, генерируемом WDS, поэтому имя его и не изменено на более короткое. В демо проекте равен `7`.

### 6. Si4463 - реализация приема данных

Для начала приема необходимо очистить буфер приема и перевести Si4463 в режим приема:

```C
/* Clear RX FIFO before starting RX packets */
SI4463_ClearRxFifo(&si4463);
/* Start RX mode.
* SI4463_StartRx() put a chip in non-armed mode in cases:
* - successfully receive a packet;
* - invoked RX_TIMEOUT;
* - invalid receive.
* For receiveing next packet you have to invoke SI4463_StartRx() again!*/
SI4463_StartRx(&si4463, false, false, false);
```

Функция `void SI4463_StartRx(si4463_t * si4463, bool goToRxAfterTimeout, bool goToRxAfterValid, bool goToRxAfterInvalid)` только переводит Si4463 в режим приема без получения фактических данных. Для получения данных необходимо получать прерывание *PacketRx* и внутри его обработчика проводить следующие инсинуации:

```C
SI4463_ReadRxFifo(&si4463, incomingBuffer, RADIO_CONFIGURATION_DATA_RADIO_PACKET_LENGTH);
SI4463_ClearRxFifo(&si4463);
```

где: 

* `&si4463` - адрес инициализированной переменной типа `si4463_t`.

* `icnomingBuffer` - массив `uint8_t outgoingBuffer[RADIO_CONFIGURATION_DATA_RADIO_PACKET_LENGTH];`, куда записывается принятый пакет

* `RADIO_CONFIGURATION_DATA_RADIO_PACKET_LENGTH` - литерал, определяющий длину пакета. Задается в файле ***radio_config_Si4463.h***, генерируемом WDS, поэтому имя его и не изменено на более короткое. В демо проекте равен `7`.

### 7. Переключение между режимами работы

Обычно Si4463 конфигурируется таким образом, чтобы после получения/передачи пакета, он переходит в состояние *STANDBY*, т.е. режим приема/передачи нужно активировать заново, для чего и служат функции ```SI4463_StartRx``` и ```SI4463_StartTx```

### 8. Обработка прерываний

В вашем проекте также необходимо реализовать обработчик прерывания пина ***nIRQ***. 

** Прерывания, вызывающие подтяжку пина nIRQ настраиваются в WDS ** 

Логика работы с прерываниями следующая:

1. Чтение прерываний с помощью функции ```void SI4463_GetInterrupts(si4463_t * si4463)```

2. Обработка каждого прерывания. Состояния считанных прерываний хранятся внутри переменной типа `si4463_t` (см. ниже)

3. Очистка всех прерываний с помощью функции `void SI4463_ClearAllInterrupts(si4463_t * si4463)`

Пример обработки прерываний:

```C
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
  /* Prevent unused argument(s) compilation warning */
  UNUSED(GPIO_Pin);

  /* Clear incoming buffer */
  memset(incomingBuffer, 0x00, RADIO_CONFIGURATION_DATA_RADIO_PACKET_LENGTH);

  /* Get interrupts and work with it */
  SI4463_GetInterrupts(&si4463);

  /* Handling PH interrupts */
  if (si4463.interrupts.filterMatch)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.filterMatch = false;
  }
  if (si4463.interrupts.filterMiss)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.filterMiss = false;
  }
  if (si4463.interrupts.packetSent)
  {
	  /* Handling this interrupt here */
	  /* Clear TX FIFO */
	  SI4463_ClearTxFifo(&si4463);

	  /* Re-arm StartRX */
	  SI4463_StartRx(&si4463, false, false, false);

	  /*Toggle led for indication*/
	  HAL_GPIO_TogglePin(LED_ONBOARD_GPIO_Port, LED_ONBOARD_Pin);

	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.packetSent = false;
  }
  if (si4463.interrupts.packetRx)
  {
	  /* Handling this interrupt here */
	  /* Get FIFO data */
	  SI4463_ReadRxFifo(&si4463, incomingBuffer, RADIO_CONFIGURATION_DATA_RADIO_PACKET_LENGTH);
	  /* Clear RX FIFO */
	  SI4463_ClearRxFifo(&si4463);

	  /* Start RX again.
	   * It need because after successful receive a packet the chip change
	   * state to READY.
	   * There is re-armed mode for StartRx but it not correctly working */
	  SI4463_StartRx(&si4463, false, false, false);

	  /*Toggle led for indication*/
	  HAL_GPIO_TogglePin(LED_ONBOARD_GPIO_Port, LED_ONBOARD_Pin);

	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.packetRx = false;
  }
  if (si4463.interrupts.crcError)
  {
	  /* Handling this interrupt here */

	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.crcError = false;
  }
  if (si4463.interrupts.txFifoAlmostEmpty)
  {
	  /* Handling this interrupt here */

	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.txFifoAlmostEmpty = false;
  }
  if (si4463.interrupts.rxFifoAlmostFull)
  {
	  /* Handling this interrupt here */

	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.rxFifoAlmostFull = false;
  }

  /* Handling Modem interrupts */
  if (si4463.interrupts.postambleDetect)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.postambleDetect = false;
  }
  if (si4463.interrupts.invalidSync)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.invalidSync = false;
  }
  if (si4463.interrupts.rssiJump)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.rssiJump = false;
  }
  if (si4463.interrupts.rssi)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.rssi = false;
  }
  if (si4463.interrupts.invalidPreamble)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.invalidPreamble = false;
  }
  if (si4463.interrupts.preambleDetect)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.preambleDetect = false;
  }
  if (si4463.interrupts.syncDetect)
  {
	  /* Handling this interrupt here */
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.syncDetect = false;
  }

  /* Handling Chip interrupts */
  if (si4463.interrupts.cal)
  {
	  /* Handling this interrupt here */
	  SI4463_GetChipStatus(&si4463);
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.cal = false;
  }
  if (si4463.interrupts.fifoUnderflowOverflowError)
  {
	  /* Handling this interrupt here */
	  /* Clear RX FIFO */
	  SI4463_ClearRxFifo(&si4463);
	  /* Claer Chip Status errors if exists */
	  SI4463_GetChipStatus(&si4463);
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.fifoUnderflowOverflowError = false;
  }
  if (si4463.interrupts.stateChange)
  {
	  /* Handling this interrupt here */
	  SI4463_GetChipStatus(&si4463);
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.stateChange = false;
  }
  if (si4463.interrupts.cmdError)
  {
	  /* Handling this interrupt here */
	  SI4463_GetChipStatus(&si4463);
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.stateChange = false;
  }
  if (si4463.interrupts.chipReady)
  {
	  /* Handling this interrupt here */
	  SI4463_GetChipStatus(&si4463);
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.chipReady = false;
  }
  if (si4463.interrupts.lowBatt)
  {
	  /* Handling this interrupt here */
	  SI4463_GetChipStatus(&si4463);
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.lowBatt = false;
  }
  if (si4463.interrupts.wut)
  {
	  /* Handling this interrupt here */
	  SI4463_GetChipStatus(&si4463);
	  /* Following instruction only for add breakpoints. May be deleted */
	  si4463.interrupts.wut = false;
  }

  /* Clear All interrupts before exit */
  SI4463_ClearAllInterrupts(&si4463);
}
```

## Errata
* При генерации проекта из STM32CubeMX, нельзя выбрать генерацию прерывания пина по заднему фронту (FALLING). Таким образом для всех пинов с генерацией прерывания по падающему фронту необходимо вручную заменить ***RISING*** на ***FALLING***

* При подключенном отладчике возможна приостановка модулем приема/передачи. Лечится отсоединением/присоединением отладчика к порту USB. Индикатором является зеленый светодиод на отладчике - если он горит постоянно, то все ОК.
