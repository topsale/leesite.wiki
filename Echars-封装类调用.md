# 双数值轴折线图 LineDoubleNum 图形

![图表](https://github.com/topsale/leesite/raw/master/screenhot/echars1.jpg?raw=true)

## 双数值轴折线图 LineDoubleNum 的 Tag

```html
<div id="line_doubleNum" class="main000"></div>
<echarts:lineDoubleNum 
	id="line_doubleNum"
	title="双数值轴折线" 
	subtitle="短期预测数据对比曲线"
	xAxisName="预测时间"
	yAxisName="实际电量(MW)" 
	axisDataArr="${axisDataArr}"/>
```

## 双数值轴折线图 LineDoubleNum 的数据格式

```java
private Map<String,Double[][]> axisDataArr;
```

# 搭配时间轴折线图 LineTimeLine 的图形

![图表](https://github.com/topsale/leesite/raw/master/screenhot/echars2.jpg?raw=true)

## 搭配时间轴折线图 LineTimeLine 的 Tag

```html
<div id="line_yAxisIndex" class="main000"></div>
<echarts:lineTimeLine
	id="line_yAxisIndex"
	title="2011年温度对比曲线" 
	subtitle="主要城市的温度对比曲线"
	xAxisName="预测时间"
	yAxisName="最高温度(℃),最低温度(℃)" 
	xAxisData="${xAxisData}" 
	yAxisData="${yAxisData}"
	timelineData="${timelineData}"
	timelineAxisData="${timelineAxisData}"
	yAxisIndex="${yAxisIndex}"/>
```

## 搭配时间轴折线图 LineTimeLine 的数据格式

```java
//X轴的数据
List<String> xAxisData;

//Y轴的数据
Map<String,List<Double>> yAxisData;

//Y轴双轴情况下的位置定位
Map<String,Integer> yAxisIndex;

//TimeLine的Y轴数据
List<Map<String,List<Double>>> timelineAxisData;

//TimeLine的X轴数据
List<String> timelineData;
```

# 直线 Line 的图形

![图表](https://github.com/topsale/leesite/raw/master/screenhot/echars3.jpg?raw=true)

## 直线 Line 的 Tag

```html
<div id="line_yAxisIndex" class="main000"></div>
<echarts:line 
	id="line_yAxisIndex"
	title="2011年温度对比曲线" 
	subtitle="主要城市的温度对比曲线"
	xAxisData="${xAxisData}" 
	yAxisData="${yAxisData}" 
	xAxisName="预测时间"
	yAxisName="最高温度(℃),最低温度(℃)" 
	yAxisIndex="${yAxisIndex}"/>
```

## 直线 Line 的数据格式

```java
//X轴的数据
List<String> xAxisData;

//Y轴的数据
Map<String,List<Double>> yAxisData;

//Y轴双轴情况下的位置定位
Map<String,Integer> yAxisIndex;
```

# 柱状图 Bar 的图形

![图表](https://github.com/topsale/leesite/raw/master/screenhot/echars4.jpg?raw=true)

## 柱状图 Bar 的 Tag

```html
<div id="line_yAxisIndex" class="main000"></div>
<echarts:bar
	id="line_yAxisIndex"
	title="短期预测数据对比曲线" 
	subtitle="短期预测数据对比曲线"
	xAxisData="${xAxisData}" 
	yAxisData="${yAxisData}" 
	xAxisName="预测时间"
	yAxisName="实际电量(MW),实际总辐射(w/㎡)" 
	yAxisIndex="${yAxisIndex}"/>
```

## 柱状图 Bar 的数据格式

```java
private List<String> xAxisData;

private Map<String,List<Double>> yAxisData;

private Map<String,Integer> yAxisIndex;
```

# 饼图 Pie 的图形

![图表](https://github.com/topsale/leesite/raw/master/screenhot/echars5.jpg?raw=true)

## 饼图 Pie 的 Tag

```html
<div id="pie" class="main000"></div>
<echarts:pie
	id="pie"
	title="某站点用户访问来源" 
	subtitle="纯属虚构"
	orientData="${orientData}"/>
```

## 饼图 Pie 的数据格式

```java
private Map<String,Object> orientData;
```

# 玫瑰图 Radar 的图形

![图表](https://github.com/topsale/leesite/raw/master/screenhot/echars6.jpg?raw=true)

## 玫瑰图 Radar 的 Tag

```html
<div id="radar16" class="main000"></div>
<echarts:radar 
	id="radar16"
	title="气象预测风向玫瑰图16方位" 
	subtitle="预测时间"
	orientData="${orientData}"
	polarType="16"/>
```

## 玫瑰图 Radar 的数据格式

```java
private List<Map<String,Object>> orientData;
```