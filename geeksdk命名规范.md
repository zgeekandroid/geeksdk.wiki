＃geeksdk命名规范
# 命名规范
1. 包命名：
   1. 以com.公司名.项目名 来命名基础包名
   2. 以基础包为前提按功能模块分别创建功能模块，包括常用工具包（utils）、自定义控件包(view)、基本包(base)等，例如基本功能模块命名：
      com.cunhou.purchase.base
      基本下包主要包括一些共享基本类         
   3. 在每个功能模块下根据mvp模式创建model、view、presenter包，例如search功能下就包括如下包：
      com.cunhou.pruchase.search.model
      com.cunhou.pruchase.search.view
      com.cunhou.pruchase.search.presenter这三个包是每个功能模块下都有的包，另外也可以根据项目需求添加其他包，例如：
      com.cunhou.pruchase.search.adapter 在这个包下面用来存放此功能模块用到的adapter
   4. 每个功能模块下用到的activity以及fragment就放在功能模块包下，便于查找，例如在查找功能下有个SearchActivity,那这个类就放在
      com.cunhou.pruchase.search包下
2. 类命名：
   类名必须使用驼峰规则，即类的名字必须由大写字母开头而单词中的其他字母均为小写； 如果类名称由多个单词组成，则每个单词的首字母均应为大写例如TestPage；如果类名称中包含单词缩写，则这个所写词的每个字母均应大写，如：XMLExample,还有一点命名技巧就是由于类是设计用来代表对象的，所以在命名类时应尽量选择名词。
   在android中类的命名规范：
   类的功能+后缀，例如：
   * SearchActivity  表示这是一个有关查找功能的Activity
   * ProductAdapter  表示这是一个有关产品的adapter
   * ArithUtils      表示这是一个算术的工具类
3. java代码中命名：
    1. 方法名采用大小写混合的方式，第一个单词的首字母小写，其后单词的首字母大写，类的获取方法（一般具有返回值）一般要求在被访问的字段名前加上一个动词（如get,do,find），如 getFirstName()，getLastName()。get前缀方法返回的是单个值，find前缀的方法返回的是列表值。 
    2. 类的设置方法（一般返回类型为void）：被访问字段名的前面加上前缀 set，如 setFirstName(),setLastName().  
    3. 类的布尔型的判断方法一般要求方法名使用单词 is或has 做前缀，如isPersistent()，isString()。或者使用具有逻辑意义的单词，例如equal 或equals。  
    4. 类的普通方法一般采用完整的英文描述说明成员方法功能，第一个单词尽可能采用动词，首字母小写，如openFile（），addCount（）。 
    5. 构造方法应该用递增的方式写。（参数多的写在后面）

4. 资源文件命名：
   1. 图片资源文件命名命名规范
     以image_模块_描述命名，若多个模块用到该图片，模块使用normal例如
      返回的图片：命名为image_normal_back
      我的模块头像默认背景：image_mine_head

   2. layout下xml文件
     a.命名以全小写，单词不缩写
     b.对于页面来说，参照代码文件的命名，一个页面一个xml,对应也会有一个java代码， 对应的java和xml命名可相同。例如：
       页面java文件命名为MainActivity ,xml文件命名为 activity_main
     c.相对于没有页面的布局文件以指定前缀+功能用途来命名，例如：
       dialog_loading   表示加载时的窗口布局文件
       item_payment     表示列表中每项的布局
    3. drawable下xml文件命名
      该包下主要存放的是一些自定义的shape.selector。
      shape以shape_为前缀+边框颜色+填充颜色来命名，用下划线隔开例如 ：
      shape_green_white 表示绿色的边框以及白色的填充
      selector则已selector_适用位置_选中效果or未选中效果,例如：
      selector_checkbox_redorwhite   表示用于checkbox，选中时是红色，未选中是白色
    4. values下Strings文件内命名    
     * 字符串命名采用全小写，下划线作为分隔符。     
     * 应用名字以app_为前缀。      
     * 网址以url_为前缀。     
     * 文字说明或参照内容以string_为前缀。     
     * 颜色以color_为前缀。 
     * 密码文字password_为前缀。
     * 全数字以num_为前缀。
    5. values下colors文件内命名    
     已C_为前缀+颜色代码  如：C_000000 表示为黑色
    6. values下dimens文件内命名    
     若是字体大小  以T_为前缀+字体大小命名，例如：S_16  表示16sp 
     若是宽度高度  以D_为前缀+长度命名，例如：D_16  表示16dp
5. id命名规范
     以View缩写加模块_描述来命名，常见View缩写：
      * TextView             -- tv
      * ImageView            -- iv
      * Button               -- btn
      * EditText             -- et
      * ListView             -- lv
      * RelativeLayout       -- rl
      * LinearLayout         -- ll
    * 例如：btn_order_confirm
         dialog 布局文件命名   tv_dlg_模块_描述
         自定义view布局文件命名   tv_view_模块_描述
         item布局文件       tv_item_模块_描述
1. 变量命名
命名规则：第一个单词的首字母小写，其后单词的首字母大写。变量名不应以下划线或美元符号开头，尽管这在语法上是允许的。变量名应简短且富于描述。变量名的选用应该易于记忆，即，能够指出其用途。尽量避免单个字符的变量名，除非是一次性的临时变量。临时变量通常被取名为 i，j，k，m 和 n，它们一般用于整型；c，d，e，它们一般用于字符型。  例如：String bookName;     规约：变量命名也必须使用驼峰规则，但是首字母必须小写，变量名尽可能的使用名词或名词词组。同样要求简单易懂，不允许出现无意义的单词。  如：String bookName;  正确  如：String bookNameString; 错误！

1. 常量命名
命名规则：类常量的声明，应该全部大写，单词间用下划线隔开。
例如：static final int MIN_WIDTH = 4;  
例如：static final int MAX_WIDTH = 999;  
例如：static final int GET_THE_CPU = 1;
***

# 注释规范
  1. 注释内容： 
     * 类：创建时间、作者、描述
     * 方法：时间、创建人、参数描述、返回值 
     * 接口：创建时间、作者、描述
  1. 注释格式：
     所有注释都放在代码的上方
     1. 单行代码注释：使用  //注释内容
     1. 文档注释：/**注释内容*/   例如：
        /**
          * date        :  2016-03-28  16:47
          * author      :  bob
          * description :  这里写清楚描述内容
          */