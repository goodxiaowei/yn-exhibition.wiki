# 1 about the event 关于展会
url: http://47.94.174.103:8800/aboutExent<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response: <br>
### 成功
{<br>
  "code": 200,<br>
  "msg": "请求成功",<br>
  "data": {<br>
    "id": "cn1",             <br>                                     
    "titel": "中国医疗健康（印尼）品牌展",<br>
    "twoTitel": "国家商务部主办的首个海外健康产品及医疗产品专业主题展会",<br>
    "imge": "http://47.94.174.103:8088/userfiles/1/images/about/imge/2018/01/AbouttheEvent.png",<br>
    "eventDate": "2018年11月28-30日",<br>
    "location": "印尼雅加达国际展览中心",<br>
    "featuredRange": "传统医药保健品【传统药材、传统保健品、功能产品、有机食品】<br>医疗产品【医用耗材、诊疗设备、实验室仪器及耗材】<br>家庭护理与关爱【家用康复与护理、妇幼产品、养生养老】<br>医疗健康服务【健康管理与咨询、针灸推拿、电子商务、互联网+、第三方认证服务】",<br>
    "exhibitionScope": "主论坛+东盟中医药学术大会",<br>
    "visitorProfile": "中药产品、医疗器械、按摩器具、家庭护理等产品的生产商和贸易公司；<br>提供医疗健康服务和咨询的公司和机构；",
    "productCategories": "【政府】印尼卫生部、工贸部、药监局、中国驻东盟使团、中国驻印尼大使馆等；<br>【渠道】印尼直销企业、电商平台、大型商超和市场、进口商、采购商、医院、连锁药店、诊所、各相关行业机构等；<br>【媒体】当地英文、印尼文、中文主流报刊、杂志、电视、广播、户外广告、手机终端媒体及门户网站；医疗和健康行业权威媒体；",<br>
    "featuredPavilions": "【21世纪海上丝绸之路-健康先行】<br>【立足印尼，辐射东盟】 <br>【2.58亿人口，2000万华人】<br>【权威组织精心打造】<br>【政府重点项目支撑】",<br>
    "exhibitionFeatures": "中华人民共和国商务部",<br>
    "organizer": "商务部外贸发展事务局<br>中国医药保健品进出口商会",<br>
    "lan": "0",<br>
    "delFlag": "0"<br>
  }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 2 about us 关于我们
url: http://47.94.174.103:8800/aboutUs<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response: <br>
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": [<br>
        {<br>
            "id": "330e00fdd36e4872afaa44c091b2b5df",<br>
            "organizers": "",<br>
            "titel": "商务部外贸发展事务局",<br>
            "content": "外贸发展事务局成立于2003年，是直属中华人民共和国商务部的政策执行和对外贸易促进机构，致力于全面贯彻执行国家的相关政策，提供与外贸发展有关的公共服务, 搭建各类贸易促进平台, 促进中国与世界各国企业间的交流合作，提升中国企业的国际竞争力，推动中国对外贸易的全面、协调、可持续发展。",<br>
            "logo": "http://47.94.174.103:8088/userfiles/2/images/about/logo/2018/05/%E8%B4%B8%E5%8F%91%E5%B1%80LOGO.jpg",<br>
            "sort": 1,<br>
            "createDate": "2018-01-29 11:55:17.0",<br>
            "updateDate": "2018-05-17 15:07:46.0",<br>
            "lan": "0",<br>
            "delFlag": "0"<br>
        },<br>
        {<br>
            "id": "a9e13cab39c94f1c9838ee0b6f4355db",<br>
            "organizers": "",<br>
            "titel": "中国医药保健品进出口商会",<br>
            "content": "中国医药保健品进出口商会（简称医保商会）成立于1989年，是经国务院批准，由医药保健品研发、生产、贸易企业及有关机构组成的全国最大的医药行业组织。直属于中华人民共和国商务部，业务范围涵盖中药材饮片、植物提取物、中成药、西药原料、西成药、生化药、医院诊断设备、保健康复器材、医用敷料、保健品、功能性化妆品等诸多领域。现有会员2400余家，囊括国内外众多颇具代表性和影响力的医药保健品企业。具有最专业的贸易和投资促进职能，是沟通政府与企业，联系国内外市场，代言医药行业最直接、最权威的行业组织。",<br>
            "logo": "http://47.94.174.103:8088/userfiles/1/images/about/logo/2018/01/about1.png",<br>
            "sort": 2,<br>
            "createDate": "2018-01-29 11:55:37.0",<br>
            "updateDate": "2018-05-17 15:08:31.0",<br>
            "lan": "0",<br>
            "delFlag": "0"<br>
        }<br>
    ],<br>
    "pageNum": 1,<br>
    "pageSize": 2,<br>
    "pageCount": 1,<br>
    "totalCount": 2<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 2 exhibitTeam  我们的团队
url: http://47.94.174.103:8800/exhibitTeam<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response: <br>
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": [<br>
        {<br>
            "id": "97b7c93f8e9445b2ba46f9a14f620e66",<br>
            "name": "Chunhong HE",<br>
            "image": "http://47.94.174.103:8088/userfiles/2/images/exhibit/image/2018/03/max123456.jpg",<br>
            "phone": "+86 10 58036322",<br>
            "mail": "hechh@cccmhpie.org.cn",<br>
            "sort": 1,<br>
            "lan": "1",<br>
            "delFlag": "0",<br>
            "updateDate": "2018-04-10 13:19:11.0"<br>
        },<br>
        {<br>
            "id": "31be49de8d7948ae9403eb38f06706dd",<br>
            "name": "Danni Liu",<br>
            "image": "http://47.94.174.103:8088/userfiles/2/images/exhibit/image/2018/03/untitled_.png",<br>
            "phone": "+86 10 58036285",<br>
            "mail": "liudanni@cccmhpie.org.cn",<br>
            "sort": 2,<br>
            "lan": "1",<br>
            "delFlag": "0",<br>
            "updateDate": "2018-03-21 14:56:48.0"<br>
        },<br>
        {<br>
            "id": "204612c86ad441e5b310343eef57062a",<br>
            "name": "Ally Zhang",<br>
            "image": "http://47.94.174.103:8088/userfiles/2/images/exhibit/image/2018/03/QQ20180321104519_.jpg",<br>
            "phone": "+86 10 58036223",<br>
            "mail": "zhangli@cccmhpie.org.cn",<br>
            "sort": 3,<br>
            "lan": "1",<br>
            "delFlag": "0",<br>
            "updateDate": "2018-03-21 10:51:17.0"<br>
        }<br>
    ],<br>
    "pageNum": 1,<br>
    "pageSize": 3,<br>
    "pageCount": 1,<br>
    "totalCount": 3<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>

# 3 conferenceEvents 同期活动
url: http://47.94.174.103:8800/conferenceEvents<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

param: pageNum<br>
required: true<br>
type: Integer
default: 1<br>
comment: 起始页<br>

param: pageSize<br>
required: true<br>
type: Integer
default:8<br>
comment: 每页显示记录数<br>

