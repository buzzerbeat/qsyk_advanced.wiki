# API接口说明

## 注：
* [REST]表示接口为RESTful风格接口
* [AUTH]表示Header需要传Authorization
* 带*参数表示可选参数

* 示例：

<pre><code>Authorization:Bearer [token]</code></pre>


## 用户fav列表[GET][AUTH]

<pre><code>/favorite</code></pre>

返回：
<pre><code>[
    {
        "resource": {
            "id": 资源id,
            "sid": 资源sid,
            "type": 资源类型（int）可选范围1文本,2图片,3视频，4声音,21小视频,
            "desc": 资源描述,
            "userName": 用户名,
            "userAvatar": 用户头像,
            "pubTimeElapsed": 发布时间,
            "dig": 被顶数,
            "bury": 被踩数,
            "share": 分享数,
            "post": 评论数,
            "favorite": 喜爱数,
            "relImage": 关联图片可为null,或{
                "sid": 图片sid,
                "width": 图片宽,
                "height": 图片高,
                "size": 图片尺寸（int，单位b）,
                "mime": "image/gif",
                "dynamic": 是否动图，0非，1是,
                "extension": "gif"
            },
            "relVideo": 关联视频可为null，或{
                "sid": 视频sid,
                "thumb": 视频缩略图sid,
                "width": 宽,
                "height": 高,
                "url": 播放地址,
                "length": 时长
            },
            "indexTag": 可为null，或{
                "name": 标签名,
                "keyword": 关键词,
                "desc": 描述,
                "is_show": 1,
                "app_res_hide": 资源列表是否隐藏,
                "app_top_show": 资源顶部是否展示,
                "sid": 标签sid,
                "logoSid": logo图sid,
                "focusCount": 关注该标签用户数
            }
        },
        "timeElapsed": 增加喜爱时间描述xx前
    }
]</code></pre>

## 用户like列表[GET][AUTH]

<pre><code>/like</code></pre>

返回：
<pre><code>数据结构如“用户fav列表”</code></pre>

## 用户喜爱评论接口[POST][AUTH]

<pre><code>/post/like</code></pre>

参数：
+ sid : post的sid

返回：
<pre><code>{
    "status":0,1,
    "message":""
}</code></pre>

## 用户评论接口[POST][AUTH]

<pre><code>/post/send</code></pre>

参数：
+ sid : 资源sid
+ content : 评论内容
+ *reply : 回复评论sid

返回：
<pre><code>{
    "status":0,
    "message":"",
    "data":{
        "sid": 评论sid,
        "content": 评论内容,
        "userName": 用户,
        "userAvatar": 用户头像,
        "dig": 被顶数,
        "createTimeElapsed": 增加时间描述,
        "createTime": 增加时间戳,
        "floor": false,
        "reply": null,
        "index": null
    }
}</code></pre>

## 喜爱资源接口[POST][AUTH]

<pre><code>/resource/like</code></pre>

参数：
+ sid : 资源sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>

## 讨厌资源接口[POST][AUTH]

<pre><code>/resource/hate</code></pre>

参数：
+ sid : 资源sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>

## fav资源接口[POST][AUTH]

<pre><code>/resource/fav</code></pre>

参数：
+ sid : 资源sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>

## 举报资源接口[POST][AUTH]

<pre><code>/resource/report</code></pre>

参数：
+ sid : 资源sid
+ type : 举报类型：0广告，1怒骂，2色情，3刷楼

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>

## 资源列表接口[GET][REST]

<pre><code>/resource</code></pre>

参数：
+ *type : 类型：可选范围0全部,1文本,2图片,3视频,21小视频
+ *sid : 指定资源sid，如pqnZREre1QQ,aAwsokgc840
+ *expand : hotPosts,posts,godPosts,randomCache,tags

返回：
<pre><code>[
    {
        "id": 资源id,
        "sid": 资源sid,
        "type": 资源类型,
        "desc": "描述",
        "userName": 用户名,
        "userAvatar": 用户头像,
        "pubTimeElapsed": 发布时间描述,
        "dig": 顶数,
        "bury": 踩数,
        "share": 分享数,
        "post": 评论数,
        "favorite": fav数,
        "relImage": 关联图片，结构见“用户fav列表接口”,
        "relVideo": 关联视频，结构见“用户fav列表接口”,
        "indexTag": 标签，结构见“用户fav列表接口”
    },
]</code></pre>

## 标签资源列表接口[GET][REST]

<pre><code>/resource-tag</code></pre>

参数：
+ tag : tagsid

返回：
<pre><code>[
    {
        "id":id,
        "sid":资源sid,
        "type":资源type,
        "desc":资源desc,
        "userName":资源发布者名,
        "userAvatar":资源发布者头像,
        "pubTimeElapsed":资源发布时间描述,
        "dig":资源被顶数,
        "bury":资源被踩数,
        "share":资源被分享数,
        "post":资源评论数,
        "favorite":资源被fav数,
    },
]</code></pre>


## 标签列表接口[GET][REST]

<pre><code>/tag</code></pre>

参数：
+ *expand : isFocus，focusUsers

返回：
<pre><code>[
    {
        "name":标签名,
        "keyword":标签关键词
        "desc":标签描述
        "is_show":网站首页是否展示
        "app_res_hide":app资源列表是否隐藏
        "app_top_show":app顶部是否展示
        "sid":标签sid
        "logoSid":标签logosid
        "focusCount":关注标签用户数
    },
]</code></pre>

## 标签分组[GET][AUTH]

<pre><code>/tag/group</code></pre>

返回：
<pre><code>{
    "top": [ //app顶部推荐标签
        {
            "name": 标签名,
            "keyword": 标签关键词,
            "desc": 标签描述,
            "is_show": pc网站首页是否展示,
            "app_res_hide": app资源列表是否隐藏,
            "app_top_show": app顶部是否展示,
            "sid": 标签sid,
            "logoSid": 标签logoSid,
            "focusCount": 标签关注用户是
        },
    ],
    "focus": [ //用户关注标签
        {
            结构同top
        },
    ]
}</code></pre>

## 用户标签[GET][AUTH]

<pre><code>/tag/user-tags</code></pre>

返回：
<pre><code>[
    {
        "name": 标签名,
        "keyword": 标签关键词,
        "desc": 标签描述,
        "is_show": pc网站首页是否展示,
        "app_res_hide": app资源列表是否隐藏,
        "app_top_show": app顶部是否展示,
        "sid": 标签sid,
        "logoSid": 标签logoSid,
        "focusCount": 标签关注用户是
    },
]</code></pre>

## 关注标签[POST][AUTH]

<pre><code>/tag/follow</code></pre>

参数：
+ tag : 标签sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>

## 取消关注标签[POST][AUTH]

<pre><code>/tag/unfollow</code></pre>

参数：
+ tag : 标签sid

返回：
<pre><code>{
    "status":0,
    "message":""
}</code></pre>