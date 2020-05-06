 
## API 
- [API](#api)
- [基础判断函数](#%e5%9f%ba%e7%a1%80%e5%88%a4%e6%96%ad%e5%87%bd%e6%95%b0)
  - [isString (value) 判断字符串类型](#isstring-value-%e5%88%a4%e6%96%ad%e5%ad%97%e7%ac%a6%e4%b8%b2%e7%b1%bb%e5%9e%8b)
  - [isNumber (value) 判断数字类型](#isnumber-value-%e5%88%a4%e6%96%ad%e6%95%b0%e5%ad%97%e7%b1%bb%e5%9e%8b)
  - [isBoolean (value) 判断布尔类型](#isboolean-value-%e5%88%a4%e6%96%ad%e5%b8%83%e5%b0%94%e7%b1%bb%e5%9e%8b)
  - [isFunction (value) 判断Function类型](#isfunction-value-%e5%88%a4%e6%96%adfunction%e7%b1%bb%e5%9e%8b)
  - [isNull (value) 判断null类型](#isnull-value-%e5%88%a4%e6%96%adnull%e7%b1%bb%e5%9e%8b)
  - [isUndefined (value) 判断undefined类型](#isundefined-value-%e5%88%a4%e6%96%adundefined%e7%b1%bb%e5%9e%8b)
  - [isObject (value) 判断object类型](#isobject-value-%e5%88%a4%e6%96%adobject%e7%b1%bb%e5%9e%8b)
  - [isArray (value) 判断array类型](#isarray-value-%e5%88%a4%e6%96%adarray%e7%b1%bb%e5%9e%8b)
  - [isDate (value) 判断date类型](#isdate-value-%e5%88%a4%e6%96%addate%e7%b1%bb%e5%9e%8b)
  - [isRegExp (value) 判断regExp类型](#isregexp-value-%e5%88%a4%e6%96%adregexp%e7%b1%bb%e5%9e%8b)
  - [isError (value) 判断error类型](#iserror-value-%e5%88%a4%e6%96%aderror%e7%b1%bb%e5%9e%8b)
  - [isSymbol (value) 判断symbol类型](#issymbol-value-%e5%88%a4%e6%96%adsymbol%e7%b1%bb%e5%9e%8b)
  - [isPromise (value) 判断promise类型](#ispromise-value-%e5%88%a4%e6%96%adpromise%e7%b1%bb%e5%9e%8b)
  - [isSet (value) 判断set类型](#isset-value-%e5%88%a4%e6%96%adset%e7%b1%bb%e5%9e%8b)
  - [isEmpty (value) 判断是否为空](#isempty-value-%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e4%b8%ba%e7%a9%ba)
  - [isEmptyObject (value) 判断对象是否为空](#isemptyobject-value-%e5%88%a4%e6%96%ad%e5%af%b9%e8%b1%a1%e6%98%af%e5%90%a6%e4%b8%ba%e7%a9%ba)
  - [isInteger (value) 判断是否是整数](#isinteger-value-%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e6%98%af%e6%95%b4%e6%95%b0)
  - [isFloat (value) 判断是否是小数](#isfloat-value-%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e6%98%af%e5%b0%8f%e6%95%b0)
  - [isIos () 判断是否为ios](#isios--%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e4%b8%baios)
  - [isAndroid () 判断是否为android](#isandroid--%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e4%b8%baandroid)
  - [isPC () 判断是否为pc](#ispc--%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e4%b8%bapc)
  - [isWebp () 判断是否支持webp](#iswebp--%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e6%94%af%e6%8c%81webp)
  - [isLeapYear (value) 判断是否为闰年](#isleapyear-value-%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e4%b8%ba%e9%97%b0%e5%b9%b4)
  - [isHtml (value) 判断是否含有html标签](#ishtml-value-%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e5%90%ab%e6%9c%89html%e6%a0%87%e7%ad%be)
  - [isCardID (value) 判断校验身份证信息](#iscardid-value-%e5%88%a4%e6%96%ad%e6%a0%a1%e9%aa%8c%e8%ba%ab%e4%bb%bd%e8%af%81%e4%bf%a1%e6%81%af)
  - [isVerify (value,type) 字符串综合校验](#isverify-valuetype-%e5%ad%97%e7%ac%a6%e4%b8%b2%e7%bb%bc%e5%90%88%e6%a0%a1%e9%aa%8c)
- [字符串操作函数](#%e5%ad%97%e7%ac%a6%e4%b8%b2%e6%93%8d%e4%bd%9c%e5%87%bd%e6%95%b0)
  - [trim (str,type) 去除字符串空格](#trim-strtype-%e5%8e%bb%e9%99%a4%e5%ad%97%e7%ac%a6%e4%b8%b2%e7%a9%ba%e6%a0%bc)
  - [replaceAll (str, beforeStr, afterStr) 替换字符串中所有指定字符](#replaceall-str-beforestr-afterstr-%e6%9b%bf%e6%8d%a2%e5%ad%97%e7%ac%a6%e4%b8%b2%e4%b8%ad%e6%89%80%e6%9c%89%e6%8c%87%e5%ae%9a%e5%ad%97%e7%ac%a6)
  - [replaceSubString (options) 替换被截取字符串](#replacesubstring-options-%e6%9b%bf%e6%8d%a2%e8%a2%ab%e6%88%aa%e5%8f%96%e5%ad%97%e7%ac%a6%e4%b8%b2)
  - [filterHtmlCode (str) 过滤html操作符](#filterhtmlcode-str-%e8%bf%87%e6%bb%a4html%e6%93%8d%e4%bd%9c%e7%ac%a6)
  - [fristCharUpperCase (str) 首字母大写](#fristcharuppercase-str-%e9%a6%96%e5%ad%97%e6%af%8d%e5%a4%a7%e5%86%99)
  - [fristCharLowerCase|首字母小写](#fristcharlowercase%e9%a6%96%e5%ad%97%e6%af%8d%e5%b0%8f%e5%86%99)
  - [compressRepeatedStr (str, ignoreCase) 压缩相同且连续的字符](#compressrepeatedstr-str-ignorecase-%e5%8e%8b%e7%bc%a9%e7%9b%b8%e5%90%8c%e4%b8%94%e8%bf%9e%e7%bb%ad%e7%9a%84%e5%ad%97%e7%ac%a6)
  - [toUnicode (str) 中文转Unicode码](#tounicode-str-%e4%b8%ad%e6%96%87%e8%bd%acunicode%e7%a0%81)
  - [toGB2312 (str) Unicode码转中文](#togb2312-str-unicode%e7%a0%81%e8%bd%ac%e4%b8%ad%e6%96%87)
  - [getAbsoluteUrl (url) 获取相对路径的绝对路径](#getabsoluteurl-url-%e8%8e%b7%e5%8f%96%e7%9b%b8%e5%af%b9%e8%b7%af%e5%be%84%e7%9a%84%e7%bb%9d%e5%af%b9%e8%b7%af%e5%be%84)
- [数字操作函数](#%e6%95%b0%e5%ad%97%e6%93%8d%e4%bd%9c%e5%87%bd%e6%95%b0)
  - [numAdd (num1, num2) 数字精确相加](#numadd-num1-num2-%e6%95%b0%e5%ad%97%e7%b2%be%e7%a1%ae%e7%9b%b8%e5%8a%a0)
  - [numSub (num1, num2) 数字精确相减](#numsub-num1-num2-%e6%95%b0%e5%ad%97%e7%b2%be%e7%a1%ae%e7%9b%b8%e5%87%8f)
  - [numMul (num1, num2) 数字精确相乘](#nummul-num1-num2-%e6%95%b0%e5%ad%97%e7%b2%be%e7%a1%ae%e7%9b%b8%e4%b9%98)
  - [numDivi (num1, num2) 数字精确相除](#numdivi-num1-num2-%e6%95%b0%e5%ad%97%e7%b2%be%e7%a1%ae%e7%9b%b8%e9%99%a4)
  - [getPlaceRandomNum (placeRange, returnType) 生成指定位数内的随机数](#getplacerandomnum-placerange-returntype-%e7%94%9f%e6%88%90%e6%8c%87%e5%ae%9a%e4%bd%8d%e6%95%b0%e5%86%85%e7%9a%84%e9%9a%8f%e6%9c%ba%e6%95%b0)
  - [getRangeRandomNum (min, max) 生成指定范围的随机数](#getrangerandomnum-min-max-%e7%94%9f%e6%88%90%e6%8c%87%e5%ae%9a%e8%8c%83%e5%9b%b4%e7%9a%84%e9%9a%8f%e6%9c%ba%e6%95%b0)
  - [getFormatCurrency (value) 格式化成货币格式](#getformatcurrency-value-%e6%a0%bc%e5%bc%8f%e5%8c%96%e6%88%90%e8%b4%a7%e5%b8%81%e6%a0%bc%e5%bc%8f)
  - [changeToChnCurrency (value) 转换成大写货币格式](#changetochncurrency-value-%e8%bd%ac%e6%8d%a2%e6%88%90%e5%a4%a7%e5%86%99%e8%b4%a7%e5%b8%81%e6%a0%bc%e5%bc%8f)
- [数组操作函数](#%e6%95%b0%e7%bb%84%e6%93%8d%e4%bd%9c%e5%87%bd%e6%95%b0)
  - [arrUnique (arr) 数组元素去重](#arrunique-arr-%e6%95%b0%e7%bb%84%e5%85%83%e7%b4%a0%e5%8e%bb%e9%87%8d)
  - [arrSort (arr,type) 数组元素排序](#arrsort-arrtype-%e6%95%b0%e7%bb%84%e5%85%83%e7%b4%a0%e6%8e%92%e5%ba%8f)
  - [arrRemove (arr, ele) 删除指定的数组元素](#arrremove-arr-ele-%e5%88%a0%e9%99%a4%e6%8c%87%e5%ae%9a%e7%9a%84%e6%95%b0%e7%bb%84%e5%85%83%e7%b4%a0)
  - [arrRemoveObj (arr, field, value) 删除指定的数组对象元素](#arrremoveobj-arr-field-value-%e5%88%a0%e9%99%a4%e6%8c%87%e5%ae%9a%e7%9a%84%e6%95%b0%e7%bb%84%e5%af%b9%e8%b1%a1%e5%85%83%e7%b4%a0)
  - [arrUnion (a,b) 获得两个数组的并集](#arrunion-ab-%e8%8e%b7%e5%be%97%e4%b8%a4%e4%b8%aa%e6%95%b0%e7%bb%84%e7%9a%84%e5%b9%b6%e9%9b%86)
  - [arrIntersect (a,b) 获得两个数组的交集](#arrintersect-ab-%e8%8e%b7%e5%be%97%e4%b8%a4%e4%b8%aa%e6%95%b0%e7%bb%84%e7%9a%84%e4%ba%a4%e9%9b%86)
  - [arrMax (arr) 数组元素最大值（number）](#arrmax-arr-%e6%95%b0%e7%bb%84%e5%85%83%e7%b4%a0%e6%9c%80%e5%a4%a7%e5%80%bcnumber)
  - [arrMin (arr) 数组元素最小值（number）](#arrmin-arr-%e6%95%b0%e7%bb%84%e5%85%83%e7%b4%a0%e6%9c%80%e5%b0%8f%e5%80%bcnumber)
  - [arrSum (arr) 数组元素求和（number）](#arrsum-arr-%e6%95%b0%e7%bb%84%e5%85%83%e7%b4%a0%e6%b1%82%e5%92%8cnumber)
  - [arrAverage (arr) 数组元素平均值（number）](#arraverage-arr-%e6%95%b0%e7%bb%84%e5%85%83%e7%b4%a0%e5%b9%b3%e5%9d%87%e5%80%bcnumber)
  - [arrEqual (arr) 比较两个数组是否相等](#arrequal-arr-%e6%af%94%e8%be%83%e4%b8%a4%e4%b8%aa%e6%95%b0%e7%bb%84%e6%98%af%e5%90%a6%e7%9b%b8%e7%ad%89)
  - [getObjectLen (obj) 获取对象长度](#getobjectlen-obj-%e8%8e%b7%e5%8f%96%e5%af%b9%e8%b1%a1%e9%95%bf%e5%ba%a6)
  - [mergeJSON (a,b) 合并两个对象](#mergejson-ab-%e5%90%88%e5%b9%b6%e4%b8%a4%e4%b8%aa%e5%af%b9%e8%b1%a1)
  - [deepCopy (obj) 深拷贝数组或对象](#deepcopy-obj-%e6%b7%b1%e6%8b%b7%e8%b4%9d%e6%95%b0%e7%bb%84%e6%88%96%e5%af%b9%e8%b1%a1)
  - [countOccurrences(arr,value) 获取数组内指定值出现的次数](#countoccurrencesarrvalue-%e8%8e%b7%e5%8f%96%e6%95%b0%e7%bb%84%e5%86%85%e6%8c%87%e5%ae%9a%e5%80%bc%e5%87%ba%e7%8e%b0%e7%9a%84%e6%ac%a1%e6%95%b0)
- [日期操作函数](#%e6%97%a5%e6%9c%9f%e6%93%8d%e4%bd%9c%e5%87%bd%e6%95%b0)
  - [formatDate (date,type) 格式化日期](#formatdate-datetype-%e6%a0%bc%e5%bc%8f%e5%8c%96%e6%97%a5%e6%9c%9f)
  - [formatTime (time) 格式化时分秒](#formattime-time-%e6%a0%bc%e5%bc%8f%e5%8c%96%e6%97%b6%e5%88%86%e7%a7%92)
  - [getDayMinus (startDate,endDate) 获取两个日期间差值](#getdayminus-startdateenddate-%e8%8e%b7%e5%8f%96%e4%b8%a4%e4%b8%aa%e6%97%a5%e6%9c%9f%e9%97%b4%e5%b7%ae%e5%80%bc)
  - [getYearDays (year) 获取某年有多少天](#getyeardays-year-%e8%8e%b7%e5%8f%96%e6%9f%90%e5%b9%b4%e6%9c%89%e5%a4%9a%e5%b0%91%e5%a4%a9)
  - [getMonthDays (date) 获取某年某月有多少天](#getmonthdays-date-%e8%8e%b7%e5%8f%96%e6%9f%90%e5%b9%b4%e6%9f%90%e6%9c%88%e6%9c%89%e5%a4%9a%e5%b0%91%e5%a4%a9)
  - [getWhichWeek (date) 获取某年某天是第几周](#getwhichweek-date-%e8%8e%b7%e5%8f%96%e6%9f%90%e5%b9%b4%e6%9f%90%e5%a4%a9%e6%98%af%e7%ac%ac%e5%87%a0%e5%91%a8)
  - [getDateMinusDaysDate (date,minusDays) 获取某日期前后若干天数的日期](#getdateminusdaysdate-dateminusdays-%e8%8e%b7%e5%8f%96%e6%9f%90%e6%97%a5%e6%9c%9f%e5%89%8d%e5%90%8e%e8%8b%a5%e5%b9%b2%e5%a4%a9%e6%95%b0%e7%9a%84%e6%97%a5%e6%9c%9f)
- [DOM操作函数](#dom%e6%93%8d%e4%bd%9c%e5%87%bd%e6%95%b0)
  - [hasClass (ele,cls) 判断是否有指定class](#hasclass-elecls-%e5%88%a4%e6%96%ad%e6%98%af%e5%90%a6%e6%9c%89%e6%8c%87%e5%ae%9aclass)
  - [addClass (ele,cls) 添加class](#addclass-elecls-%e6%b7%bb%e5%8a%a0class)
  - [removeClass (ele,cls) 删除class](#removeclass-elecls-%e5%88%a0%e9%99%a4class)
  - [htmlToStirng (htmlDOM) html转成字符串](#htmltostirng-htmldom-html%e8%bd%ac%e6%88%90%e5%ad%97%e7%ac%a6%e4%b8%b2)
  - [stringToHtml (htmlString) 字符串转html](#stringtohtml-htmlstring-%e5%ad%97%e7%ac%a6%e4%b8%b2%e8%bd%achtml)
  - [viewModel (inputObj,ouputObj) 简易数据双向绑定](#viewmodel-inputobjouputobj-%e7%ae%80%e6%98%93%e6%95%b0%e6%8d%ae%e5%8f%8c%e5%90%91%e7%bb%91%e5%ae%9a)
- [浏览器函数](#%e6%b5%8f%e8%a7%88%e5%99%a8%e5%87%bd%e6%95%b0)
  - [getBrowser () 获取当前浏览器版本](#getbrowser--%e8%8e%b7%e5%8f%96%e5%bd%93%e5%89%8d%e6%b5%8f%e8%a7%88%e5%99%a8%e7%89%88%e6%9c%ac)
  - [getOS () 获取当前操作系统类型](#getos--%e8%8e%b7%e5%8f%96%e5%bd%93%e5%89%8d%e6%93%8d%e4%bd%9c%e7%b3%bb%e7%bb%9f%e7%b1%bb%e5%9e%8b)
  - [getQueryParam (param) 获取url中指定参数值](#getqueryparam-param-%e8%8e%b7%e5%8f%96url%e4%b8%ad%e6%8c%87%e5%ae%9a%e5%8f%82%e6%95%b0%e5%80%bc)
  - [parseQueryParam (url) url地址参数序列化](#parsequeryparam-url-url%e5%9c%b0%e5%9d%80%e5%8f%82%e6%95%b0%e5%ba%8f%e5%88%97%e5%8c%96)
  - [stringfyQueryParam (paramObj) url参数对象反序列化](#stringfyqueryparam-paramobj-url%e5%8f%82%e6%95%b0%e5%af%b9%e8%b1%a1%e5%8f%8d%e5%ba%8f%e5%88%97%e5%8c%96)
  - [updateQueryStringParameter (uri, key, value) 向url中追加参数](#updatequerystringparameter-uri-key-value-%e5%90%91url%e4%b8%ad%e8%bf%bd%e5%8a%a0%e5%8f%82%e6%95%b0)
  - [setCookie (key,value) 设置cookie](#setcookie-keyvalue-%e8%ae%be%e7%bd%aecookie)
  - [getCookie (key) 获取指定cookie](#getcookie-key-%e8%8e%b7%e5%8f%96%e6%8c%87%e5%ae%9acookie)
  - [delCookie (key) 删除指定cookie](#delcookie-key-%e5%88%a0%e9%99%a4%e6%8c%87%e5%ae%9acookie)
  - [getScrollPosition(ele) 获取滚动条的位置坐标](#getscrollpositionele-%e8%8e%b7%e5%8f%96%e6%bb%9a%e5%8a%a8%e6%9d%a1%e7%9a%84%e4%bd%8d%e7%bd%ae%e5%9d%90%e6%a0%87)
  - [rollToViewArea(ele) 滚动到指定元素区域](#rolltoviewareaele-%e6%bb%9a%e5%8a%a8%e5%88%b0%e6%8c%87%e5%ae%9a%e5%85%83%e7%b4%a0%e5%8c%ba%e5%9f%9f)
  - [storageSet(key,value,type,expires) storage存储(可设置过期时间) type默认local,反之session](#storagesetkeyvaluetypeexpires-storage%e5%ad%98%e5%82%a8%e5%8f%af%e8%ae%be%e7%bd%ae%e8%bf%87%e6%9c%9f%e6%97%b6%e9%97%b4-type%e9%bb%98%e8%ae%a4local%e5%8f%8d%e4%b9%8bsession)
  - [storageGet(key,type) storage存储(可设置过期时间) type默认local,反之session](#storagegetkeytype-storage%e5%ad%98%e5%82%a8%e5%8f%af%e8%ae%be%e7%bd%ae%e8%bf%87%e6%9c%9f%e6%97%b6%e9%97%b4-type%e9%bb%98%e8%ae%a4local%e5%8f%8d%e4%b9%8bsession)
  - [storageRemove(key,type) storage存储(可设置过期时间) type默认local,反之session](#storageremovekeytype-storage%e5%ad%98%e5%82%a8%e5%8f%af%e8%ae%be%e7%bd%ae%e8%bf%87%e6%9c%9f%e6%97%b6%e9%97%b4-type%e9%bb%98%e8%ae%a4local%e5%8f%8d%e4%b9%8bsession)


&nbsp; 
## 基础判断函数 
### isString (value) 判断字符串类型
```javascript
egUtils.isString('evang') //true
```
### isNumber (value) 判断数字类型
```javascript
egUtils.isNumber(123) //true
```
### isBoolean (value) 判断布尔类型
```javascript
egUtils.isBoolean(true) //true
```
### isFunction (value) 判断Function类型
```javascript
egUtils.isFunction(function(){}) //true
```
### isNull (value) 判断null类型
```javascript
egUtils.isNull(null) //true
```
### isUndefined (value) 判断undefined类型
```javascript
egUtils.isUndefined(undefined) //true
```
### isObject (value) 判断object类型
```javascript
egUtils.isObject({}) //true
```
### isArray (value) 判断array类型
```javascript
egUtils.isArray([]) //true
```
### isDate (value) 判断date类型
```javascript
egUtils.isDate(new Date()) //true
```
### isRegExp (value) 判断regExp类型
```javascript
egUtils.isRegExp(new RegExp('g')) //true
```
### isError (value) 判断error类型
```javascript
egUtils.isError(new Error()) //true
```
### isSymbol (value) 判断symbol类型
```javascript
egUtils.isSymbol(Symbol()) //true
```
### isPromise (value) 判断promise类型
```javascript
egUtils.isPromise(new Promise(function (resolve, reject) {}))) //true
```
### isSet (value) 判断set类型
```javascript
egUtils.isSet(new Set()) //true
```
### isEmpty (value) 判断是否为空
```javascript
egUtils.isEmpty('') //true
```
### isEmptyObject (value) 判断对象是否为空
```javascript
egUtils.isEmptyObject({}) //true
```
### isInteger (value) 判断是否是整数
```javascript
egUtils.isInteger(1) //true
```
### isFloat (value) 判断是否是小数
```javascript
egUtils.isFloat(1.2) //true
```
### isIos () 判断是否为ios
```javascript
//如果系统是ios可获得以下判断
egUtils.isIos() //true
```
### isAndroid () 判断是否为android
```javascript
//如果系统是Android可获得以下判断
egUtils.isAndroid() //true
```
### isPC () 判断是否为pc
```javascript
//如果系统是非移动端可获得以下判断
egUtils.isPC() //true
```
### isWebp () 判断是否支持webp
```javascript
//如果浏览器支持webp可获得以下判断
egUtils.isWebp() //true
```
### isLeapYear (value) 判断是否为闰年
```javascript
egUtils.isLeapYear(1984) //true
```
### isHtml (value) 判断是否含有html标签
```javascript
egUtils.isHtml('<div>html</div>') //true
```
### isCardID (value) 判断校验身份证信息
```javascript
egUtils.isString('370902201809093241') //true
```
### isVerify (value,type) 字符串综合校验
```javascript
egUtils.isVerify(1, 'num') //数字 true
egUtils.isVerify('en', 'en') //英文 true
egUtils.isVerify('中文', 'chn') //中文 true
egUtils.isVerify('en', 'lower') //小写 true
egUtils.isVerify('EN', 'upper') //大写 true
egUtils.isVerify('15066876086', 'phone') //手机号 true
egUtils.isVerify('0532-88888888', 'tel') //座机号 true
egUtils.isVerify('http://baidu.com', 'url') //网址 true
egUtils.isVerify('192.168.1.1', 'ip') //ip地址 true
egUtils.isVerify('2019-01-01', 'date') //日期格式 true
egUtils.isVerify('seazeg@126.com', 'email') //邮箱格式 true
egUtils.isVerify('266000', 'postal') //邮编 true
```

&nbsp; 
## 字符串操作函数
### trim (str,type) 去除字符串空格
```javascript
egUtils.trim(' ab c ', 'all') //去除全部空格
egUtils.trim(' ab c ', 'side') //去除两边空格
egUtils.trim(' ab c ', 'left') //去除左边空格
egUtils.trim(' ab c ', 'right') //去除右边空格
```
### replaceAll (str, beforeStr, afterStr) 替换字符串中所有指定字符
```javascript
egUtils.replaceAll('aabbccc', 'b', 'f') // aaffccc
```
### replaceSubString (options) 替换被截取字符串
```javascript
egUtils.replaceSubString({
        str: 'aabbcc',
        subStart: 1,
        subEnd: 3,
        beforeStr: 'a',
        afterStr: 'o'
}) //ob
```
### filterHtmlCode (str) 过滤html操作符
```javascript
egUtils.filterHtmlCode('<div>&123</div>') //&lt;div&gt&amp;123&lt;/div&gt
```
### fristCharUpperCase (str) 首字母大写
```javascript
egUtils.fristCharUpperCase('abc') //Abc
```
### fristCharLowerCase|首字母小写
```javascript
egUtils.fristCharLowerCase('ABC') //aBC
```
### compressRepeatedStr (str, ignoreCase) 压缩相同且连续的字符
```javascript
egUtils.compressRepeatedStr('bbbccccc') //3b5c
```
### toUnicode (str) 中文转Unicode码
```javascript
egUtils.toUnicode('中文') //\\u4e2d\\u6587
```
### toGB2312 (str) Unicode码转中文
```javascript
egUtils.toGB2312('\\u4e2d\\u6587') //中文
```
### getAbsoluteUrl (url) 获取相对路径的绝对路径
```javascript
egUtils.getAbsoluteUrl('./ucenter') //http://www.abc.com/ucenter
```

&nbsp;
## 数字操作函数
### numAdd (num1, num2) 数字精确相加
```javascript
egUtils.numAdd(300,3.14) //303.14
```
### numSub (num1, num2) 数字精确相减
```javascript
egUtils.numSub(300,3.14) //296.86
```
### numMul (num1, num2) 数字精确相乘
```javascript
egUtils.numMul(300,3.14) //942
```
### numDivi (num1, num2) 数字精确相除
```javascript
egUtils.numDivi(300,2.5) //120
```
### getPlaceRandomNum (placeRange, returnType) 生成指定位数内的随机数
```javascript
egUtils.getPlaceRandomNum(10) //十位整数
egUtils.getPlaceRandomNum(100,'float') //百位小数
```
### getRangeRandomNum (min, max) 生成指定范围的随机数
```javascript
egUtils.getRangeRandomNum(90,100) //90~100 整数
egUtils.getRangeRandomNum(90,100,'float') //90~100 小数
```
### getFormatCurrency (value) 格式化成货币格式
```javascript
egUtils.getFormatCurrency('10000') //10,000
```
### changeToChnCurrency (value) 转换成大写货币格式
```javascript
egUtils.changeToChnCurrency('100') //壹佰元整
```

&nbsp; 
## 数组操作函数
### arrUnique (arr) 数组元素去重
```javascript
egUtils.arrUnique([1, 1, 2, 3]) //[1,2,3]
```
### arrSort (arr,type) 数组元素排序
```javascript
egUtils.arrSort([1, 3, 2], 'down') //降序 [3,2,1]
egUtils.arrSort([1, 3, 2], 'up') //升序 [1,2,3]
egUtils.arrSort([1, 3, 2], 'rad') //乱序 [2,1,3]
```
### arrRemove (arr, ele) 删除指定的数组元素
```javascript
egUtils.arrRemove(['aa', 'bb', 'cc'], 'bb') //['aa', 'cc']
```
### arrRemoveObj (arr, field, value) 删除指定的数组对象元素
```javascript
egUtils.arrRemove({a: 1}, {a: 2}, {a: 3}, 'a', 2) //[{a:1},{a:3}]
```
### arrUnion (a,b) 获得两个数组的并集
```javascript
egUtils.arrUnion([1, 2, 3], [1, 3, 4]) //[1, 2, 3, 4]
```
### arrIntersect (a,b) 获得两个数组的交集
```javascript
egUtils.arrIntersect([1, 2, 3], [1, 3, 4]) //[1, 3]
```
### arrMax (arr) 数组元素最大值（number）
```javascript
egUtils.arrMax([1, 2, 3]) //3
```
### arrMin (arr) 数组元素最小值（number）
```javascript
egUtils.arrMin([1, 2, 3]) //1
```
### arrSum (arr) 数组元素求和（number）
```javascript
egUtils.arrSum([1, 2, 3]) //6
```
### arrAverage (arr) 数组元素平均值（number）
```javascript
egUtils.arrAverage([1, 2, 3]) //2
```
### arrEqual (arr) 比较两个数组是否相等
```javascript
egUtils.arrEqual([1, 2, 3], [1, 2, 3]) //true
```
### getObjectLen (obj) 获取对象长度
```javascript
egUtils.getObjectLen({a:1,b:2}) //2
```
### mergeJSON (a,b) 合并两个对象
```javascript
let o1 = {a:1,b:2};
let o2 = {c:1,e:2}
egUtils.mergeJSON(o1,o2) //{a:1,b:2,c:1,e:2}
```
### deepCopy (obj) 深拷贝数组或对象
```javascript
let arr = [1,2,3]
egUtils.deepCopy(arr) //[1,2,3]
```
### countOccurrences(arr,value) 获取数组内指定值出现的次数
```javascript
let arr = [1,2,3,3,4]
egUtils.countOccurrences(arr,3) //2
```

&nbsp; 
## 日期操作函数
### formatDate (date,type) 格式化日期
```javascript
egUtils.formatDate(1551184404277, 'yyyy-MM-dd hh:mm:ss') //2019-02-26 20:33:24
```
### formatTime (time) 格式化时分秒
```javascript
egUtils.formatTime(3620) //1小时0分20秒
```
### getDayMinus (startDate,endDate) 获取两个日期间差值
```javascript
egUtils.getDayMinus('2018-12-3', '2019-2-26') //85
```
### getYearDays (year) 获取某年有多少天
```javascript
egUtils.getYearDays(2019) //365
```
### getMonthDays (date) 获取某年某月有多少天
```javascript
egUtils.getMonthDays('1984-2') //29
```
### getWhichWeek (date) 获取某年某天是第几周
```javascript
egUtils.getWhichWeek('2019-2-26') //8
```
### getDateMinusDaysDate (date,minusDays) 获取某日期前后若干天数的日期
```javascript
egUtils.getDateMinusDaysDate('2018-12-3', 158) //2019-5-10
egUtils.getDateMinusDaysDate('2018-12-3', -11) //2018-11-22
```

&nbsp; 
## DOM操作函数
### hasClass (ele,cls) 判断是否有指定class
```html
<div class="name"></div>
```
```javascript
let ele = document.querySelector('div')
egUtils.hasClass(ele,'name') //true
```
### addClass (ele,cls) 添加class
```html
<div class="name"></div>
```
```javascript
let ele = document.querySelector('div')
egUtils.addClass(ele,'title') //<div class="name title"></div>
```
### removeClass (ele,cls) 删除class
```html
<div class="name"></div>
```
```javascript
let ele = document.querySelector('div')
egUtils.removeClass(ele,'name') //<div class=""></div>
```
### htmlToStirng (htmlDOM) html转成字符串
```html
<div class="name"></div>
```
```javascript
let ele = document.querySelector('div')
console.log(egUtils.htmlToStirng(ele)) //'<div class="name"></div>'
```
### stringToHtml (htmlString) 字符串转html
```javascript
let string = '<div class="name">dom</div>'
let body = document.querySelector('body')
let res = egUtils.stringToHtml(string)
body.append(res)
```
### viewModel (inputObj,ouputObj) 简易数据双向绑定
```javascript
let oldObj = document.getElementById('old');
let newObj = document.getElementById('new');
egUtils.viewModel(oldObj, newObj)
```


&nbsp; 
## 浏览器函数
### getBrowser () 获取当前浏览器版本
```javascript
egUtils.getBrowser()
//Chrome浏览器下结果: Chrome: 72.0.3626.119
```
### getOS () 获取当前操作系统类型
```javascript
egUtils.getOS()
//mac系统下结果: MacOSX
```
### getQueryParam (param) 获取url中指定参数值
```javascript
//地址栏：http://www.google.com/?lan=cn
egUtils.getQueryParam('lan') //cn
```
### parseQueryParam (url) url地址参数序列化
```javascript
egUtils.parseQueryParam('http://www.google.com/?lan=cn&id=100') //{lan:'cn',id:'100'}
```
### stringfyQueryParam (paramObj) url参数对象反序列化
```javascript
egUtils.parseQueryParam({lan:'cn',id:'100'}) //lan=cn&id=100
```
### updateQueryStringParameter (uri, key, value) 向url中追加参数
```javascript
egUtils.updateQueryStringParameter('http://www.baidu.com?x=1','pm',1) //http://www.baidu.com?x=1&pm=1
```

### setCookie (key,value) 设置cookie
```javascript
egUtils.setCookie('cname','1000') //默认30天
egUtils.setCookie('cname','1000', 7 * 24 * 3600 * 1000) //设置7天过期
```
### getCookie (key) 获取指定cookie
```javascript
egUtils.getCookie('cname') 
```
### delCookie (key) 删除指定cookie
```javascript
egUtils.delCookie('cname') 
```

### getScrollPosition(ele) 获取滚动条的位置坐标
```javascript
egUtils.getScrollPosition() //默认window
```

### rollToViewArea(ele) 滚动到指定元素区域
```javascript
let ele = document.querySelector('#id')
egUtils.rollToViewArea(ele)
```

### storageSet(key,value,type,expires) storage存储(可设置过期时间) type默认local,反之session
```javascript
egUtils.storageSet('status',true,'local',30000)
```

### storageGet(key,type) storage存储(可设置过期时间) type默认local,反之session
```javascript
egUtils.storageGet('status')
```

### storageRemove(key,type) storage存储(可设置过期时间) type默认local,反之session
```javascript
egUtils.storageRemove('status')
```



```
&nbsp; 
## 其他操作函数
### guid () 随机生成色值
```javascript
egUtils.guid() //7577556c-cbef-6561-c288-2e550d595934
```
### getRandomColor () 随机生成色值
```javascript
egUtils.getRandomColor() //#321425
```
### checkPwd (str) 校验密码强度(通用)
```javascript
//长度小于6
egUtils.checkPwd('12345') // 0
//且全部只是数字
egUtils.checkPwd('123456') // 1
//且包含小写字母
egUtils.checkPwd('12345ab') // 2
//且包含大写字母
egUtils.checkPwd('12345abC') // 3
//且包含特殊字符
egUtils.checkPwd('12345abC_') // 4

```
### HEXToRGB (str) 颜色16进制转RGB
```javascript
egUtils.HEXToRGB('#000000') //RGB(0,0,0)
```
### RGBToHEX (str) 颜色RGB转16进制
```javascript
egUtils.RGBToHEX('RGB(0,0,0)') //#000000
```
### once (func,context) 一次执行函数
```javascript
window.onresize = egUtils.once(function(){
    console.log('一次函数')
})
```
### debounce (func,wait) 防抖函数
```javascript
//多次resize，只执行最后一次结果
window.onresize = egUtils.debounce(function(){
    console.log('防抖函数')
},500)
```
### throttle (func,wait) 节流函数
```javascript
//间隔若干时间执行resize
window.onresize = egUtils.throttle(function(){
    console.log('节流函数')
},1000)
```


