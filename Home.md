接口API
1.添加旅拍接口文档

1.1接口名
/travel/addTravel

1.2接口请求类型 POST

1.3接口描述
给数据库中添加旅拍数据

3 请求参数
参数	参数类型	参数描述
travel	JSON	旅拍的对象

travel
参数	参数类型	是否必须	参数描述
departureTime	Long	是	出发的时间
daysOfPlay	Integer	是	游玩的天数
perCapita	Double	是	均价
cover	字符串	是	封面图片
coverHight	Double	是	封面图片的高度
coverWidth	Double	是	封面图片的宽度
captionTitle	字符串	是	游记的标题
userId	Integer	是	发布的用户的id
character	Integer	是	游记的人物类型
playMethods	多个Json数据的集合	否	玩法的id的集合
seasons	多个Json数据的集合	否	时节的集合
titleCatalogTravels	多个Json数据的集合	是	游记的目录的集合

playMethods
参数	参数类型	是否必须	参数描述
id	Integer	是	选择的游玩方式的id
 
Seasons
参数	参数类型	是否必须	参数描述
id	Integer	是	选择的时节的id

titleCatalogTravels
参数	参数类型	是否必须	参数描述
titleName	字符串	是	目录的名称
positaion	Integer	否	地理位置的id
address	字符串	否	地址的字符串
positionState	Integer	否	地址的状态的1表市是景点 2表市是门票
travelExperienceId	Integer	否	当前的旅游攻略的id
titleDetails	JSON数据的集合	否	当前目录的标题的集合

titleDetails
参数	参数类型	是否必须	参数描述
desc	字符串	是	用户对当前的标题的描述
titleTextImgs	JSON的数据的集合	否	当前标题下的图片和文字的集合

titleTextImgs
describe	字符串	否	当前的图片的描述
height	Double	否	图片的高度
width	Double	否	图片的宽度
state	Integer	是	当前的类容的状态码
position	Integer	否	当前地址的id
address	字符串	否	当前地址的名字
travelExperienceId	Integer	否	当前的旅游经验的id
strategy	字符串	否	当前的旅游经验文字
positionState	Integer	否	当前的地址的状态（1为门票，2为景点）


1.4输入参数格式
travel
  `{ 
        "departureTime": 1234,
        "daysOfPlay": 2,
        "perCapita": 2.0,
        "cover": "封面图片",
        "coverHight": 22.0,
        "coverWidth": 22.0,
        "captionTitle": "游记标题",
        "userId": 15,
        "character": 12,
        "playMethods": [],
        "seasons": [],
        "titleCatalogTravels": []
}
`

	

playMethods

"playMethods": 

`[
            {"id":"1"},{"id":"2"}
                        ]`

Seasons
  
   "seasons":
`[
            {"id":"1"},{"id":"2"}
                ]
` 
titleCatalogTravels 

  "titleCatalogTravels":`[
        			    {
        				"titleName":"第一个目录",
                		        "address": "成都市",
        				"titleDetails":[]
        			    }
        	                ]` 
titleDetails

   "titleDetails":`[
        		{"desc":"这是第二.1个目录的标题描述",
        		  "titleTextImgs":[]},
        		{"desc":"这是第二.2个目录的标题描述",
        		 "titleTextImgs":[]}
        		]`


titleTextImgs

 "titleTextImgs":`[
                        {"state":3,
                         "strategy":"这是旅游经验"},	
                        {"describe":"图片地址",
                         "state":2,
                         "height":12.3,
                         "width":10.24,
                         "img":"http://192.168.1.1.0/date/name",
                         "position":"13",
                         "positionState:}
        	         ]`

1.5 输出参数格式
`{
"code": 2000,"message": "请求成功"
}`
 

参数	参数类型	是否必须	描述
Code	Integer	是	当前请求的

1.6，错误提示
 
状态码	错误信息
5001	表市保存游记失败
5002	保存游记的玩法攻略的时候出错
5003	 插入时节的时候出错
5004	插入目录的集合的时候出错
5005	在存入目录里面的标题的时候出错
5006	在插入最里层的图文详情的时候出错