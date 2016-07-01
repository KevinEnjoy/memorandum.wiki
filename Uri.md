```html
如下：
类型 	Scheme 	示例
远程图片 	http://, https:// 	HttpURLConnection 或者参考 使用其他网络加载方案
本地文件 	file:// 	FileInputStream
Content provider 	content:// 	ContentResolver
asset目录下的资源 	asset:// 	AssetManager
res目录下的资源 	res:// 	Resources.openRawResource

res 示例:

Uri uri = Uri.parse("res://包名(实际可以是任何字符串甚至留空)/" + R.drawable.ic_launcher);
```