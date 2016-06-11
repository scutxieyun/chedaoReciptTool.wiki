记录重要的后台服务url
* http://aifapiao.duapp.com/public/index.php/fppos/skcaptionlist, 返回系统支持的税控软件列表
* http://aifapiao.duapp.com/public/index.php/fppos/uploaddata?pos_id=XXX&tag=XXX 上载税控软件界面
* `init_data = mWorkClient.DownloadString(String.Format("{0:s}/ping?pos_id={1:s}&nic={2:s}&npos_ver=1.0", system_const.service_url, Program.pos_id,nic.`, 这是软件运行时，像服务器报告链接，注意native的工具是npos_ver，而web的工具是pos_ver
* `return string.Format("{0:s}/fpmgt/download?swtype={1:s}",system_const.entry,swType)`;向服务器请求软件包的代码，swType, native指示native的工具，缺省是web版
* "clt-template/native_download.zip" 是native的包，"clt-template/download.zip"是web版本的包
