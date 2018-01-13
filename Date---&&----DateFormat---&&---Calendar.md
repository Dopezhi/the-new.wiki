
##    Date类
目前基本上没有实现任何方法，都已经基本放弃了，用的最多的就是Date date=new Date(111141L);目前这个传进去的数值是距离标准纪元1970 01 01到现在的毫秒数，是以L为单位，比如说如果你传进去new date()； 会显示Sat Jan 13 23:09:09 CST 2018，只要记住是数值就行一般作为一个辅助的类。
##  DateFormat
DateFormat是日期类标准化类，用来对一些数值上的Date对象进行相应的格式转换,还有解析时间字符串，交给子类SimpleDateFormat来实现其功能
### 功能一：**将date对象（一串数字转换为标准格式的日期）**
![1](‪F:\Github截图\1.png)

### 功能二：使用SimpleDateFormat实现对时间字符串的解析
![2](‪F:\Github截图\2.png)

## Calendar
Calendar类是日历类，所有有关的日历包含里面，包括定义很多静态常量，建议多看API