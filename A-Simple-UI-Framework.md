1.首先创建一下配置文件  Tools->UI->自动生成预制配置窗口
![image](https://github.com/DJ1667/UIFrameLearn/assets/56950656/0f05811e-1c6c-4516-9650-829df5f61428)

* Prefab存放路径
生成的Prefab存放在哪个文件夹
* 是否使用简化名称
如果勾选，生成的脚本文件中，预制的加载路径就会变成预制名称，这个功能一般和Addressable的SimpleName搭配使用
* 是否带扩展名
如果勾选，生成的脚本文件中，预制的加载路径最后会带上扩展名（.prefab）
* 代码存放路径
生成的界面脚本存放位置
* 代码所在命名空间
生成的界面代码的命名空间，不需要带命名空间可不填

2.在场景中选中你要转换成预制的界面（名字需要带UI），点击 自定义->创建界面预制和对应脚本
![image](https://github.com/DJ1667/UIFrameLearn/assets/56950656/aaa4e057-a861-4462-82d5-f68df3b3bb8b)

至此UI界面预制和脚本就创建好了

3.进入预制可以看到有一个自动绑定组件的工具
点击自动绑定可以看到将绑定的组件，点击生成绑定代码会自动生成一个脚本
![image](https://github.com/DJ1667/UIFrameLearn/assets/56950656/99edc277-cc85-4d92-ab71-9f35a61a7b0e)

关于自定绑定组件的规则可以查看这个脚本**DefaultAutoBindRuleHelper**，也可以按照自己的习惯修改规则

4.进入界面脚本
根据需要自己修改PanelInfo属性
* UILayer 是界面的所在层级，可以自己自定义这个层级，数字越高显示优先级越高
* UILife 是界面的生命周期，表示界面在关闭后多久销毁
* 第三个参数是加载界面预制的路径
* 第四个参数是当界面销毁时是否自动释放资源

![image](https://github.com/DJ1667/UIFrameLearn/assets/56950656/e4e86f4f-374d-4733-acdb-0737a0f315a2)
选中部分是界面的生命周期
* OnFocus             界面获得焦点时触发
* OnShowStart         界面开始打开时触发
* OnShowFinish        界面打开完成时触发
* OnLoseFocus         界面失去焦点时触发
* OnHideStart         界面开始关闭时触发
* OnHideFinish        界面关闭完成时触发

5.界面预制资源加载方式自定义
在UIAssetHelper脚本中你可以自定义自己的界面资源加载方式
默认只写了Resources 和 Addressables 加载
使用Addressables 需要自己加上ADDRESSABLE宏命令