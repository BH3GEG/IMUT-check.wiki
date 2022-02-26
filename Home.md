# 前期准备
1. 你需要一个腾讯云的账号，没有的话注册一下，[https://cloud.tencent.com](https://cloud.tencent.com)，本项目不会涉及到任何付费的服务，放心注册，不用担心腾讯坑你钱，给的免费额度，绝对用不完。
2. （可选）如果你需要推送服务，去注册一下Server酱[http://sc.ftqq.com](http://sc.ftqq.com)，绑定微信。

***

# 代码上传云服务
1. 把代码从Github上下载下来，在代码页面点击右上角的"Code"，再点击"Download Zip",下载代码包，解压备用
![](https://s3.ax1x.com/2020/12/15/rMsFPI.png)
2. 下载依赖库，地址 [https://imut.lanzoui.com/iF8nZje75ej](https://imut.lanzoui.com/iF8nZje75ej)，上传到腾讯云的云函数"层"服务，上传地址 [https://console.cloud.tencent.com/scf/layer-create?rid=4](https://console.cloud.tencent.com/scf/layer-create?rid=4)，运行环境选择"Python3.6"。
![](https://s3.ax1x.com/2020/12/15/rM6KCn.png)
3. 打开腾讯云函数，创建一个函数服务，[https://console.cloud.tencent.com/scf/list-create?rid=4&ns=default](https://console.cloud.tencent.com/scf/list-create?rid=4&ns=default)，选择“Python3.6，空白函数”
![](https://s3.ax1x.com/2020/12/15/rMsjFs.png)
4. 上传代码，确保环境为python 3.6，执行方法改为：check.check_start，提交方式一定要选本地文件夹，然后上传刚刚解压的文件夹，完了后点击下面的高级设置。
如果要使用校外打卡，请将执行方法设置为：check_out.check_start
![](https://s3.ax1x.com/2020/12/15/rMyN1P.png)
5. 高级设置，选择128M内存，超时100s，环境和变量添加"TZ""Asia/Shanghai",选择刚刚上传的“层”，最后完成即可
![](https://s3.ax1x.com/2020/12/15/rM65Kf.png)
![](https://s3.ax1x.com/2020/12/15/rM6b5j.png)

***

# 配置打卡信息
1. 点击完成后，会跳转到在线编辑器，打开"userinfo.json"，按说明填写打卡用户的信息，配置完成后，应该长这样。
注：由于完美校园限制了登陆设备，方便打卡，需要单独使用软件生成打卡专用的uuid/imei，可以从这里下载[蓝奏云](https://imut.lanzout.com/iXun900ntv6f)将验证过的uuid/imei填入配置文件中。
![](https://s3.ax1x.com/2020/12/15/rMc4Y9.png)
2. 确认无误后，选择保存并测试，首次运行你的代码，稍等片刻后，返回结果中出现以下内容即为打卡成功
![](https://s3.ax1x.com/2020/12/15/rMgnlq.png)
3. 配置自动打卡，点击左边的触发管理，然后新建触发器，触发周期为自定义，表达式就是每天的什么时候做任务，`0 0 1,13 * * * *`即为每天1点和13点执行打卡。
![](https://s3.ax1x.com/2020/12/15/rMgJh9.png)

# 结语&效果展示
## 效果展示，学生前端效果
![](https://s3.ax1x.com/2020/12/15/rM2QgI.png)
## 效果展示，教师端展示
![](https://s3.ax1x.com/2020/12/15/rM20vq.png)

到此，自动打卡就完美的配置在腾讯云函数上了，如果有配置或者使用上的问题，欢迎提[Issues](https://github.com/li14300/IMUT-check/issues)，或者邮箱联系 dapeng@imut.xyz