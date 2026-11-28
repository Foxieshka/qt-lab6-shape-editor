# ShapeEditor — графический редактор (QPainter, paintEvent, события мыши)

Лабораторная работа №6 по дисциплине «Основы кроссплатформенного программирования».

Приложение демонстрирует пользовательское рисование в Qt: холст `DrawingCanvas`
наследует `QWidget`, переопределяет `paintEvent()` и воспроизводит картинку из
списка фигур через `QPainter` (`QPen`, `QBrush`, `QColor`, Antialiasing).
События мыши (`mousePressEvent` / `mouseMoveEvent` / `mouseReleaseEvent`)
добавляют фигуры в данные и вызывают `update()`; ни одного прямого вызова
`paintEvent()` и ни одного `repaint()` в коде нет.

## Требования

* Qt 5.15 или Qt 6.x (модуль `widgets`);
* компилятор с поддержкой C++17 (MSVC 2019/2022, MinGW, GCC, Clang);
* qmake (входит в Qt).

## Сборка

### Qt Creator

1. `File → Open File or Project…` → выбрать `ShapeEditor.pro`.
2. Выбрать комплект (kit) с Qt и C++17.
3. `Build → Clean All`, затем `Build → Rebuild All` (или `Ctrl+B`).

### Командная строка (Windows, MSVC)

```bat
call "C:\Qt\6.8.3\msvc2022_64\bin\qmake.exe" ShapeEditor.pro
nmake
```

### Командная строка (Linux/macOS, GCC/Clang)

```sh
qmake ShapeEditor.pro
make -j4
```

## Запуск

```bat
build\ShapeEditor.exe      :: Windows
./ShapeEditor              :: Linux/macOS
```

В `.pro` включён `CONFIG += c++17 console`: журнал `qDebug()` печатается в
консоль рядом с окном (`[CREATE]`, `[INIT]`, `[TOOL]`, `[COLOR]`, `[MOUSE]`,
`[PAINT]`, `[AA]`, `[CLEAR]`).

## Управление

| Элемент | Действие |
|---|---|
| Зажать ЛКМ на холсте и провести | рисование фигуры выбранным инструментом; во время протяжки видна «резиновая нить» |
| «Линия» / «Прямоугольник» / «Эллипс» | выбор инструмента (три кнопки-тумблера) |
| Цветные квадраты | выбор текущего цвета контура и заливки (`#000000`, `#e74c3c`, `#2ecc71`, `#3498db`) |
| «Сглаживание (Antialiasing)» | включение/выключение `QPainter::Antialiasing`; сразу вызывает `update()` |
| «Очистить» | очистка списка фигур (сигнал `shapesChanged(0)`) |
| Строка статуса | инструмент, цвет, число фигур, состояние AA |

Цвет и инструмент копируются в фигуру в момент нажатия, поэтому смена
текущего цвета не перекрашивает уже нарисованное.

## Пример журнала

```
[CREATE] DrawingCanvas
[INIT] редактор готов: рисуйте ЛКМ, инструмент и цвет - на панели
[PAINT] фигур: 0  | AA: true
[MOUSE] press в QPoint(50,70) tool: 0
[MOUSE] release в QPoint(330,190) | фигур в списке: 1
[PAINT] фигур: 1  | AA: true
[TOOL] инструмент: 1
[COLOR] цвет: "#e74c3c"
[MOUSE] press в QPoint(70,230) tool: 1
[MOUSE] release в QPoint(300,360) | фигур в списке: 2
[PAINT] фигур: 2  | AA: true
[MOUSE] press в QPoint(100,430) tool: 0
[PAINT] фигур: 3 + резина | AA: true
[MOUSE] release в QPoint(380,470) | фигур в списке: 4
[AA] сглаживание: false
[PAINT] фигур: 4  | AA: false
[CLEAR] холст очищен
[PAINT] фигур: 0  | AA: true
```

## Структура проекта

```
shape-editor/
├── .gitignore
├── README.md
├── ShapeEditor.pro
├── main.cpp
├── shape.h
├── drawingcanvas.h
├── drawingcanvas.cpp
├── mainwindow.h
└── mainwindow.cpp
```

## Замечания

* `QPainter` создаётся **только** локально внутри `paintEvent()` и живёт один
  вызов. Хранить его полем класса или рисовать из обработчика мыши нельзя:
  поверхность в этот момент недоступна, Qt пишет в лог
  `QPainter::begin: Paint device returned engine == 0` / «already active».
* Обработчики мыши меняют только данные (`m_shapes`, `m_current`) и вызывают
  `update()`; картина на экране — функция от данных, поэтому при перекрытии
  окна она восстанавливается сама.
* `QRect(s.start, s.end).normalized()` нужен, чтобы фигура не «выворачивалась»
  при протяжке влево-вверх (иначе у прямоугольника отрицательные размеры).
* `QMouseEvent::position().toPoint()` — Qt 6-корректный способ взять
  координаты без предупреждений компилятора (`pos()` устарел).
* `Q_OBJECT` у холста появился только вместе с сигналом `shapesChanged(int)`;
  переопределение `paintEvent` и `mouse*` макроса не требует.

## Репозиторий

https://github.com/Foxieshka/qt-lab6-shape-editor
