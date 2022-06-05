### Элементы класса UndoDeleteBTreeNode (отмена удаления узла)

Конструктор (задаем текст в узле, ширину, высоту, отступы, цвета):

<details>

<summary>Код</summary>

```js
constructor(id, numLab, labelText, x, y, wPerElement, nHeight, lColors, bgColor, fgColor, l, highlighted) {
    this.objectID = id;
    this.posX = x;
    this.posY = y;
    this.widthPerElem = wPerElement;
    this.nodeHeight = nHeight;
    this.backgroundColor= bgColor;
    this.foregroundColor = fgColor;
    this.numElems = numLab;
    this.labels = labelText;
    
    this.labelColors = lColors;
    this.layer = l;
    this.highlighted = highlighted;
}
```

</details>

Отменяем начальный шаг:

<details>

<summary>Код</summary>

```js
undoInitialStep(world) {
    world.addBTreeNode(this.objectID, this.widthPerElem, this.nodeHeight, this.numElems, this.backgroundColor, this.foregroundColor);
    world.setNodePosition(this.objectID, this.posX, this.posY);
    for (let i = 0; i < this.numElems; i++) {
        world.setText(this.objectID, this.labels[i], i);
        world.setTextColor(this.objectID, this.labelColors[i],i);
    }
    world.setHighlight(this.objectID, this.highlighted);
    world.setLayer(this.objectID, this.layer);
}
```

</details>

### Элементы класса AnimatedBTreeNode (узлы дерева)

Конструктор (задаем id, ширину, высоту, число элементов, цвета):

<details>

<summary>Код</summary>

```js
constructor (id, widthPerElem, h, numElems,  fillColor, edgeColor) {
    super();
    fillColor = (fillColor == undefined)? "#FFFFFF" : fillColor;
    edgeColor = (edgeColor == undefined)? "#000000" : edgeColor;
    this.init(id, widthPerElem, h, numElems,  fillColor, edgeColor);
    this.MIN_WIDTH = 10;
    this.EDGE_POINTER_DISPLACEMENT = 5;
}
```

</details>

Инициализация элементов экземпляра класса:

<details>

<summary>Код</summary>

```js
init(id, widthPerElem, h, numElems,  fillColor, edgeColor) {
    let MIN_WIDTH = 10;
    this.super.init.call(this);
    this.objectID = id;
    
    this.backgroundColor = fillColor;
    this.foregroundColor = edgeColor;
    
    this.widthPerElement = widthPerElem;
    this.nodeHeight = h;
    this.numLabels = numElems;
    this.labels = new Array(this.numLabels);
    this.labelColors = new Array(this.numLabels);
    for (let i = 0; i < this.numLabels; i++) this.labelColors[i] = this.foregroundColor;
}
```

</details>

Число элементов в дереве:

<details>

<summary>Код</summary>

```js
getNumElements() {
    return this.numLabels;
}
```

</details>

Вычисление ширины дерева:

<details>

<summary>Код</summary>

```js
getWidth() {
    if (this.numLabels > 0) return  (this.widthPerElement * this.numLabels);
    else return this.MIN_WIDTH;
}
```

</details>

Задаем число элементов в дереве:

<details>

<summary>Код</summary>

```js
setNumElements(newNumElements) {
    if (this.numLabels < newNumElements) {
        for (let i = this.numLabels; i < newNumElements; i++) {
            this.labels[i] = "";
            this.labelColors[i] = this.foregroundColor;
        }
        this.numLabels = newNumElements;
    } else if (this.numLabels > newNumElements) {
        for (let i = newNumElements; i < this.numLabels; i++) {
            this.labels[i] = null;
        }
        this.numLabels = newNumElements;
    }
}
```

</details>

Вычисляем координаты краев узла относительно центра:

<details>

<summary>Код</summary>

```js
left() {
    return this.x  - this.getWidth() / 2.0;
}

right() {
    return this.x  + this.getWidth() / 2.0;
} 

top() {
    return this.y - this.nodeHeight / 2.0;
}

bottom() {
    return this.y + this.nodeHeight / 2.0;
}
```

</details>

Отрисовка дерева:

<details>

<summary>Код</summary>

