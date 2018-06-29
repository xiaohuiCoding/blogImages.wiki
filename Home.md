此仓库用来存放博客中用到的资源，资源名建议使用英文来命名，资源可以是图片，音频，视频。

1.资源的远程URL格式如下：

	https://raw.githubusercontent.com/wiki/xiaohuiCoding/blogImages/xxx/图片名.png
	
	https://raw.githubusercontent.com/wiki/xiaohuiCoding/blogImages/xxx/音频名.mp3
	
	https://raw.githubusercontent.com/wiki/xiaohuiCoding/blogImages/xxx/视频名.mp4
	
	注：xxx是自定义的文件夹名，可有可无，加上只是为了分门别类。

2.博客中设置图片常用的几种方法：

	a.加载本地图片
	![商品分类](/images/图片名.png)

	b.加载远程图片
	![商品分类](https://raw.githubusercontent.com/wiki/xiaohuiCoding/blogImages/xxx/图片名.png)

	c.利用HTML标签来加载图片并控制图片的显示样式
	<div align="center">
      <img 
	    src="https://raw.githubusercontent.com/wiki/xiaohuiCoding/blogImages/xxx/图片名.png" 
	    width = "100" 
	    height = "100"
	  />
	</div>