## response: <br>
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": [<br>
        {<br>
            "id": "111d6673a1fc42c783c2dd1d3e666037",<br>
            "organizer": "主论坛",<br>
            "nem": "2",<br>
            "link": "http://47.94.174.103:8088/web/cn/registration.html?conference=56b3e5eb1f34417a82bd8bf76192654e",<br>
            "eventName": "大会主论坛",<br>
            "eventDate": "2018年11月28日上午",<br>
            "location": "雅加达国际展览中心会议楼6楼",<br>
            "sort": 2,<br>
            "createDate": "2018-01-29 14:55:11.0",<br>
            "updateDate": "2018-05-25 13:34:42.0",<br>
            "lan": "0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        },<br>
        {<br>
            "id": "e99d704768e14673866e454e0344c869",<br>
            "organizer": "主论坛",<br>
            "nem": "3",<br>
            "link": "http://47.94.174.103:8088/web/cn/registration.html?conference=56b3e5eb1f34417a82bd8bf76192654e",<br>
            "eventName": "传统药政策监管",<br>
            "eventDate": "2018年11月28日-29日",<br>
            "location": "雅加达国际展览中心会议楼6楼",<br>
            "sort": 3,<br>
            "createDate": "2018-05-17 14:28:16.0",<br>
            "updateDate": "2018-05-25 13:34:47.0",<br>
            "lan": "0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        },<br>
        {<br>
            "id": "56b3e5eb1f34417a82bd8bf76192654e",<br>
            "organizer": "开幕式",<br>
            "nem": "1",<br>
            "link": "http://47.94.174.103:8088/web/cn/registration.html?conference=56b3e5eb1f34417a82bd8bf76192654e",<br>
            "eventName": "开幕式及巡馆",<br>
            "eventDate": "2018年11月28日上午9:30",<br>
            "content": "<p>开幕式及主论坛</p>",<br>
            "location": "雅加达国际展览中心主楼一楼大厅",<br>
            "sort": 1,<br>
            "createDate": "2018-05-17 14:33:10.0",<br>
            "updateDate": "2018-05-28 14:41:56.0",<br>
            "lan": "0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        },<br>
        {<br>
            "id": "c7c15ef2836249fc87174f6176f0d07e",<br>
            "organizer": "主论坛",<br>
            "nem": "4",<br>
            "link": "http://47.94.174.103:8088/web/cn/registration.html?conference=56b3e5eb1f34417a82bd8bf76192654e",<br>
            "eventName": "医疗器械行业监管",<br>
            "eventDate": "2018年11月29日",<br>
            "location": "雅加达国际展览中心会议楼6楼",<br>
            "sort": 4,<br>
            "createDate": "2018-05-17 14:37:50.0",<br>
            "updateDate": "2018-05-25 13:34:58.0",<br>
            "lan": "0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        },<br>
        {<br>
            "id": "b43b9b7a213748ccb4b30b405655242c",<br>
            "organizer": "行业论坛",<br>
            "nem": "5",<br>
            "link": "http://47.94.174.103:8088/web/cn/registration.html?conference=56b3e5eb1f34417a82bd8bf76192654e",<br>
            "eventName": "中医药学术大会",<br>
            "eventDate": "2018年11月29日",<br>
            "location": "雅加达国际展览中心A1馆体验区",<br>
            "sort": 5,<br>
            "createDate": "2018-05-17 14:41:59.0",<br>
            "updateDate": "2018-05-25 13:35:07.0",<br>
            "lan": "0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        },<br>
        {<br>
            "id": "5403bc74494747e2afbbc5827b33d521",<br>
            "organizer": "对接会",<br>
            "nem": "6",<br>
            "link": "http://47.94.174.103:8088/web/cn/registration.html?conference=56b3e5eb1f34417a82bd8bf76192654e",<br>
            "eventName": "多场对接会",<br>
            "eventDate": "2018年11月28-30日",<br>
            "location": "雅加达国际展览中心A1馆体验区",<br>
            "sort": 6,<br>
            "createDate": "2018-05-17 14:43:33.0",<br>
            "updateDate": "2018-05-25 13:35:12.0",<br>
            "lan": "0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        }<br>
    ],<br>
    "pageNum": 1,<br>
    "pageSize": 6,<br>
    "pageCount": 1,<br>
    "totalCount": 6<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 4 exhibitWhyList 参展-为何参展
url: http://47.94.174.103:8800/exhibitWhy<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response: <br>
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": {<br>
        "id": "cn1",<br>
        "sort": "why",<br>
        "title": "印尼市场优势",<br>
        "concent": "<p><span style=\"font-family: 微软雅黑, \" microsoft=\"\"></span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><strong><span style=\"font-family:宋体;color:#31859B\"></span></strong></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><strong><span style=\"font-family:宋体;color:#31859B\">经济增长稳定</span></strong><strong><span style=\"font-family:&#39;Arial&#39;,sans-serif;color:#31859B\">&nbsp; </span></strong><strong><span style=\"font-family:宋体;color:#31859B\">市场潜力巨大</span></strong></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>东南亚最大的经济体</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span><span style=\"font-family: Arial, sans-serif\">“</span>一带一路<span style=\"font-family: Arial, sans-serif\">”</span>战略支点国家</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>经济保持较快稳定增长</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>人口超过<span style=\"font-family: Arial, sans-serif\">2.58</span>亿</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>拥有<span style=\"font-family: Arial, sans-serif\">1500-2000</span>万华人市场</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>强大的消费能力和市场需求</span></p><p style=\"margin: 5px 0\"><span style=\"font-family: Arial, sans-serif\">&nbsp;</span></p><p style=\"margin: 5px 0\"><strong><span microsoft=\"\"><span style=\"font-family:宋体;color:#31859B\">健康养生认知度高</span></span></strong><strong><span style=\"font-family:&#39;Arial&#39;,sans-serif;color:#31859B\">&nbsp; </span></strong><strong><span style=\"font-family:宋体;color:#31859B\">医疗产品依赖进口</span></strong></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>海外最具潜力的健康养生、传统医药市场</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>丰富的南药资源</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>医疗产品刚性需求旺盛，进口依赖度高</span></p><p style=\"margin: 5px 0\"><span style=\"font-family: Arial, sans-serif\">&nbsp;</span></p><p style=\"margin: 5px 0\"><strong><span microsoft=\"\"><span style=\"font-family:宋体;color:#31859B\">市场需求增长快</span></span></strong><strong><span style=\"font-family:&#39;Arial&#39;,sans-serif;color:#31859B\">&nbsp; </span></strong><strong><span style=\"font-family:宋体;color:#31859B\">医药市场进入高增长期</span></strong></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>拟建立全民医疗保障</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span microsoft=\"\"><span style=\"font-size: 13px;font-family: Symbol\">·<span style=\"font-variant-numeric: normal;font-variant-east-asian: normal;font-stretch: normal;font-size: 9px;line-height: normal;font-family: &#39;Times New Roman&#39;\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></span>将升级改造数百家公立医院</span></p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><br/></p><p>&nbsp;</p><p style=\"margin-top:5px;margin-right:0;margin-bottom:5px;margin-left: 0\"><span style=\"font-family: 微软雅黑, \" microsoft=\"\"><br/></span><br/></p>",<br>
        "image": "http://47.94.174.103:8088/userfiles/2/images/exhibit/image/2018/05/timg.jpg",<br>
        "link": "http://www.lezhan.com.cn/Web/ExhibitionInfo/CompanyEnroll.aspx?ExhibitionID=758&amp;ApplyType=2&amp;GetType=",<br>
        "lan": "0",<br>
        "delFlag": "0",<br>
        "updateDate": "2018-05-22 11:33:18.0"<br>
    }<br>
}<br>

### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 4 exhibitorFloorplan 参展-展位图
url: http://47.94.174.103:8800/exhibitorFloorplan<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response: <br>
### 成功
{<br>
  "code": 200,<br>
  "msg": "请求成功",<br>
  "data": {<br>
    "id": "cn1",<br>
    "title": "展位图",<br>
    "flTime": "2018/1/23",<br>
    "image": <br>"http://47.94.174.103:8088/userfiles/2/images/exhibitor/image/2018/05/QQ%E5%9B%BE%E7%89%8720180517141716.png",<br>
    "lan": "0",<br>
    "updateDate": "2018-05-17 14:17:27.0",<br>
    "delFlag": "0"<br>
  }<br>
}<br>

### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>

# 5 exhibitorList 展商名单
url: http://47.94.174.103:8800/exhibitorList<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br><br>

param: title<br>
required: false<br>
comment: 标题 模糊查询<br>

param: pageNum<br>
required: true<br>
type: Integer
default: 1<br>
comment: 起始页<br>

param: pageSize<br>
required: true<br>
type: Integer
default:8<br>
comment: 每页显示记录数<br>

## response: <br>
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": [<br>
        {<br>
            "id": "c2e181ae86c84ee19ee3dc42a76698f6",<br>
            "title": "福建荣耀健身器材有限公司",<br>
            "region": "福州",<br>
            "standNo": "",<br>
            "image": "",<br>
            "content": "",<br>
            "products": "",<br>
            "categoies": "",<br>
            "lan": "0",<br>
            "sort": 79,<br>
            "top": "0",<br>
            "createDate": "2018-08-15 13:26:09.0",<br>
            "updateDate": "2018-08-15 13:26:09.0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        },<br>
        {<br>
            "id": "d82322b4f2a44942b8d3b059bbcf82fd",<br>
            "title": "中天（中国）工业有限公司",<br>
            "region": "",<br>
            "standNo": "",<br>
            "image": "",<br>
            "content": "",<br>
            "products": "",<br>
            "categoies": "",<br>
            "lan": "0",<br>
            "sort": 80,<br>
            "top": "0",<br>
            "createDate": "2018-08-15 13:26:23.0",<br>
            "updateDate": "2018-08-15 13:26:23.0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        },<br>
        {<br>
            "id": "f920423e84964e51ab37ddd284a1106f",<br>
            "title": "泉州联合纸业有限公司",
            "region": "",<br>
            "standNo": "",<br>
            "image": "",<br>
            "content": "",<br>
            "products": "",<br>
            "categoies": "",<br>
            "lan": "0",<br>
            "sort": 81,<br>
            "top": "0",<br>
            "createDate": "2018-08-15 13:26:53.0",<br>
            "updateDate": "2018-08-15 13:26:53.0",<br>
            "remark": "",<br>
            "delFlag": "0"<br>
        }<br>
    ],<br>
    "pageNum": 1,<br>
    "pageSize": 3,<br>
    "pageCount": 1,<br>
    "totalCount": 3<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 6 highLight 展会特色
url: http://47.94.174.103:8800/highLight<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response:
### 成功
{<br>
  "code": 200,<br>
  "msg": "请求成功",<br>
  "data": [<br>
    {<br>
      "id": "302bd9db5a2440b888b99948fd3dc074",<br>
      "categoryId": "4",<br>
      "title": "经济增长稳定",<br>
      "link": "",<br>
      "color": "",<br>
      "image": "http://47.94.174.103:8088/userfiles/1/images/cms/article/2018/02/01.png",<br>
      "keywords": "1",<br>
      "description": "近年来，为鼓励我国企业赴境外开展投资与贸易，国家相继出台了一系列的扶持政策。&ldquo;一带一路&rdquo;战略的扎实推进，更是为企业&ldquo;走出去&rdquo;创造了良好的条件。印尼作为海上丝绸之路的重要节点国家，在东盟亦占据举足轻重的地位，其庞大的人口和消费市场对我企业有着极大的吸引力。",<br>
      "weight": 1,<br>
      "hits": 0,<br>
      "posid": "",<br>
      "customContentView": "",<br>
      "createBy": "1",<br>
      "createDate": "2018-02-01 15:41:17.0",<br>
      "updateBy": "2",<br>
      "updateDate": "2018-05-25 13:37:45.0",<br>
      "delFlag": "0"<br>
    },<br>
    {<br>
      "id": "b61df21e833d4d2faaff9f640e833f4f",<br>
      "categoryId": "4",<br>
      "title": "展会初步方案",<br>
      "link": "",<br>
      "color": "",<br>
      "image": "http://47.94.174.103:8088/userfiles/1/images/cms/article/2018/02/02.png",<br>
      "keywords": "1",<br>
      "description": "在印尼举办品牌展具有多重意义。印尼是&ldquo;一带一路&rdquo;的重要国家，该倡议中的&ldquo;一路&rdquo;就是习近平主席2013年10月访问印尼时首次提出的。印尼是东南亚最大的经济体，也是东盟最大的经济体。",<br>
      "weight": 3,<br>
      "hits": 0,<br>
      "posid": "",<br>
      "customContentView": "",<br>
      "createBy": "1",<br>
      "createDate": "2018-02-01 15:41:32.0",<br>
      "updateBy": "2",<br>
      "updateDate": "2018-05-17 14:58:21.0",<br>
      "delFlag": "0"<br>
    },<br>
    {<br>
      "id": "db4971f8cfbf445789d369d3fd4e2cda",<br>
      "categoryId": "4",<br>
      "title": "项目背景",<br>
      "link": "",<br>
      "color": "",<br>
      "image": "http://47.94.174.103:8088/userfiles/1/images/cms/article/2018/02/03.png",<br>
      "keywords": "1",<br>
      "description": "印尼是东南亚最大的经济体，也是东盟最大的经济体，当前经济保持较快稳定增长，人口超过2.58亿，仅次于中国、印度、美国，位居全球第四位。据统计，印尼有约1500-2000万华人，约占海外华人的三分之一，具有强大的消费能力。",<br>
      "weight": 2,<br>
      "hits": 0,<br>
      "posid": "",<br>
      "customContentView": "",<br>
      "createBy": "1",<br>
      "createDate": "2018-02-01 15:41:52.0",<br>
      "updateBy": "2",<br>
      "updateDate": "2018-05-17 14:54:16.0",<br>
      "delFlag": "0"<br>
    }<br>
  ],<br>
  "pageNum": 1, //当前页码<br>
  "pageSize": 3, //每页显示记录数<br>
  "pageCount": 1, //总页数<br>
  "totalCount": 3 //总记录数<br>
}
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>



# 7 home 首页 -homeLogo
url: http://47.94.174.103:8800/homeLogo <br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response:
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": {<br>
        "id": "cn1",<br>
        "logo": "http://47.94.174.103:8088/userfiles/1/images/home/logo/2018/02/zhanhuilogo.png",<br>
        "times": "2018年3月8号",<br>
        "wheres": "印度尼西亚,雅加达",<br>
        "lan": "0",<br>
        "remarks": "",<br>
        "bookAStand": "http://www.lezhan.com.cn/Web/ExhibitionInfo/CompanyEnroll.aspx?ExhibitionID=758&amp;ApplyType=2&amp;GetType="<br>
    }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 7 home 首页 -homeShow 
url: http://47.94.174.103:8800/homeShow <br>
type: GET<br>
param: language<br>
type: String
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br><br>

1 Traditional Health Care Products<br>
3 Home Care<br>
4 Health and Medical Services<br>

## response:
### 成功
{<br>
    "code":200,<br>
    "msg":"请求成功",<br>
    "data":{<br>
        "medicallHomeShowList": //Medical Products[<br>
            {<br>
                "id":"4142d5f78cba4a0d861c3d1565de77dc",<br>
                "categoryId":"医疗产品",<br>
                "title":"医用耗材",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/2-1.png",<br>
                "lan":"0",<br><br>
                "sort":21,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:25:33.0",<br>
                "updateDate":"2018-05-17 15:20:43.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"c62344f0aacc4d79a35f88ee7b84bf54",<br>
                "categoryId":"医疗产品",<br>
                "title":"诊疗设备",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/2-2.png",<br>
                "lan":"0",<br>
                "sort":22,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:25:46.0",<br>
                "updateDate":"2018-05-17 15:20:47.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"cfaf60d1a2d6445395a04befb3992285",<br>
                "categoryId":"医疗产品",<br>
                "title":"实验室仪器及耗材",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/2-3.png",<br>
                "lan":"0",<br>
                "sort":23,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:26:03.0",<br>
                "updateDate":"2018-05-17 15:20:52.0",<br>
                "delFlag":"0"<br>
            }<br>
        ],<br>
        "healthHomeShowList"://Health and Medical Services[<br>
            {<br>
                "id":"458198f3ca1041e0bf94fe0549ae4677",<br>
                "categoryId":"医疗健康服务",<br>
                "title":"健康管理与咨询",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/4-1.png",<br>
                "lan":"0",<br>
                "sort":41,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:26:14.0",<br>
                "updateDate":"2018-05-17 15:21:07.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"04f44de4775947fcae439f8da110be4c",<br>
                "categoryId":"医疗健康服务",<br>
                "title":"针灸推拿",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/02/545.png",<br>
                "lan":"0",<br>
                "sort":42,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:27:08.0",<br>
                "updateDate":"2018-05-17 15:21:14.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"411347e71a2848b58c8e40390fcb1ef6",<br>
                "categoryId":"医疗健康服务",<br>
                "title":"电子商务，互联网+",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/4-3.png",<br>
                "lan":"0",<br>
                "sort":43,<br>
                "useType":1,<br>
                "createDate":"2018-01-30 17:52:03.0",<br>
                "updateDate":"2018-05-17 15:21:19.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"95038cbb379943da841760510bcd6210",<br>
                "categoryId":"医疗健康服务",<br>
                "title":"第三方认证服务",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/4-4.png",<br>
                "lan":"0",<br>
                "sort":44,<br>
                "useType":1,<br>
                "createDate":"2018-01-30 17:52:29.0",<br>
                "updateDate":"2018-05-17 15:21:23.0",<br>
                "delFlag":"0"<br>
            }<br>
        ],<br>
        "homeCareHomeShowList":[//Home Care<br>
            {<br>
                "id":"bcd1a1ea22194fb5b897752e6abce035",<br>
                "categoryId":"家庭护理与关爱",<br>
                "title":"家用康复与护理",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/3-1.png",<br>
                "lan":"0",<br>
                "sort":31,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:26:29.0",<br>
                "updateDate":"2018-05-17 15:20:56.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"e23448f6711b405cb73d89312c123bc1",<br>
                "categoryId":"家庭护理与关爱",<br>
                "title":"妇幼产品",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/3-2.png",<br>
                "lan":"0",<br>
                "sort":32,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:26:42.0",<br>
                "updateDate":"2018-05-17 15:20:59.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"0d65b5f15fe14ea0946892a12e1702d2",<br>
                "categoryId":"家庭护理与关爱",<br>
                "title":"养生养老",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/3-3.png",<br>
                "lan":"0",<br>
                "sort":33,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:26:57.0",<br>
                "updateDate":"2018-05-17 15:21:03.0",<br>
                "delFlag":"0"<br>
            }<br>
        ],<br>
        "traditionalHomeShowList":[//Traditional Health Care Products<br>
            {<br>
                "id":"802f700e583044b089a40d585a8d7860",<br>
                "categoryId":"传统医药保健品",<br>
                "title":"传统草药",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/1-1.png",<br>
                "lan":"0",<br>
                "sort":11,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:21:46.0",<br>
                "updateDate":"2018-05-17 15:20:25.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"8ae8db329ead43e88c3fbe2a3d2dd8c0",<br>
                "categoryId":"传统医药保健品",<br>
                "title":"传统保健品",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/1-2.png",<br>
                "lan":"0",<br>
                "sort":12,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:22:11.0",<br>
                "updateDate":"2018-05-17 15:20:29.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"e4943b19da6a47fbbdec212df4cf92a5",<br>
                "categoryId":"传统医药保健品",<br>
                "title":"功能产品",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/1-3.png",<br>
                "lan":"0",<br>
                "sort":13,<br>
                "useType":1,<br><br>
                "createDate":"2018-01-29 11:22:34.0",<br>
                "updateDate":"2018-05-17 15:20:34.0",<br>
                "delFlag":"0"<br>
            },<br>
            {<br>
                "id":"2773fa416c184ff09160e1c4c139fb11",<br>
                "categoryId":"传统医药保健品",<br>
                "title":"有机食品",<br>
                "content":"",<br>
                "image":"http://47.94.174.103:8088/userfiles/1/images/home/image/2018/01/1-4.png",<br>
                "lan":"0",<br>
                "sort":14,<br>
                "useType":1,<br>
                "createDate":"2018-01-29 11:22:57.0",<br>
                "updateDate":"2018-05-17 15:20:38.0",<br>
                "delFlag":"0"<br>
            }<br>
        ]<br>
    }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 7 home 首页 -homeFocusImage 焦点图
url: http://47.94.174.103:8800/homeFocusImage <br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response:
### 成功
{<br>
  "code": 200,<br>
  "msg": "请求成功",<br>
  "data": {<br>
    "focusImage": //焦点图{<br>
      "id": "enhome1",<br>
      "imageName": "首页焦点图",<br>
      "imageDesc": "The must-attend show on health and well-being！",<br>
      "imageContent": "<p>Indonesia is the largest economy in Southeast Asia and ASEAN, and the fulcrum of the &quot;Belt and Road&quot; strategy.</p><p>&nbsp;</p><p>At present its economy maintains steady growth, with a population of more \r\nthan 258 million, ranking fourth in the world and right after China, \r\nIndia, and the US.Statistics show that Indonesia has about \r\n15-20 million Chinese, one third of overseas Chinese, representing \r\nstrong consumption capacity and huge market demands.</p><p><br/></p>",<br>
      "imageNum": 1,<br>
      "useType": 2,<br>
      "createId": "",<br>
      "createDate": "2018-01-26 22:11:41.0",<br>
      "imageUrl": "http://47.94.174.103:8088/userfiles/2/images/focus/focusImage/2018/05/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20180530141455.jpg",<br>
      "imagePath": "//47.94.174.103:8088/userfiles/2/images/focus/focusImage/2018/05/%E5%BE%AE%E4%BF%A1%E5%9B%BE%E7%89%87_20180530141455.jpg",<br>
      "imageHref": "",<br>
      "positionType": 1<br>
    },<br>
    "homeLogo": {<br>
      "id": "en1",<br>
      "logo": "http://47.94.174.103:8088/userfiles/1/images/home/logo/2018/02/zhanhuilogo.png",<br>
      "times": "28-30 November 2018",<br>
      "wheres": "Jakarta,Indonesia",<br>
      "lan": "1",<br>
      "remarks": "",<br>
      "bookAStand": "http://www.lezhan.com.cn/Web/ExhibitionInfo/CompanyEnroll.aspx?ExhibitionID=758&amp;ApplyType=2&amp;GetType="
    }<br>
  }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>

# 7 home 首页 -homeLogoEWM 二维码 最下面
url: http://47.94.174.103:8800/homeLogoEWM <br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response:
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": {<br>
        "id": "ewmcn",<br>
        "logo": "http://47.94.174.103:8088/userfiles/1/images/home/logo/2018/03/1520942264.png",<br>
        "times": "Nov.28-30,2018",<br>
        "wheres": "Jakarta International Expo",<br>
        "lan": "1",<br>
        "remarks": "",<br>
        "bookAStand": "Contact: Fitria Tarmizie"<br>
    }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>

# 9 vistorFAQ 参观常见问题
url: http://47.94.174.103:8800/vistorFAQ<br>
type: GET<br>
param: language<br>
required: true<br>
default: "C"<br>
comment: 切换中英文 "C" 中文 "E" 英文<br>

## response:
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": {<br>
        "dateVisiterFeqList": [<br>//Date &amp; location(时间和日期)
            {<br>
                "id": "7c08afc642af41248095258935a214b0",<br>
                "title": "时间和日期",<br>
                "faq": "展馆地址在哪里?",<br>
                "explanation": "<p>雅加达国际展览中心</p><p>地址：Gedung Pusat Niaga ( Trade Mart Building ) Arena JIEXPO Kemayoran Jakarta 10620 INDONESIA</p><p><br/></p>",<br>
                "sort": 1,<br>
                "lan": "0",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "7e0a7ac8b3084bf2aa2a6e815eb46f75",<br>
                "title": "时间和日期",<br>
                "faq": "展会开始时间和结束时间?",<br>
                "explanation": "<p>2018年11月28日上午10点-下午18点</p><p>2018年11月29日上午10点-下午18点</p><p>2018年11月30日上午10点-下午16点</p>",<br>
                "sort": 2,<br>
                "lan": "0",<br>
                "delFlag": "0"<br>
            }<br>
        ],<br>
        "registerVisiterFeqList": [<br> //Event Registration(活动注册)
            {<br>
                "id": "07d0d69c9083464e9101f24bbcebac04",<br>
                "title": "活动注册",<br>
                "faq": "如何注册参展?",<br>
                "explanation": "<p>您可以在网站首页右上角点击“展位预订”报名参展。</p>",<br>
                "sort": 6,<br>
                "lan": "0",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "15017792889b40498580db5b0a4cfa4b",<br>
                "title": "活动注册",<br>
                "faq": "我在哪里可以看到参展商的概况?",<br>
                "explanation": "<p>请参见网站参展商列表。</p>",<br>
                "sort": 4,<br>
                "lan": "0",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "bc5b1b61446d41e1ae0b6e45f34c0c0b",<br>
                "title": "活动注册",<br>
                "faq": "我可以免费参观吗?",<br>
                "explanation": "<p>您可以免费参观展会，但是部分同期配套活动属于收费项目，具体详见同期配套活动列表。</p>",<br>
                "sort": 5,<br>
                "lan": "0",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "bfa3b643c43f41bba09ab6e96489b3ab",<br>
                "title": "活动注册",<br>
                "faq": "如何获取展会通行证?",<br>
                "explanation": "<p>点击网站首页右上方“观众预登记”，进入页面填写信息，以获取展会通行证。</p>",<br>
                "sort": 3,<br>
                "lan": "0",<br>
                "delFlag": "0"<br>
            }<br>
        ]<br>
    }<br>
}
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 11 timeLocation 
url: http://47.94.174.103:8800/timeLocation<br>
type: GET<br>
param: language<br>
required: true<br>
comment: "C" 中文 "E" 英文
## response:
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": {<br>
        "whenWhere": {<br>
            "id": "when0",<br>
            "sort": "when",<br>
            "title": "时间地点",<br>
            "concent": "<p>时间：2018年11月28-30日</p><p>地点：印度尼西亚 雅加达国际展览中心</p>",<br>
            "image": <br>"http://47.94.174.103:8088/userfiles/2/images/exhibit/image/2018/05/RL%60UJMB74%5D%25RWX%5B%5D22F5%5B0U.png",<br>
            "link": "http://www.lezhan.com.cn/Web/ExhibitionInfo/CompanyEnroll.aspx?ExhibitionID=758&amp;ApplyType=2&amp;GetType",<br>
            "lan": "0",<br>
            "delFlag": "0",<br>
            "updateDate": "2018-05-25 13:27:28.0"<br>
        },<br>
        "travelInformation": {<br>
            "id": "travel0",<br>
            "sort": "travel",<br>
            "title": "旅行计划",<br>
            "concent": "<table cellspacing=\"0\" cellpadding=\"0\" width=\"652\"><tbody><tr style=\";height:15px\" class=\"firstRow\"><td width=\"123\" valign=\"top\" style=\"border-width: 1px; border-color: windowtext; background: rgb(191, 191, 191); padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><strong><span style=\";font-family:宋体\">日期</span></strong></p></td><td width=\"350\" valign=\"top\" style=\"border-top-width: 1px; border-right-width: 1px; border-bottom-width: 1px; border-top-color: windowtext; border-right-color: windowtext; border-bottom-color: windowtext; border-left: none; background: rgb(191, 191, 191); padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><strong><span style=\";font-family:宋体\">行程</span></strong></p></td></tr><tr style=\";height:67px\"><td width=\"123\" style=\"border-right-width: 1px; border-bottom-width: 1px; border-left-width: 1px; border-right-color: windowtext; border-bottom-color: windowtext; border-left-color: windowtext; border-top: none; padding: 0px 7px;\" height=\"67\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><span style=\";font-family:宋体\">11</span><span style=\";font-family:宋体\">月26日</span></p></td><td width=\"350\" style=\"border-top: none; border-left: none; border-bottom-width: 1px; border-bottom-color: windowtext; border-right-width: 1px; border-right-color: windowtext; padding: 0px 7px;\" height=\"67\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><strong><span style=\";font-family:宋体\">北京/上海</span></strong><strong><span style=\";font-family:Webdings\">ñ</span></strong><strong> </strong><strong><span style=\";font-family:宋体\">雅加达 &nbsp;</span></strong></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">GA891&nbsp;&nbsp; </span><span style=\";font-family:宋体\">北京---雅加达&nbsp;&nbsp; 0645---1310</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">GA895&nbsp;&nbsp; </span><span style=\";font-family:宋体\">上海---雅加达&nbsp;&nbsp; 1005---1525</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">搭乘国际航班飞往雅加达，抵达后接机，晚餐后回酒店。&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; </span></p></td></tr><tr style=\";height:24px\"><td width=\"123\" style=\"border-right-width: 1px; border-bottom-width: 1px; border-left-width: 1px; border-right-color: windowtext; border-bottom-color: windowtext; border-left-color: windowtext; border-top: none; padding: 0px 7px;\" height=\"24\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><span style=\";font-family:宋体\">11</span><span style=\";font-family:宋体\">月27日</span></p></td><td width=\"350\" style=\"border-top: none; border-left: none; border-bottom-width: 1px; border-bottom-color: windowtext; border-right-width: 1px; border-right-color: windowtext; padding: 0px 7px;\" height=\"24\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><strong><span style=\";font-family:宋体\">A</span></strong><strong><span style=\";font-family:宋体\">行程：</span></strong></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">参观考察印尼连锁药店或医院</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><strong><span style=\";font-family:宋体\">B</span></strong><strong><span style=\";font-family:宋体\">行程：</span></strong></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">上午布展，下午游览印尼缩影公园，参观苏哈托博物馆。</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">晚餐后回酒店休息。&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </span></p></td></tr><tr style=\";height:15px\"><td width=\"123\" style=\"border-right-width: 1px; border-bottom-width: 1px; border-left-width: 1px; border-right-color: windowtext; border-bottom-color: windowtext; border-left-color: windowtext; border-top: none; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><span style=\";font-family:宋体\">11</span><span style=\";font-family:宋体\">月28日</span></p></td><td width=\"350\" style=\"border-top: none; border-left: none; border-bottom-width: 1px; border-bottom-color: windowtext; border-right-width: 1px; border-right-color: windowtext; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">10:00---18:00 </span><span style=\";font-family:宋体\">参展</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">午餐送盒饭到展馆，晚餐后回酒店。&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; </span></p></td></tr><tr style=\";height:15px\"><td width=\"123\" style=\"border-right-width: 1px; border-bottom-width: 1px; border-left-width: 1px; border-right-color: windowtext; border-bottom-color: windowtext; border-left-color: windowtext; border-top: none; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><span style=\";font-family:宋体\">11</span><span style=\";font-family:宋体\">月29日</span></p></td><td width=\"350\" style=\"border-top: none; border-left: none; border-bottom-width: 1px; border-bottom-color: windowtext; border-right-width: 1px; border-right-color: windowtext; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">10:00---18:00 </span><span style=\";font-family:宋体\">参展</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">午餐送盒饭到展馆，晚餐后回酒店。&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; </span></p></td></tr><tr style=\";height:15px\"><td width=\"123\" style=\"border-right-width: 1px; border-bottom-width: 1px; border-left-width: 1px; border-right-color: windowtext; border-bottom-color: windowtext; border-left-color: windowtext; border-top: none; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><span style=\";font-family:宋体\">11</span><span style=\";font-family:宋体\">月30日</span></p></td><td width=\"350\" style=\"border-top: none; border-left: none; border-bottom-width: 1px; border-bottom-color: windowtext; border-right-width: 1px; border-right-color: windowtext; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">10:00---16:00 </span><span style=\";font-family:宋体\">参展</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">午餐送盒饭到展馆，晚餐后回酒店。</span></p></td></tr><tr style=\";height:15px\"><td width=\"123\" style=\"border-right-width: 1px; border-bottom-width: 1px; border-left-width: 1px; border-right-color: windowtext; border-bottom-color: windowtext; border-left-color: windowtext; border-top: none; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><span style=\";font-family:宋体\">12</span><span style=\";font-family:宋体\">月1日</span></p></td><td width=\"350\" style=\"border-top: none; border-left: none; border-bottom-width: 1px; border-bottom-color: windowtext; border-right-width: 1px; border-right-color: windowtext; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><strong><span style=\";font-family:宋体\">雅加达/Pantara岛&nbsp; （2小时） &nbsp; </span></strong><strong><span style=\";font-family:   宋体\">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</span></strong></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\"font-family: 宋体\">早餐后前往码头，乘游艇前往Pantara岛。</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\"font-family: 宋体\">千岛群岛位于雅加达北部海域，犹如撒在碧玉盘上的一串明珠，共有岛屿110个，只有11个有居民，其余99个无固定居民，为私人拥有或开发旅游。旅游岛主要有5座，在岛上以惬意享受海水和沙滩的自由活动为主，也可以自选浮潜、潜水、摩托艇等付费项目。</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\"font-family: 宋体\">Pantara</span><span style=\"font-family: 宋体\">岛是距离雅加达最远的一座岛，岛上设施完善，有网球、篮球、桌球、足球场等，更棒的是酒吧卡拉OK里多是中文歌曲，是展会结束后休闲放松的理想选择。</span></p></td></tr><tr style=\";height:15px\"><td width=\"123\" style=\"border-right-width: 1px; border-bottom-width: 1px; border-left-width: 1px; border-right-color: windowtext; border-bottom-color: windowtext; border-left-color: windowtext; border-top: none; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:8px;margin-left:0;text-align:center\"><span style=\";font-family:宋体\">12</span><span style=\";font-family:宋体\">月2日</span></p></td><td width=\"350\" style=\"border-top: none; border-left: none; border-bottom-width: 1px; border-bottom-color: windowtext; border-right-width: 1px; border-right-color: windowtext; padding: 0px 7px;\" height=\"15\"><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><strong><span style=\";font-family:宋体\">雅加达</span></strong><strong><span style=\";font-family:Webdings\">ñ</span></strong><strong><span style=\";font-family:宋体\">北京/上海</span></strong></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\"font-family: 宋体\">早餐后自由活动，</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\"font-family: 宋体\">午餐后</span><span style=\";font-family:宋体\">14:00</span><span style=\"font-family: 宋体\">乘船返回码头，晚餐后送机场。</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">GA890&nbsp;&nbsp; </span><span style=\";font-family:宋体\">雅加达---北京&nbsp;&nbsp; 2055---0515+1</span></p><p style=\"margin-top:8px;margin-right:0;margin-bottom:   8px;margin-left:0\"><span style=\";font-family:宋体\">GA894&nbsp;&nbsp; </span><span style=\";font-family:宋体\">雅加达---上海&nbsp;&nbsp; 2355---0705+1</span></p></td></tr></tbody></table><p><br/></p>",
            "image": "http://47.94.174.103:8088/userfiles/2/images/exhibit/image/2018/05/timg(1).jpg",<br>
            "link": "http://www.lezhan.com.cn/Web/ExhibitionInfo/CompanyEnroll.aspx?ExhibitionID=758&amp;ApplyType=2&amp;GetType=",<br>
            "lan": "0",<br>
            "delFlag": "0",<br>
            "updateDate": "2018-05-22 11:36:53.0",<br>
            "travelList": [<br>
                {<br>
                    "id": 1,<br>
                    "lan": "0",<br>
                    "delFlag": "0",<br>
                    "date": "11月26日",<br>
                    "list": [<br>
                        {<br>
                            "content": "北京/上海---雅加达"<br>
                        },<br>
                        {<br>
                            "content": "GA891 北京---雅加达 0645---1310"<br>
                        },<br>
                        {<br>
                            "content": "GA895 上海---雅加达 1005---1525"<br>
                        },<br>
                        {<br>
                            "content": "搭乘国际航班飞往雅加达，抵达后接机，晚餐后回酒店。"<br>
                        }<br>
                    ]<br>
                },<br>
                {<br>
                    "id": 9,<br>
                    "lan": "0",<br>
                    "delFlag": "0",<br>
                    "date": "11月27日",<br>
                    "list": [<br>
                        {<br>
                            "content": "A行程：参观考察印尼连锁药店或医院"<br>
                        },<br>
                        {<br>
                            "content": "B行程：上午布展，下午游览印尼缩影公园，参观苏哈托博物馆。"<br>
                        },<br>
                        {<br>
                            "content": "晚餐后回酒店休息。"<br>
                        }
                    ]<br>
                },<br>
                {<br>
                    "id": 10,<br>
                    "lan": "0",<br>
                    "delFlag": "0",<br>
                    "date": "11月28日",<br>
                    "list": [<br>
                        {<br>
                            "content": "10:00---18:00 参展"<br>
                        },<br>
                        {<br>
                            "content": "午餐送盒饭到展馆，晚餐后回酒店。"<br>
                        }<br>
                    ]<br>
                },<br>
                {<br>
                    "id": 11,<br>
                    "lan": "0",<br>
                    "delFlag": "0",<br>
                    "date": "11月29日",<br>
                    "list": [<br>
                        {<br>
                            "content": "10:00---18:00 参展"<br>
                        },<br>
                        {<br>
                            "content": "午餐送盒饭到展馆，晚餐后回酒店。"<br>
                        }<br>
                    ]<br>
                },<br>
                {<br>
                    "id": 12,<br>
                    "lan": "0",<br>
                    "delFlag": "0",<br>
                    "date": "11月30日",<br>
                    "list": [<br>
                        {<br>
                            "content": "10:00---16:00 参展"<br>
                        },<br>
                        {<br>
                            "content": "午餐送盒饭到展馆，晚餐后回酒店。"<br>
                        }<br>
                    ]<br>
                },<br>
                {<br>
                    "id": 13,<br>
                    "lan": "0",<br>
                    "delFlag": "0",<br>
                    "date": "12月1日",<br>
                    "list": [<br>
                        {<br>
                            "content": "雅加达/Pantara岛 （2小时）"<br>
                        },<br>
                        {<br>
                            "content": "早餐后前往码头，乘游艇前往Pantara岛。"<br>
                        }<br>
                    ]<br>
                },<br>
                {<br>
                    "id": 14,<br>
                    "lan": "0",<br>
                    "delFlag": "0",<br>
                    "date": "12月2日",<br>
                    "list": [<br>
                        {<br>
                            "content": "雅加达---北京/上海"<br>
                        },<br>
                        {<br>
                            "content": "早餐后自由活动，"<br>
                        },<br>
                        {<br>
                            "content": "午餐后14:00乘船返回码头，晚餐后送机场。"<br>
                        },<br>
                        {<br>
                            "content": "GA890 雅加达---北京 2055---0515+1"<br>
                        },<br>
                        {<br>
                            "content": "GA894 雅加达---上海 2355---0705+1"<br>
                        }<br>
                    ]<br>
                },<br>
                {<br>
                    "id": 15,<br>
                    "lan": "0",<br>
                    "delFlag": "0",<br>
                    "list": [<br>
                        {<br>
                            "content": "千岛群岛位于雅加达北部海域，犹如撒在碧玉盘上的一串明珠，共有岛屿110个，只有11个有居民，其余99个无固定居民，为私人拥有或开发旅游。旅游岛主要有5座，在岛上以惬意享受海水和沙滩的自由活动为主，也可以自选浮潜、潜水、摩托艇等付费项目。"<br>
                        },<br>
                        {<br>
                            "content": "Pantara岛是距离雅加达最远的一座岛，岛上设施完善，有网球、篮球、桌球、足球场等，更棒的是酒吧卡拉OK里多是中文歌曲，是展会结束后休闲放松的理想选择。"<br>
                        }<br>
                    ]<br>
                }<br>
            ]<br>
        }<br>
    }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>

