### save和restore如何使用，作用是什么

save可以保存当前canvas的状态，比如字体，颜色等，如果在save以后修改了颜色、平移、放缩、旋转等操作，而后续的操作如果想使用之前的状态，不需要重新设置，只需要通过restore就可以恢复。一般使用save都会有一些特殊设置，这些设置可能会影响后续全局操作，需要特殊处理，等处理完毕后再恢复之前的状态。

```javascript
context.font = '20px serif'
context.fillStyle = '#315ccb'
context.save()
context.fillStyle = '#DD6574'
context.save()
context.fillStyle = '#000000'
// #000000
context.fillText('Hello Canvas', 20, 20)
context.fillText('Hello Canvas', 140, 20)
context.restore()
// #DD6574
context.fillText('Hello Beijing', 20, 40)
context.fillText('Hello Beijing', 140, 40)
context.restore()
// #315ccb
context.fillText('Hello Beijing', 20, 60)
context.fillText('Hello Beijing', 140, 60)
```

从例子中可以看到save和restore是一个栈，save进栈，restore出栈。