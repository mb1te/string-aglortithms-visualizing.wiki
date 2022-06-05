### Элементы класса UndoDeleteCircle (отмена удаления круга)

Конструктор (id, центр, цвета):

<details>

<summary>Код</summary>

```js
constructor(id, lab, x, y, foregroundColor, backgroundColor, l) {
    super();

    this.objectID = id;
    this.posX = x;
    this.posY = y;
    this.nodeLabel = lab;
    this.fgColor = foregroundColor;
    this.bgColor = backgroundColor;
    this.layer = l;
}
```

</details>

Отменяем начальный шаг:

<details>

<summary>Код</summary>

```js
undoInitialStep(world) {
    world.addCircleObject(this.objectID, this.nodeLabel);
    world.setNodePosition(this.objectID, this.posX, this.posY);
    world.setForegroundColor(this.objectID, this.fgColor);
    world.setBackgroundColor(this.objectID, this.bgColor);
    world.setLayer(this.objectID, this.layer);
}
```

</details>

### Элементы класса AnimatedCircle

Конструктор (id и подпись):

<details>

<summary>Код</summary>

```js
constructor(objectID, objectLabel) {
    super();
    this.objectID = objectID;
    this.label = objectLabel;
    this.radius = 30;
    this.thickness = 3;
    this.x = 0;
    this.y = 0;
    this.alpha = 1.0;
    this.addedToScene = true;
}
```

</details>

Получение координат круга:

<details>

<summary>Код</summary>

```js
getTailPointerAttachPos(fromX, fromY, anchorPoint) {
    return this.getHeadPointerAttachPos(fromX, fromY);	
}

getHeadPointerAttachPos(fromX, fromY) {
    let xVec = fromX - this.x;
    let yVec = fromY - this.y;
    let len  = Math.sqrt(xVec * xVec + yVec*yVec);
    if (len == 0) {
        return [this.x, this.y];
    }
    return [this.x+(xVec/len)*(this.radius), this.y +(yVec/len)*(this.radius)];
}
```

</details>

Получение и задание радиуса:

<details>

<summary>Код</summary>

```js
getWidth() {
    return this.radius * 2;
}

setWidth(newWidth) {
    this.radius = newWidth / 2;
}
```

</details>

Отрисовка круга:

<details>

<summary>Код</summary>

```js
draw(ctx) {
    ctx.globalAlpha = this.alpha;

    if (this.highlighted) {
        ctx.fillStyle = "#ff0000";
        ctx.beginPath();
        ctx.arc(this.x,this.y,this.radius + this.highlightDiff,0,Math.PI*2, true);
        ctx.closePath();
        ctx.fill();
    }
    
    ctx.fillStyle = this.backgroundColor;
    ctx.strokeStyle = this.foregroundColor;
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.arc(this.x,this.y,this.radius,0,Math.PI*2, true);
    ctx.closePath();
    ctx.fill();
    ctx.stroke();
    ctx.textAlign = 'center';
    ctx.font = '24px sans-serif';
    ctx.textBaseline   = 'middle'; 
    ctx.lineWidth = 1;
    ctx.fillStyle = this.foregroundColor;
    
    let strList = this.label.split("\n");
    if (strList.length == 1) {
        ctx.fillText(this.label, this.x, this.y); 		
    } else if (strList.length % 2 == 0) {
        let mid = strList.length / 2;
        for (let i = 0; i < strList.length / 2; i++) {
            ctx.fillText(strList[mid - i - 1], this.x, this.y - (i + 0.5) * 12);
            ctx.fillText(strList[mid + i], this.x, this.y + (i + 0.5) * 12); 
        }		
    } else {
        let mid = (strList.length - 1) / 2;
        ctx.fillText(strList[mid], this.x, this.y);
        for (let i = 0; i < mid; i++) {
            ctx.fillText(strList[mid - (i + 1)], this.x, this.y - (i + 1) * 12);			
            ctx.fillText(strList[mid + (i + 1)], this.x, this.y + (i + 1) * 12);			
        }
    }
}
```

</details>

Создание элемента, отменяющего удаление круга:

<details>

<summary>Код</summary>

```js
createUndoDelete() {
    return new UndoDeleteCircle(this.objectID, this.label, this.x, this.y, this.foregroundColor, this.backgroundColor, this.layer);
}
```