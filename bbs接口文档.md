* 需要登录的返回信息
<code> {
	"success": false,
	"message": "请先登录",
	"errorCode": 1,
	"vars": null
}
</code>

* 403
<code> { "success": false, "message": "403 Permission Denied !", "errorCode": 2, "vars": null }
</code>



| 名称 | 方法 | 地址 | 参数
| --- | --- |---| ---
| <b>图片上传下载 |||
|图片下载接口|GET|/picture/download?id=1
|所有图片显示接口|GET|/picture/show?id=1
|图片分享时上传接口|POST|/picture/upload/project
|用户头像、背景图上传接口|POST|/picture/upload/profile
|<b>首页
|首页瀑布流图片信息|GET|/index/picture/data?size=10
|<b>用户||
|注册|POST|user/register/data|email、userName、password、code
|登录|POST|user/login/data|userName、cellphone、email、password、code
|用户信息完善|POST|/user/profile/add|sex(0：未知，1：男，2：女)、birthday、description、categoryIds（分类id,以「,」隔开）、cameraNames（相机名称，以「,」隔开）、lensNames（镜头名称，以「,」隔开）、toolNames（工具名称，以「,」隔开）
|更改用户背景图|POST|/user/background/update|picId,图片上传后的图片id
|更改用户头像|POST|/user/avatar/update|picId,图片id
|退出登录|POST|/user/logout/data|
|关注/取关用户|POST|/user/follow/update|userId，关注或取关的用户id
|显示关注用户列表|GET|/user/follow/show|userId(不带时，默认返回本人关注用户列表，求他人关注用户列表时，需填值)、type(数字，0:求关注者  1:求被关注者)、page、size
|用户首页数据|GET|/user/home/data|userId,当不传时为本人首页，其他为他人，返回信息......
|<b>图片项目|||
|图片发布|POST|/project/publish/data|<b>picId</b>（图片id）、title（图片标题）、categoryId（分类id）、tagIds（标签id，以「,」分隔）、description（描述）
|获取分类下拉列表数据|GET|/tag/category/list/data|<code> {"success":true,"message":null,"errorCode":0,"vars":{"data":[{"id":1,"name":"动物","createTime":"2017-04-29 10:32:33","modifyTime":"2017-04-29 10:32:33"},{"id":2,"name":"黑白","createTime":"2017-04-29 10:32:33","modifyTime":"2017-04-29 10:32:33"},{"id":25,"name":"婚礼","createTime":"2017-04-29 10:32:33","modifyTime":"2017-04-29 10:32:33"}]}} </code>
|不/喜欢图片处理|POST|/project/like/update/data|<b>picId(图片id)</b>，若之前已喜欢，访问此接口时会取消喜欢，反之添加喜欢


