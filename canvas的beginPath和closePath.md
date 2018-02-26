### beginPath

将当前路径的所有子路径清除，举例
```javascript
context.beginPath()

context.strokeStyle = '#316ccb'

context.rect(10, 10, 100, 100)

context.stroke()

// 如果去掉beginPath，上面的rect就使用#F02F3E重新绘制一遍
context.beginPath()

context.strokeStyle = '#F02F3E'

context.rect(10, 120, 100, 100)

context.stroke()
```

### closePath

显示的封闭某段开放路径，该方法用于封闭圆弧路径以及线段或曲线所创建的开放路径。
```javascript
// 创建一个直角三角形，通过closePath将三角形封闭
context.beginPath()
context.moveTo(10, 230)
context.lineTo(110, 230)
context.lineTo(110, 270)
context.closePath()
context.stroke()

// 下半圆
context.beginPath()
context.arc(50, 270, 30, 0, Math.PI)
context.closePath()
context.stroke()
```