# 10 visiterOption Vistor visitor Registration注册页面选项
url: http://47.94.174.103:8800/visiterOption<br>
type: GET<br>
param: language<br>
required: true<br>
comment: "C" 中文 "E" 英文
## request: <br>
## response:
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": {<br>
        "areaList": [//Your Interest Area on CHEXPO ASEAN (Multiple) 多选框<br>
            {<br>
                "id": "00bb5f6b17024584bef5c3a301415c7d",<br>
                "name": "Traditional herbal products",<br>
                "category": "0",//分类<br>
                "sort": 1,//排序 正序排列<br>
                "lan": "1",//语言 0 中文 1 英文<br>
                "delFlag": "0" //数据状态 0 有效 1 无效<br>
            },<br>
            {<br>
                "id": "9633027ac1fc4ad19a8663946669a8c1",<br>
                "name": "Traditional patent medicines",<br>
                "category": "0",<br>
                "sort": 2,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "27b74237d2cb42de8072f1dd043b1e1e",<br>
                "name": "Functional products",<br>
                "category": "0",<br>
                "sort": 3,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "9a206ccd134949ebb780385f6122dd72",<br>
                "name": "Organic food",<br>
                "category": "0",<br>
                "sort": 4,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "5d5f5f29cbbf4d55a91437befd0c72c6",<br>
                "name": "Medical consumables",<br>
                "category": "0",<br>
                "sort": 5,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "834cf7cbfdc847a38d214983e2abb043",<br>
                "name": "Diagnostic devices",<br>
                "category": "0",<br>
                "sort": 6,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "e2875a98b9494339ab1f70b6c19e7270",<br>
                "name": "Laboratory equipment and materials",<br>
                "category": "0",<br>
                "sort": 7,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "8824da40b0c94cf8bdbdbcbef1782ccc",<br>
                "name": "Household rehabilitation and care",<br>
                "category": "0",<br>
                "sort": 8,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "afb156d529404dee83fbdfec421f8a00",<br>
                "name": "Women and Children Products",<br>
                "category": "0",<br>
                "sort": 9,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "25899a6e7c8746fdb80f4b4f9cb999aa",<br>
                "name": "Life care and elderly care",<br>
                "category": "0",<br>
                "sort": 10,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "cc0070e8d49447f4b51c90341111c4f0",<br>
                "name": "Health management and consultation",<br>
                "category": "0",<br>
                "sort": 11,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "2577e4fb77f144a8a40bca46acc93abe",<br>
                "name": "Acupuncture and massage",<br>
                "category": "0",<br>
                "sort": 12,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "73dca4946f8544648e46311b140ffb73",<br>
                "name": "E-commerce, Internet+",<br>
                "category": "0",<br>
                "sort": 13,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "8d1370f9d23f4bbf8dc01da3ea56eff7",<br>
                "name": "Third-party certification",<br>
                "category": "0",<br>
                "sort": 14,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "65bbd34ba3e34e5fade950ecc7ce5b9f",<br>
                "name": "Others",<br>
                "category": "0",<br>
                "sort": 30,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            }<br>
        ],<br>
        "businessTypeList": [//Business Type下拉框<br>
            {<br>
                "id": 13,<br>
                "sort": 1,<br>
                "lan": "1",<br>
                "context": "Importer/Wholesalers/Retailers/ E-commerce platform",<br>
                "degFlag": "0",<br>
                "type": "businessType"<br>
            },<br>
            {<br>
                "id": 14,<br>
                "sort": 2,<br>
                "lan": "1",<br>
                "context": "Supermarkets and convenience stores",<br>
                "degFlag": "0",<br>
                "type": "businessType"<br>
            },<br>
            {<br>
                "id": 15,<br>
                "sort": 3,<br>
                "lan": "1",<br>
                "context": "Drug Stores/Herbal Stores/Pharmacies/clinics",<br>
                "degFlag": "0",<br>
                "type": "businessType"<br>
            },<br>
            {<br>
                "id": 16,<br>
                "sort": 4,<br>
                "lan": "1",<br>
                "context": "Direct sales channels",<br>
                "degFlag": "0",<br>
                "type": "businessType"<br>
            },<br>
            {<br>
                "id": 17,<br>
                "sort": 5,<br>
                "lan": "1",<br>
                "context": "Public and private hospitals",<br>
                "degFlag": "0",<br>
                "type": "businessType"<br>
            },<br>
            {<br>
                "id": 18,<br>
                "sort": 6,<br>
                "lan": "1",<br>
                "context": "Medical products dealers: Consumables, Lab Instrument, Medical Devices, Laboratory",<br>
                "degFlag": "0",<br>
                "type": "businessType"<br>
            },<br>
            {<br>
                "id": 19,<br>
                "sort": 7,<br>
                "lan": "1",<br>
                "context": "Equipment, Analytical testing,etc",<br>
                "degFlag": "0",<br>
                "type": "businessType"<br>
            },<br>
            {<br>
                "id": 20,<br>
                "sort": 8,<br>
                "lan": "1",<br>
                "context": "Healthcare providers: home care, beauty care, spa, medical tourism, personal care  Elderly care system operators",<br>
                "degFlag": "0",<br>
                "type": "businessType"<br>
            }<br>
        ],<br>
        "conferenceList": [//Your Interested Conference or Events (Multiple) 多选框<br>
            {<br>
                "id": "d3331fff5d4f4938a5817d6b76c1923b",<br>
                "name": "Thematic lecture: Traditional Chinese Massage Therapy,10:30-12:00,Nov.28,",<br>
                "category": "1",<br>
                "sort": 1,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "a2a6ad3dc8a4497ab0a606125d0f37bf",<br>
                "name": "B2B meetings with Apotek Roxy,14:30-17:30, Nov.28",<br>
                "category": "1",<br>
                "sort": 2,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "ac65269edccd4ff38184ca93f6a0b0d2",<br>
                "name": "Belt and Road Forum on Healthcare Cooperation-Session 1:Herbal Medicines and Health Products, 10:00-12:00, Nov.29",<br>
                "category": "1",<br>
                "sort": 3,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "def28e36a2d4414aab9b6bf7c41cb53c",<br>
                "name": "Belt and Road Forum on Healthcare Cooperation-Session 2: Medical Industry Cooperation,14:30-16:30, Nov.29",<br>
                "category": "1",<br>
                "sort": 4,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "8ae7e011bf7143458ade2793282179dd",<br>
                "name": "B2B meetings on medical devices,10:00-12:00,Nov.29",<br>
                "category": "1",<br>
                "sort": 5,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "6bcdb45f30804fc5966b8939a1f619b9",<br>
                "name": "B2B meetings on traditional medicines,14:00-17:00,Nov.29",<br>
                "category": "1",<br>
                "sort": 6,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "0d28821859c64cf7b44125c38c63294d",<br>
                "name": "B2B meetings on Indonesian Specialty Products,10:00-12:00,Nov.30",<br>
                "category": "1",<br>
                "sort": 7,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            }<br>
        ],<br>
        "countryList": [//Country下拉框<br>
            {<br>
                "id": 1,<br>
                "sort": 1,<br>
                "lan": "1",<br>
                "context": "China",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 2,<br>
                "sort": 2,<br>
                "lan": "1",<br>
                "context": "Brunei Darussalam",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 3,<br>
                "sort": 3,<br>
                "lan": "1",<br>
                "context": "Cambodia",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 4,<br>
                "sort": 4,<br>
                "lan": "1",<br>
                "context": "Indonesia",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 5,<br>
                "sort": 5,<br>
                "lan": "1",<br>
                "context": "Lao PDR",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 6,<br>
                "sort": 6,<br>
                "lan": "1",<br>
                "context": "Malaysia",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 7,<br>
                "sort": 7,<br>
                "lan": "1",<br>
                "context": "Myanmar",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 8,<br>
                "sort": 8,<br>
                "lan": "1",<br>
                "context": "Philippines",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 9,<br>
                "sort": 9,<br>
                "lan": "1",<br>
                "context": "Singapore",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 10,<br>
                "sort": 10,<br>
                "lan": "1",<br>
                "context": "Thailand",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 11,<br>
                "sort": 11,<br>
                "lan": "1",<br>
                "context": "Viet Nam",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            },<br>
            {<br>
                "id": 12,<br>
                "sort": 12,<br>
                "lan": "1",<br>
                "context": "Others",<br>
                "degFlag": "0",<br>
                "type": "country"<br>
            }<br>
        ],<br>
        "whereList": [//Where did you find out about CHEXPO? (Multiple) 多选框<br>
            {<br>
                "id": "aefeb2ac8493409f9c77fffa011e35cd",<br>
                "name": "Newspapers Advertisement",<br>
                "category": "2",<br>
                "sort": 1,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "75b9e59e07d94590a4ebda9d88a06d96",<br>
                "name": "Magazine Advertisement",<br>
                "category": "2",<br>
                "sort": 2,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "d653c7cf3c4d49f5b0d9b81956fa1df6",<br>
                "name": "Portal/Official Website",<br>
                "category": "2",<br>
                "sort": 3,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "a772c27e4b714fb19af7bde3e9a6e357",<br>
                "name": "Radio",<br>
                "category": "2",<br>
                "sort": 4,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "68c0679b415e41e6af14f36daf53743a",<br>
                "name": "Google or other social media",<br>
                "category": "2",<br>
                "sort": 5,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {
                "id": "127987bf69f149bea708e80c855c6bfd",<br>
                "name": "Government/Professional Associations",<br>
                "category": "2",<br>
                "sort": 6,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "3a68335d87f64538bbba63c75425e409",<br>
                "name": "Foreign Consulate",<br>
                "category": "2",<br>
                "sort": 7,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "1363051fec254259b1bf0ce1e211c2bc",<br>
                "name": "Direct Mail",<br>
                "category": "2",<br>
                "sort": 8,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "6c4e6fcd41324542859194aa1fd5f93d",<br>
                "name": "Supplier/Trader",<br>
                "category": "2",<br>
                "sort": 9,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "59ede756d8a041e4b7c478ade93f607f",<br>
                "name": "Direct E-mail",<br>
                "category": "2",<br>
                "sort": 9,<br>
                "lan": "1",<br>
                "delFlag": "0"<br>
            },<br>
            {<br>
                "id": "ebe34630c9324473bf85f41410fd7129",<br>
                "name": "Invited by an Exhibiting Company",<br>
                "category": "2",<br>
                "sort": 10,<br>
                "lan": "1",<br>
                "delFlag": "0"
            }<br>
        ]<br>
    }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 11 regiest 完成注册
