## Описание:

Создание контекста окна Device и интерфейса (ООП).

## Функция:

`InterfaceCreate(hWnd.l, device.l = Device::#DEVICE_GDI, begun.l = 1, AlphaFormat.l = 32, fps.l = 30, layred.l = 0, *hDevice.Device::Device = 0)`

**Параметры**

hWnd.l  - Handle Window

device.l - Константы типа device

**#DEVICE_GDI** - Используется для отрисовки библиотека GDIPlus (GDI+)

**#DEVICE_D3D9** - Используется для отрисовки библиотека D3D9 (DirectX9)

**#DEVICE_NONE**  - Пустой контекст

begun.l - Отрисовка с момента создания, переменная может иметь значения 0 или 1 [ не используется ]

AlphaFormat.l - Формат изображения в битности (8, 16, 24, 32)

fps.l - Кол-во кадров в секунду для отрисовки, не рекомендуется ставить больше обновления монитора.

layred.l - Использование #WS_EX_LAYERED для отрисовки в окно.

*hDevice.Device - Контекст окна *Device. (Применяется для содания дополнительного Device)

*hDevice.Device - Контекст окна *Device. - [Create]

## Пример
`Отсутсвует`