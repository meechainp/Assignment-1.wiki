# วิธีการติดตั้ง Jenkins และทดสอบการใช้งานเบื้องต้น

## <a name="menu"></a>Quick Links
* [ติดตั้ง Jenkins](#install)
* [ทดสอบการ Pull Code จาก Github](#pull)
* [ทดสอบการรัน Python](#python)
* [ทดสอบการทำ Automate Test (Robotframework)](#robot)

***

## <a name="install"></a>1. ติดตั้ง Jenkins 💻 👨 

### 1.1 ไปที่เว็บไซต์ https://www.jenkins.io/download/ 
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img1.JPG)

### 1.2 ทำการเปิด Command line จาก path ที่เก็บไฟล์ Jenkins.war  แล้วทำการพิมพ์คำสั่ง $ java -jar Jenkins.war
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img2.JPG)

![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img3.JPG)

### 1.3 เปิด Browser ไปที localhost:8080
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img4.jpg)

### 1.4 ทำการ copy password จาก command line ที่ได้จากการรันคำสั่ง $java -jar Jenkins.war
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img5.jpg)

![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img6.jpg)

### 1.5 ทำการเลือก Install suggested plugin 
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img7.jpg)

![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img8.jpg)

### 1.6 ทำการสมัคร Account และกำหนด localhost แล้วกด Start using Jenkins
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img9.jpg)

![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img10.jpg)

![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img11.jpg)

***

## <a name="pull"></a>2. ทดสอบการ Pull Code จาก Github 📁 📄 

### 2.1 ทำการสร้างงานใหม่ โดยเลือก new item
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img12.jpg)

### 2.2 ทำการตั้งชื่อ project แล้วเลือก Freestyle Project
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img13.jpg)

### 2.3 เลื่อนไปที่ Source Code Management เลือก Git แล้วกรอก url Github เช่น https://github.com/meechainp/COVID-19-in-the-USA-Project.git 
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img14.jpg)

### 2.4 เลื่อนไปที่ Build Triggles เลือก Poll SCM แล้วใส่เป็น H * * * * เป็นการ pull code ทุก ๆ 1 ชั่วโมงหลังจาก github มีการ push code ใหม่ แล้วทำการกด save
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img15.jpg)

### 2.5 กด Build Now
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img16.jpg)

### 2.6 ทำการตรวจสอบว่าตัว Jenkins ได้ทำการ Pull code จาก Github มาแล้วหรือยัง โดยไปที่ Workspace จะเห็นไฟล์ต่าง ๆ ดังภาพด้านล่างนี้
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img17.jpg)

***

## <a name="python"></a>3. ทดสอบการรัน Python 🐍 🏃 

### 3.1 ทำการ new item และเลือก Pipeline แล้วกด OK ต่อไปทำการเลือก Pipeline แล้วทำการเขียน code
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img18.jpg)

### 3.2 ทำการ Build Now แล้วดูผลลัพธ์
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img19.jpg)

***

## <a name="robot"></a>4. ทดสอบการทำ Automate Test (Robotframework) 🤖 🚀 

### 4.1 เลือก Manage Jenkins แล้วเลือก Manage Plugin
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img20.jpg)

![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img21.jpg)

### 4.2 ทำการเลือก Available แล้วค้นหา robot framework 
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img23.jpg)

### 4.3 ทำการเลือก robot framework แล้ว install
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img24.jpg)

![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img25.jpg)

### 4.4 ทำการ new item แล้วตั้งชื่อให้กับงาน และเลือก Freestyle Project แล้วกด OK
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img26.jpg)

### 4.5 ไปที่ Source Code Management แล้วกรอก url 
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img27.jpg)

### 4.6 เลือกเมนู Build -> Add build step -> Execute Windows batch command แล้วพิมพ์คำสั่ง $ robot test.robot จากนั้นกด save
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img28.jpg)

![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img29.jpg)

### 4.7 ทำการกด Build เมื่อ Build เสร็จ ทำการกด Workspace จะเห็นได้ว่ามีไฟล์ต่าง ๆ จาก Github และไฟล์ผลลัพธ์จากการรัน test.robot
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img30.jpg)

### 4.8 ลองดู Console ของการรันไฟล์ test.robot
![](https://github.com/meechainp/Assignment-1/blob/main/image_jenkins/img31.jpg)