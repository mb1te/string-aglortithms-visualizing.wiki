### Элементы класса AnimatedObject

Конструктор (просто вызываем инициализацию):

<details>

<summary>Код</summary>

```js
constructor() {
    this.init();
}
```

</details>

Инициализируем параметры объекта:

<details>

<summary>Код</summary>

```js
init(){
    this.backgroundColor = "#FFFFFF";
    this.foregroundColor = "#000000";
    this.highlighted = false;
    this.objectID = -1;
    this.layer = 0;
    this.addedToScene = true;
    this.label = "";
    this.labelColor = "#000000";
    this.alpha = 1.0;
    this.x = 0;
    this.y = 0;
    this.minHeightDiff = 3;
    this.range = 5;
}
```

</details>

Задаем цвет переднего плана и цвет фона:

<details>

<summary>Код</summary>

```js
setBackgroundColor(newColor) {
    this.backgroundColor = newColor;
}

setForegroundColor(newColor) {
    this.foregroundColor = newColor;
    this.labelColor = newColor;
}
```

</details>

Автор кода больной ублюдок, сделал методы для задания и получения `null`:

<details>

<summary>Код</summary>

```js
setNull() {}

getNull() {
    return false;
}
```

</details>

Получение и задание прозрачности:

<details>

<summary>Код</summary>

```js
setAlpha(newAlpha) {
    this.alpha = newAlpha;
}

getAlpha() {
    return this.alpha;
}
```

</details>

Получение и задание выделения:

<details>

<summary>Код</summary>

```js
getHighlight() {
    return this.highlighted;
}

setHighlight(value) {
    this.highlighted = value;
}
```

</details>

Получение и задание ширины (переопределено в потомках):

<details>

<summary>Код</summary>

```js
getWidth() {
    return 0;
}

setWidth(newWidth) {}
```

</details>

Получение координат центра:

<details>

<summary>Код</summary>

```js
centerX() {
    return this.x;
}

centerY() {
    return this.y;
}
```

</details>

Выравнивание объекта:

<details>

<summary>Код</summary>

```js
alignLeft(otherObject) {
    this.y = otherObject.centerY();
    this.y = otherObject.right() + this.getWidth() / 2;
}

alignRight(otherObject) {
    this.y = otherObject.centerY();
    this.y = otherObject.left() - this.getWidth() / 2;
}

alignTop(otherObject) {
    this.x = otherObject.centerX();
    this.y = otherObject.top() - this.getWidth() / 2;
}

alignBottom(otherObject) {
    this.x = otherObject.centerX();
    this.y = otherObject.bottom() + this.getWidth() / 2;
}
```

</details>

Находим ближайшую точку из `[left, right, top, bottom]`:

<details>

<summary>Код</summary>

```js
getClosestCardinalPoint(fromX, fromY) {
    let xDelta, yDelta, xPos, yPos;

    if (fromX < this.left()) {
        xDelta = this.left() - fromX;
        xPos = this.left();
    } else if (fromX > this.right()) {
        xDelta = fromX - this.right();
        xPos = this.right();
    } else {
        xDelta = 0;
        xPos = this.centerX();
    }

    if (fromY < this.top()) {
        yDelta = this.top() - fromY;
        yPos = this.top();
    } else if (fromY > this.bottom()) {
        yDelta = fromY - this.bottom();
        yPos = this.bottom();
    } else {
        yDelta = 0;
        yPos = this.centerY();
    }

    if (yDelta > xDelta) xPos = this.centerX();
    else yPos  = this.centerY();

    return [xPos, yPos];
}
```

</details>

Получение типа выравнивания (переопределено в потомках):

<details>

<summary>Код</summary>

```js
centered() {
    return false;
}
```

</details>

Мигание выделения:

<details>

<summary>Код</summary>

```js
pulseHighlight(frameNum) {
    if (this.highlighted) {
        const frameMod = frameNum / 7.0;
        const delta  = Math.abs((frameMod) % (2 * this.range  - 2) - this.range + 1);
        this.highlightDiff =  delta + this.minHeightDiff;
    }
}
```

</details>

Получаем координаты объекта (переопределено в потомках):

<details>

<summary>Код</summary>

```js
getTailPointerAttachPos(fromX, fromY, anchorPoint) {
    return [this.x, this.y];
}

getHeadPointerAttachPos(fromX, fromY) {
    return [this.x, this.y];
}
```

</details>

Получаем id объекта:

<details>

<summary>Код</summary>

```js
identifier() {
    return this.objectID;
}
```

</details>

Получаем и задаем текст и его цвет:

<details>

<summary>Код</summary>

```js
getText(index) {
    return this.label;
}

setText(newText, textIndex) {
    this.label = newText;
}

getTextColor(textIndex) {
    return this.labelColor
}

setTextColor(color, textIndex) {
    this.labelColor = color;
}
```