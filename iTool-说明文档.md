iTool 说明文档
===============

**注意：本文不讲解php、css、js等语言的语法，不讲解laravel框架的用法，不讲解代码运行的机制，只是讲解网站的架构、功能和设计等。作者认为这些代码你都是看得懂和会写的。**

## 一、iTool功能图和页面组成结构
手稿
![手稿][1]

iTool功能图
![iTool功能图][2]

iTool页面组成结构
![iTool页面组成结构][3]

## 二、从页面视图说开去
可能一般应该从路由开始说起，然后到控制器，然后到视图，这是这个网站运行的顺序。但如果这样说的话，显然不够形象，难于理解。

那么我们从每一个页面来说，或者从每一个部分来说，相信你能很快上手，如果你依然很难与理解这个网站的架构，那么好好去看看Laravel文档吧。

或许你应该先用Laravel开发一个网站后，会更容易理解这种架构模式。

### 2.1、头部
ok，看了上面的图，如果你经验丰富，肯定已经一眼看穿，“哦，原来这个网站这么简单”，那么下面的东西你基本可以跳过了。如果你只是个小白，好好学习，天天向上。

第一，我们从页面的最开始，头部开始说

```html
<meta charset="UTF-8" />
<title>{!! htmlspecialchars_decode($config['title']) !!} </title>
<meta content="IE=edge,chrome=1" http-equiv="X-UA-Compatible" />
<meta name="viewport" content="width=device-width,initial-scale=1,minimum-scale=1,maximum-scale=1,user-scalable=no" />
<meta name="Keywords" content="{!! htmlspecialchars_decode($config['keyword']) !!}" />
<meta name="Description" content="{!! htmlspecialchars_decode($config['des']) !!}" />
<meta name="author" content="jtahstu" />
<link rel="icon" href="{!! htmlspecialchars_decode($config['icon']) !!}" />
<link href="http://apps.bdimg.com/libs/bootstrap/3.3.4/css/bootstrap.min.css" rel="stylesheet" />
<link rel="stylesheet" type="text/css" href="{{asset('public/css/header.css')}}" />
<link rel="stylesheet" type="text/css" href="{{asset('public/css/tool.css')}}" />
<script src="http://apps.bdimg.com/libs/jquery/2.1.4/jquery.min.js"></script>
<script src="{{asset('public/js/tool.js')}}"></script>
{!! htmlspecialchars_decode($config['headAddCode']) !!}
{{--注意这里只要有html标签的，请一定要使用上面的写法，不要用{{}}或不解码，原因嘛，你懂的. --}}
```

上面这段就会生成下面的页面代码

```html
<title>iTool - 代码编辑神器 </title>
<meta content="IE=edge,chrome=1" http-equiv="X-UA-Compatible" />
<meta name="viewport" content="width=device-width,initial-scale=1,minimum-scale=1,maximum-scale=1,user-scalable=no" />
<meta name="Keywords" content="itool，在线代码编辑器，在线运行，在线编译，ischool，jtahstu,666啊" />
<meta name="Description" content="这么叼？我都不知道呢。" />
<meta name="author" content="jtahstu" />
<link rel="icon" href="http://cdn.jtahstu.com/editor.ico" />
<link href="http://apps.bdimg.com/libs/bootstrap/3.3.4/css/bootstrap.min.css" rel="stylesheet" />
<link rel="stylesheet" type="text/css" href="http://tool.usta.wiki/public/css/header.css" />
<link rel="stylesheet" type="text/css" href="http://tool.usta.wiki/public/css/tool.css" />
<script src="http://apps.bdimg.com/libs/jquery/2.1.4/jquery.min.js"></script>
<script src="http://tool.usta.wiki/public/js/tool.js"></script>
```

采用Blade模板引擎的语法，生成链接和载入变量值

**注意：这里配置里包含有html或js代码的，显示时需要特殊字符解码**

