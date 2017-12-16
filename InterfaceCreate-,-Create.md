## Описание:

Создание контекста окна Device и интерфейса (ООП).

## Функция:

`InterfaceCreate(hWnd.l, device.l = Device::#DEVICE_GDI, begun.l = 1, AlphaFormat.l = 32, fps.l = 30, layred.l = 0, *hDevice.Device::Device = 0)`

**Параметры**

_hWnd.l_  - Handle Window;

_device.l_ - Константы типа device; 
    **#DEVICE_GDI** - Используется для отрисовки библиотека GDIPlus (GDI+)