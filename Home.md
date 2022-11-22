Welcome to the mp_class wiki!
作为一个展示关键点检测应用的简单例子，这里对实现过程进行说明，以及如何找到更多的参考资料。
# 系统功能分析
从系统功能分析可知，功能成功的关键在于计算机能准确定位到出现在视频中的手，使用手部关键点描述手这个重要特征，在手出现的位置上叠加增强现实的特效即可。具体地，可将系统功能细分为三个部分：<br>
![image](https://user-images.githubusercontent.com/42797292/203321794-51e8155d-8e2f-46a0-a157-adb79fc07d30.png)<br>
视频采集：实时获取视频数据。视频的每一帧都是一幅图像，那么，对视频的处理转化为对多张图像的处理。<br>
关键点检测：手部特征提取，是系统的核心功能，检测手出现的位置，并利用手的关键点信息，确定特效叠加位置。<br>
图像融合：增强现实特效叠加，获取叠加特效的前景和背景，与手部图像进行布尔运算和线性叠加，可实现图像融合的效果。<br>
# 具体实现步骤<br>
## 视频采集<br>
使用Opencv工具包实现，其中的VideoCapture函数即可实时读取摄像头采集的视频数据，使用imshow函数可实现实时视频数据。<br>
## 关键点检测<br>
可使用Google公司的开源工具包Mediapipe实现，其HandDetection Solution使用两个深度学习的网络，对图像中包含的手掌和手指分别进行识别，在最后的结果中可实现手部21个关键点的检测，再使用drawing_util类可将检测结果绘制在结果图像中。<br>
![image](https://user-images.githubusercontent.com/42797292/203322747-1d11055d-8504-4d64-b8e1-0c199becb799.png)<br>
## 图像融合<br>
需要一点简单的运算。<br>
(1)根据手部关键点的检测，能够计算出增强现实特效的叠加位置，并设定手掌宽度和高度的3倍为叠加区域，这里称为ROI(region of inteseting)<br>
![image](https://user-images.githubusercontent.com/42797292/203322909-89409116-ebe2-489d-953c-3207a68f5c09.png)<br>
(2)将要制叠加的特效图像缩放到与ROI相同的尺寸<br>
![image](https://user-images.githubusercontent.com/42797292/203323045-3788fb30-adda-4458-add4-6ef3ff7fd8e5.png)<br>
(3)使用二值化技术，计算特效图像的前景模板和背景模板<br>
![image](https://user-images.githubusercontent.com/42797292/203323134-4e2061f7-f345-4327-a9f0-eb36c2df52c9.png)<br>
(4)将背景模板与ROI进行布尔交运算，可在ROI中留出要叠加特效图像的位置<br>
(5)将前景模板与原图像进行布尔交运算，可获取只含有前景的特效目标<br>
![image](https://user-images.githubusercontent.com/42797292/203323214-91e2a96a-5d9b-4d44-929a-339acc50db94.png)<br>
(6)进行图像相加运算，即可获取叠加了视频特效的ROI，这时，只要替换原来的ROI即可将增强现实的特效叠加到图像中<br>
(7)那么每一帧都重复（1）~（6）的步骤，可实现本次实践的任务。