需要什么：$config，即网站的配置数组
从哪来：控制器返回视图时带来的，也就是从数据库中读出来的
干什么：当然是显示喽，视图不就是呈现的嘛

### 2.2、导航栏

#### 2.2.1、电脑浏览器显示的导航栏
该导航栏使用的是网上仿阿里云前下拉模式导航栏，目前阿里云导航栏已改版，效果看上去还是过得去的。

需要什么：分页对象，即`$shareList= DB::table('tool_share')->paginate($paginateCount)`

从哪来：控制器以参数形式传入

干什么：以判断导航栏需要显示几个第多少多少页。

#### 2.2.2、移动端显示的导航栏
该导航栏使用的是Bootstrap的原生导航栏，由于其框架的适应性，在移动端显示体验还是可以的。

### 2.3、脚部
脚部也是有两种的，移动端访问就只有脚部声明，显示会相当简洁。

```php
<footer id="footer">
	<div class="container" id="footer-main">
		<div class="col-md-4">
			……
		</div>
		<div class="col-md-4">
			<div id="footer-3" class="layer">
				<h2>社交账号</h2>
				<img src="{{asset('public/img/qq.jpg')}}"/>
				<img src="{{asset('public/img/weixin.jpg')}}"/>
				<h2><a href="{{URL::to('/login')}}" target="_blank">
					su - root
				</a></h2>
			</div>
		</div>
	</div>
	<div class="col-md-12 center" id="footer-state">
		<p>
			iTool &copy;
			<?php echo date('Y'); ?>
			. {!! htmlspecialchars_decode($config['footCopy']) !!} 
		</p>
	</div>
</footer>
<script src="{{asset('public/js/layer.js')}}"></script>
<script>
	$(function() {
		layer.ready(function() {
			//使用相册
			layer.photos({
				photos: '.layer'
			});
		});
	});
</script>
<!--统计代码-->
{!! htmlspecialchars_decode($config['cnzz']) !!}

<?php
    if(isset($_GET['user'])||isset($_GET['page']))
		$jumpLink=Request::getRequestUri().'&m=m';
	else
		$jumpLink=Request::getRequestUri().'?m=m';
?>
<script src="http://siteapp.baidu.com/static/webappservice/uaredirect.js" type="text/javascript"></script>
<script type="text/javascript">uaredirect("{!! $jumpLink !!}");</script>
{{-- 判断移动端访问 --}}
```

#### 2.3.1、脚部分为三个部分

 - 三列并排显示的网站说明和社交账号等信息
 - 居中显示的脚部申明
 - 隐藏的统计代码
 
#### 2.3.2、脚部客户端类型验证
由于js加载应该放在网页的最后，又由于每个页面都要判断，所以验证就放在了脚部里。实际上是放头部`Request::getRequestUri()`会运行不正常，不用太在意，放这里是对的。

**js实现客户端的类型判断，如果是移动端则跳转到当前链接并添加标记m=m**，说明是移动端访问，此标记用与页面显示时到底是加载移动端的头部和脚部，还是加载正常的浏览器头部和脚部。

**注意：在一开始访问网站的页面时是不带m=m标记的，验证如果是移动端访问，则会刷新页面，也就是说，移动端访问会加载两次页面。**

判断代码
```php
@if(isset($_GET['m']))
    @include('Mobile.header')
@else
	@include('Compile.header')
@endif

@if(isset($_GET['m']))
	@include('Mobile.footer')
@else
    @include('Compile.footer')
@endif
```

其中，脚部使用了

- layer.js弹出层显示QQ和微信的二维码
- js计算今天距离网站建立时天数差，代码在tool.js中
- 使用count.knowsky.com网站提供的计数器来计算有多少人此访问

### 2.4、首页

 
 


  [1]: http://cdn.jtahstu.com/iSchool/iTool/iToolFunc1.jpg
  [2]: http://cdn.jtahstu.com/iSchool/iTool/iToolFunc2.png
  [3]: http://cdn.jtahstu.com/iSchool/iTool/iToolPages.png