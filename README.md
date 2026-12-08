# SwitchLamp

The smallest IOExtended example connects one switch to one lamp by direct actor reference. A second lamp lets you check which recipient actually received the signal.

**Unreal Engine 5.8.4 · IOExtended 0.4.0** · [Plugin](https://github.com/hutler/IOExtended) · [По-русски](#по-русски)

## Open the project

1. Clone or download this repository. Install **Unreal Engine 5.8.4** and its C++ toolchain. On Windows, use Visual Studio 2022 with **Game development with C++**.
2. Download the matching plugin source and extract it next to `IOExtendedDemo.uproject` so that the descriptor is at `Plugins/IOExtended/IOExtended.uplugin`. [Plugin source ZIP](https://github.com/hutler/IOExtended/releases/download/v0.4.0/IOExtended-0.4.0-Source.zip)
3. Open `IOExtendedDemo.uproject` and allow Unreal to build the C++ modules. The editor opens `/Game/Maps/SwitchLamp` automatically.

## Try it

1. Start **Play In Editor**. Both lamps are lit.
2. Press **E**. **Lamp - linked** goes dark. **Lamp - control** stays lit.
3. Stop PIE and select the switch. In **Window → IOExtended → Outputs**, inspect `OnPressed`: the row uses **Direct actor** and points to the linked lamp’s `TurnOff` input.
4. Select the linked lamp and open **Inputs** to inspect its incoming connection. To try it from the receiver’s perspective in PIE, open **Window → IOExtended Trace** and filter for `TurnOff`.

## Verify in the editor

Enter `Automation RunTests IOExtended.PIE.SwitchLamp` in the Output Log. View the result in **Tools → Test Automation**.

## По-русски

Откройте проект в UE 5.8.4 с установленным набором инструментов C++. Распакуйте исходники плагина версии 0.4.0 в папку `Plugins` рядом с `.uproject`. При первом открытии согласитесь на сборку модулей.

Клавиша **E** гасит лампу **Lamp - linked**. Контрольная лампа остаётся включённой. После остановки PIE выберите выключатель, откройте **Window → IOExtended → Outputs** и посмотрите, какой актор указан в поле **Direct actor**.

[MIT license](LICENSE) · [IOExtended documentation](https://github.com/hutler/IOExtended/tree/main/docs)