url: http://47.94.174.103:8800/regiest<br>
type: POST<br>
required: true<br>
## request: 
{<br>
    "code":200,<br>
    "msg":"请求成功",<br>
    "data":{<br>
        "id":"0b71077bb5b34c80bdcf0730826066ea",<br>//后台自动生成的id
        "num":"18100558005",<br>//后台自动生成的唯一编号
        "surname":"test1",<br>
        "firstName":"test",<br>
        "email":"871308180@qq.com",<br>
        "jobTitle":"beijing",<br>//Your Position
        "mobile":"13994058430",<br>
        "phone":"13994058430",<br>
        "code":"Google or other social media,",<br>//Where did you find out about CHEXPO? (Multiple)
        "companyAdress":"China",<br>//Country
        "province":"testCompany",<br>//Name of Company
        "city":"beijing",<br>
        "street":"beijing",<br>//Company Address
        "businessNature":"Importer/Wholesalers/Retailers/ E-commerce platform",<br>//对应Business Type
        "hnc":"Medical consumables,",<br>//Your Interest Area on CHEXPO ASEAN (Multiple)
        "purpose":"Thematic lecture: Traditional Chinese Massage Therapy,10:30-12:00,Nov.28,,",<br>
        "createDate":"2018-10-05 12:24:38.0",<br>
        "lan":"1",<br>//C 中文 E英文 自动识别
        "delFlag":"0",<br>
        "audit":"2"<br>
    }<br>
}<br>

