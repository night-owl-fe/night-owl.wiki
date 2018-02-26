### getImageData和putImageData如何使用

  `context.getImageData(x, y, width, height)`

  * x: x轴坐标，从canvas的最上角开始
  * y: y轴坐标，从canvas的最上角开始
  * width：提取图片的宽度
  * height：提取图片的高度

  getImageData返回值是一个ImageData对象，有三个属性，{width，height，data}，width和height是提取的图片的高度和宽度，单位是像素，data是一个Uint8ClampedArray对象，这是一个数组，数组的值是0~255的整数，值的顺序是按照像素从上到下，从左到右排列，每个像素又是按照RGBA的顺序排列，因为RGBA每个数据占一个字节也就是8位，这也是为什么最大值是255的原因（2^8 - 1），所以获取的图片的大小是width * height * 4字节，也就是data的长度。

   `context.putImageData(imageData, dx, dy, dirtyX, dirtyY, dirtyWidth, dirtyHeight)`
    
   * dx: dx轴坐标，从canvas的最上角开始
   * dy: dy轴坐标，从canvas的最上角开始
   * dirtyX：在相对于dx的基础上的x轴的偏移量，可选，默认0
   * dirtyY：在相对于dy的基础上的y轴的偏移量，可选，默认0
   * dirtyWidth：需要绘制的图片宽度，可选，默认imageData的宽度
   * dirtyHeight：需要绘制的图片高度，可选，默认imageData的高度

  putImageData有两种用法，一种是使用前三个参数，putImageData(imageData, dx, dy), 另一种是全部都要使用，否则会报错

  > 获取图片的某一点的颜色 
   
```JavaScript
const img = new Image()
// 在使用getImageData会跨域，Chrome控制台会报错，Failed to execute 'getImageData' on 'CanvasRenderingContext2D': The canvas has been tainted by cross-origin data
// 添加crossOrigin其实是anonymous，是允许跨域的，除了img还有video，script等，通过设置crossOrigin来实现。
img.crossOrigin = ''
img.src = 'https://ss0.bdstatic.com/70cFuHSh_Q1YnxGkpoWK1HF6hhy/it/u=2681865706,2618479150&fm=27&gp=0.jpg'

img.onload = function () {
  context.drawImage(this, 0, 0, 300, 300)
}

function picker (e) {
  const x = e.layerX
  const y = e.layerY
  // 获取1px
  const pixel = context.getImageData(x, y, 1, 1)
  // data是数组，在1px中长度是4，分别对应rgba的值
  const data = pixel.data
  const rgba = `rgba(${data[0]}, ${data[1]}, ${data[2]}, ${data[3]/255})`
  document.body.style.background = rgba
}

context.canvas.addEventListener('click', picker)   
```

  > canvas恢复到某一个surface

  在绘制一些折线图时，坐标系一般是不需要重复绘制的，一般大家喜欢使用clearRect将整个canvas清空，再重新绘制，这是比较浪费的，我们可以在坐标系绘制完成以后使用getImageData将数据保存下来，当动画绘制折线图时，不需要全部清空，只要将刚才保存的数据通过putImageData还原到基础状态就行了。

