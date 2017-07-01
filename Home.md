# driver_si4463 wiki

## Ссылки для скачивания софта
1. [EZRadio Software](http://www.silabs.com/support/resources.ct-software.p-wireless_proprietary_ezradio). Также доступна страница с актульным софтом [Wireless Development Suite](http://www.silabs.com/products/development-tools/software/wireless-development-suite)
2. [SW4STM32](http://www.openstm32.org/Downloading+the+System+Workbench+for+STM32+installer) (необходима регистрация)
3. [STM32 CubeMX](http://www.st.com/en/development-tools/stm32cubemx.html) (необходима регистрация)

## Распиновка модуля Si4463
Пины модуля нумеруются против часовой стрелки. Первый пин находится справа вверху.
1. GND
2. SDN
3. GPIO3
4. GPIO2
5. nSEL
6. MOSI
7. MISO
8. SCK
9. IRQ
10. GPIO1
11. GPIO0
12. VCC

## Соответствие пинов отладки STM32
Формат записи - [Функция] <-> [Пин STM32]
* SPI1_MISO <-> PA6
* SPI1_MOSI <-> PA7
* SPI1_SCK <-> PA5
* SPI1_NSS <-> PA4
* nIRQ <-> PB0
* nSEL <-> PB1
* USART1_RX <-> PA10
* USART1_TX <-> PA9
* LED_ONBOARD <-> PC13