```js
draw(context) {
    let startX;
    let startY;
    
    startX = this.left();
    if (startX == NaN) startX  = 0;
    startY = this.top();
    
    if (this.highlighted) {
        context.strokeStyle = "#ff0000";
        context.fillStyle = "#ff0000";
        
        context.beginPath();
        context.moveTo(startX - this.highlightDiff,startY- this.highlightDiff);
        context.lineTo(startX+this.getWidth() + this.highlightDiff,startY- this.highlightDiff);
        context.lineTo(startX+this.getWidth() + this.highlightDiff,startY+this.nodeHeight + this.highlightDiff);
        context.lineTo(startX - this.highlightDiff,startY+this.nodeHeight + this.highlightDiff);
        context.lineTo(startX - this.highlightDiff,startY - this.highlightDiff);				
        context.closePath();
        context.stroke();
        context.fill();
    }
    
    context.strokeStyle = this.foregroundColor;
    context.fillStyle = this.backgroundColor;
    
    context.beginPath();
    context.moveTo(startX ,startY);
    context.lineTo(startX + this.getWidth(), startY);
    context.lineTo(startX + this.getWidth(), startY + this.nodeHeight);
    context.lineTo(startX, startY + this.nodeHeight);
    context.lineTo(startX, startY);
        context.closePath();
        context.stroke();
        context.fill();
        
        context.textAlign = 'center';
        context.textBaseline   = 'middle'; 

        
        for (let i = 0; i < this.numLabels; i++) {
            let labelx  = this.x - this.widthPerElement * this.numLabels / 2 + this.widthPerElement / 2 + i * this.widthPerElement; 
            let labely = this.y			   

            context.fillStyle = this.labelColors[i];
            context.fillText(this.labels[i], labelx, labely); 
        }	
    }
```

</details>

Высота дерева:

<details>

<summary>Код</summary>

```js
getHeight() {
    return this.nodeHeight;
}
```

</details>

Задаем цвет переднего плана:

<details>

<summary>Код</summary>

```js
setForegroundColor(newColor) {
    this.foregroundColor = newColor;
    for (let i = 0; i < numLabels; i++) {
        labelColor[i] = newColor;
    }
}
```

</details>

Получение указателя на хвост узла по координатам:

<details>

<summary>Код</summary>

```js
getTailPointerAttachPos(fromX, fromY, anchor) {
    if (anchor == 0) {
        return [this.left() + this.EDGE_POINTER_DISPLACEMENT, this.y];
    }
    else if (anchor == this.numLabels) {
        return [this.right() - this.EDGE_POINTER_DISPLACEMENT, this.y];	
    }
    else {
        return [this.left() + anchor * this.widthPerElement, this.y]
    }
}
```

</details>

Получение указателя на голову узла по координатам:

<details>

<summary>Код</summary>

```js
getHeadPointerAttachPos(fromX, fromY) {
    if (fromY < this.y - this.nodeHeight / 2) {
        return [this.x, this.y - this.nodeHeight / 2];
    }
    else if (this.fromY > this.y + this.nodeHeight /  2) {
        return [this.x, this.y + this.nodeHeight / 2];			
    }
    else if (fromX  <  this.x  - this.getWidth() / 2) {
        return [this.x - this.getWidth() / 2, this.y];
    }
    else {
        return [this.x + this.getWidth() / 2, this.y];
    }
}
```

</details>

Инициализация элемента, отменяющего удаление узлов:

<details>

<summary>Код</summary>

```js
createUndoDelete() {
    return new UndoDeleteBTreeNode(this.objectID, this.numLabels, this.labels, this.x, this.y, this.widthPerElement, this.nodeHeight, this.labelColors, this.backgroundColor, this.foregroundColor, this.layer, this.highlighted);
}
```

</details>

Получение и задание цвета текста:

<details>

<summary>Код</summary>

```js
getTextColor(textIndex) {
    textIndex = !textIndex ? 0 : textIndex;
    return this.labelColors[textIndex];
}

getText(index) {
    index = !index ? 0 : index;
    return this.labels[index];
}

setTextColor(color, textIndex) {
    textIndex = !textIndex ? 0 : textIndex;
    this.labelColors[textIndex] = color;
}

setText(newText, textIndex) {
    textIndex = !textIndex ? 0 : textIndex;
    this.labels[textIndex] = newText;
}
```