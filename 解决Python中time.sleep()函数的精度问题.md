最近在一个硬件开发的项目中使用到了Python的延时函数——time.sleep()，发现该函数的精度只为10ms，在一些需要高精度延时的场合（如硬件开发）使用会造成各种问题。

# 测试1
sleep 1秒
```
import time
start=time.time()
time.sleep(1)
end=time.time()
print(end-start)
# result: 1.000614881515503  ——  正常
```
sleep 0.1秒
```
import time
start=time.time()
time.sleep(0.1)
end=time.time()
print(end-start)
# result: 0.10939431190490723
```
找到了一种替代time.sleep()