## response:
### 成功
{<br>
    "code": 200,<br>
    "msg": "请求成功",<br>
    "data": {<br>
    "code":200,<br>
    "msg":"请求成功",<br>
    "data":{<br>
        "id":"0b71077bb5b34c80bdcf0730826066ea",<br>//后台自动生成的id
        "num":"18100558005",<br>//后台自动生成的唯一编号
        "surname":"test1",<br>
        "firstName":"test",<br>
        "email":"871308180@qq.com",<br>
        "jobTitle":"beijing",<br>//Your Position
        "mobile":"13994058430",<br>
        "phone":"13994058430",<br>
        "code":"Google or other social media,",<br>//Where did you find out about CHEXPO? (Multiple)
        "companyAdress":"China",<br>//Country
        "province":"testCompany",<br>//Name of Company
        "city":"beijing",<br>
        "street":"beijing",<br>//Company Address
        "businessNature":"Importer/Wholesalers/Retailers/ E-commerce platform",<br>//对应Business Type
        "hnc":"Medical consumables,",<br>//Your Interest Area on CHEXPO ASEAN (Multiple)
        "purpose":"Thematic lecture: Traditional Chinese Massage Therapy,10:30-12:00,Nov.28,,",<br>
        "createDate":"2018-10-05 12:24:38.0",<br>
        "lan":"1",<br>
        "delFlag":"0",<br>
        "audit":"2"<br>
    }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>

# 12 展会特色READ ME
url: http://47.94.174.103:8800/cmsArticleData<br>
type: GET<br>
param: id<br>
required: true<br>
comment: 取展会特色list中的id<br>

## response: <br>
### 成功
{<br>
    "code":200,<br>
    "msg":"请求成功",<br>
    "data":{<br>
        "id":"302bd9db5a2440b888b99948fd3dc074",<br>
        "content":"<p style="text-indent:43px"><span style="font-family: 仿宋; font-size: 18px;">近年来，为鼓励我国企业赴境外开展投资与贸易，国家相继出台了一系列的扶持政策。</span><span style="font-family: 仿宋; font-size: 18px;">“</span><span style="font-family: 仿宋; font-size: 18px;">一带一路”战略的扎实推进，更是为企业“走出去”创造了良好的条件。印尼作为海上丝绸之路的重要节点国家，在东盟亦占据举足轻重的地位，其庞大的人口和消费市场对我企业有着极大的吸引力。</span></p><p style="text-indent:43px"><span style="font-family: 仿宋; font-size: 18px;">为进一步落实“一带一路”倡议，为企业搭建开拓东南亚医疗健康市场的平台，商务部拟于2018年11月28-30日在印尼雅加达举办首届中国医疗健康（印尼）品牌展，展出内容包括传统医药健康及医用敷料耗材两大主题。该项目将是国家商务部在海外主办的首个该细分领域主题的品牌展，对树立中国医疗健康产业形象，鼓励优秀企业走出去有着重要的意义。目前，将该展列入非商展项目的工作正在进行中。</span></p><p><br/></p>",<br>
        "copyfrom":"",<br>
        "relation":"",<br>
        "allowComment":"1",<br>
        "title":"经济增长稳定"<br>
    }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>


# 13 同期活动 查看更多
url: http://47.94.174.103:8800/conferenceEventsById<br>
type: GET<br>
param: id<br>
required: true<br>
comment: 取同期活动list中的id<br>

## response: <br>
### 成功
{<br>
    "code":200,<br>
    "msg":"请求成功",<br>
    "data":{<br>
        "id":"1c93f45aa1c941beba61d7c4069af7ef",<br>
        "organizer":"",<br>
        "nem":"A",<br>
        "link":"",<br>
        "eventName":"Belt and Road Forum on Healthcare Cooperation-Session 1:Herbal Medicines and Health Products Cooperation",<br>
        "eventDate":"10:00-12:00, Nov. 29",<br>
        "content":"<table cellspacing="0" cellpadding="0" width="539"><tbody><tr class="firstRow"><td width="123" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><span style="color: rgb(149, 55, 52);"><strong><span style="font-size: 19px; font-family: 仿宋; background: white; color: rgb(0, 0, 0);">10:10-10:30</span></strong></span></p></td><td width="275" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><strong><span style="font-size: 19px; font-family: 仿宋; background: white; color: rgb(0, 0, 0);">Current Status and Regulation of Traditional   and Herbal Products in Indonesia-<em>GAPOTA</em></span></strong></p></td></tr><tr><td width="123" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><strong><span style="font-size: 19px; font-family: 仿宋; background: white; color: rgb(0, 0, 0);">10:30-10:50</span></strong></p></td><td width="275" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><span style="color: rgb(149, 55, 52);"><strong><span style="color: rgb(0, 0, 0);"><span style="font-size: 19px; font-family: 仿宋; color: rgb(51, 51, 51); background: white;">Policies and Market Opportunities for   Traditional Medicines and Herbal Products in Malaysia-</span> <em><span style="font-size: 19px; font-family: 仿宋; color: rgb(51, 51, 51); background: white;">Malaysian   Association of Health Products</span></em></span></strong></span></p></td></tr><tr><td width="123" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">10:50-11:10</span></strong></p></td><td width="275" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">Development and Market Opportunities for   Traditional Medicines and Herbal Products in Thailand</span></strong></p></td></tr><tr><td width="123" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">11:10-11:30</span></strong></p><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white"> </span></strong></p><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white"> </span></strong></p><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white"> </span></strong></p><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">11:30-11:50 </span></strong></p></td><td width="275" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">Market Opportunities and Cooperation in   Traditional Medicines and Herbal Products in Singapore-</span> <em><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">Singapore   Chinese Medicines And Health Products Merchant Association</span></em></strong></p><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">Regulation and Market Opportunities for   Traditional Medicines in China</span></strong></p></td></tr><tr><td width="123" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">11:50-12:00</span></strong></p></td><td width="275" valign="top" style="padding: 0px 7px;"><p style="line-height: 1.5em;"><strong><span style="font-size:19px;font-family:仿宋;color:#333333;background:white">Interaction and Q&A</span></strong></p></td></tr></tbody></table><p><br/></p>",<br>
        "location":"Meeting Room, 6th Floor",<br>
        "sort":1,<br>
        "createDate":"2018-01-26 23:34:17.0",<br>
        "updateDate":"2018-10-22 13:16:14.0",<br>
        "lan":"1",<br>
        "remark":"123",<br>
        "delFlag":"0"<br>
    }<br>
}<br>
### 失败
{<br>
  "code": 500,<br>
  "msg": "请求失败",<br>
  "data": "异常信息"<br>
}<br>