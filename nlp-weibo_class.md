# 一、微博识别
微博识别主要分为:微博广告模型(二分类)、微博色情模型(二分类)和多分类微博广告模型.<br>
识别的架构流程为前端微博业务通过插件smRcdcMblog调后段阿里云端common.php接口,对返回结果进行json解析并对相应命中结果进行处理<br>
## 1.1 前端代码
http://git.intra.weibo.com/antispam/amtispam-ml/safeonline/blob/master/v4/service/model/smRcdcMblog.php<br>
目前
1. 微博广告模型识别结果是做设止处理
2. 微博色情模型识别结果设私处理
3. 多分类广告模型只是做标记不处理,标记结果在rcode内为mark:66.各个类别详细分类标准及各个分类处理方式见 1.5 微博多分类广告识别

## 1.2 后段通用接口代码
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/blob/master/v4/common.php<br>

## 1.3 微博广告模型(二分类)
主要对微博广告模型进行二分类识别,识别出(分值大于0.5)的做设止处理<br>
### 服务代码
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/tree/master/rsc/thrift-0.7.0/server/mbspam/FastText<br>
### 客户端代码
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/blob/master/v4/service/model/smThriftMbSpamClient.php<br>
### 客户端资源依赖
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/tree/master/rsc/thrift-0.7.0/plugins/mbspam/gen-php/MbSpam<br>


## 1.4 微博色情模型(二分类)
主要对微博广告模型进行二分类识别,识别出(分值大于0.5)的做设私处理<br>
### 服务代码
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/tree/master/rsc/thrift-0.7.0/server/mblog_porn<br>
### 客户端代码
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/blob/master/v4/service/model/smThriftMbPornClient.php<br>
### 客户端资源依赖
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/tree/master/rsc/thrift-0.7.0/plugins/mblog_porn<br>

## 1.5 微博多分类广告识别
主要对微博广告进行多分类识别,分类类别为

| 分类 | content |
| ------ | ------ |
| label1 | 卖商品、淘宝种草、代购、领券领福利 |
| label2 | 卖票 电视剧、电影、小说资源| 
| label3 | 招兼职、代理、招主播| 
| label4 | app、 公众号宣传、互动骚扰，戳我、看我、互赞、加群加好友、头像无水印自取、外链+描述| 
| label5 | 失恋导师、减肥祛斑、股票投资、房事咨询、 血型、抑郁症测试、申请信用卡、植发| 
| label6 | 手相、算命、卖粉、推广、查访客、色情服务、色情资源、麻将、扑克app、秘籍、 彩票、竞彩、买球、电竞买赢、网贷、高仿/莆田| 


其中5、6分类属于高危服务,须严格处理:
1. 分类5 识别结果设粉
2. 分类6 识别结果设私
3. 分类1-4 识别结果设止

为保证分类准确率 分别对 5、6 和 1-4 分类识别逻辑做了不同的处理,如下:

1. 分值(__label__5 或 __label__6)- 最大( 分值(其他类) ) >=0.25 时方可为 __label__5或__label__6 否则为 最大( 分值(其他类) )的分类
2. 分值(__label__1或__label__2或__label__3或__label__4)-分值(__label__0)>=0.15 方可为本__label__ 否则 输出为 __label__0

具体代码可见
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/blob/master/rsc/thrift-0.7.0/server/multimbspam/src/fasttext.cc<br>
468-485行<br>

10.77.130.43<br>

训练样本<br>
/data0/user/lidi8/Tensorflow/Fasttext/traindata<br>

训练脚本<br>
/data0/user/lidi8/Tensorflow/Fasttext/script_train.sh

## 1.6 豁免条件
### 微博广告模型(二分类)和色情模型(二分类)豁免条件一致:

### 微博多分类广告模型豁免条件如下:
1.  用户: f0f1.c1.明星、政府、校园、团体v、粉丝>30w;
2.  appid:156921 (德克萨斯扑克),165(微数据),363414 (小浪聖誕分分FUN) ,53 (投票) ,390463 (寻龙记) ,95929 (个股微博) ,98481(易宝营业厅),394761(我爱闲置交易平台),395313(微博拜年传声筒),11780(太平洋游戏网), 277(微公益)
3.  分类5中等危害检测范围: appid 在以下范围(708 627 905 139489 28 576792)
4.  分类6-高危检测范围: fans<5 或者appid=708

# 二、关键词
关键词目前分为两部分:OCR用关键词和阿里云端关键词服务.
## 2.1 离线OCR关键词
代码位置

http://git.intra.weibo.com/lidi8/wm-keyword-code
## 2.2 阿里云端关键词服务
### 客户端代码
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/blob/master/v4/service/model/smThriftKeyWordServer.php<br>
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/blob/master/v4/keywordRcdc.php
### 客户端依赖
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/tree/master/rsc/thrift-0.7.0/plugins/keywordserver/gen-php/KeyWordServer<br>
### 服务端代码
http://git.intra.weibo.com/antispam/amtispam-ml/aliyun-ModelServe/tree/master/rsc/thrift-0.7.0/server/keywordserver

#### 阿里云端服务插入界面
http://10.77.130.43:8888/

####  测试用例

http://rcdc.as.weibo.com/v4/keywordRcdc.php?r=1&d=rs22296.mars.grid.sina.com.cn&p=22296&k=AntiSpamNickKeyWord&a=%E5%93%88%E5%93%88

参数中 k p d是必须的 
当有a的时候进行搜索
当有r的时候对相应配置重启

# 三、假转发
假转发主要识别冒充名人如 马云、王思聪等改变微博为转发链的微博行为

## 3.1 模型训练
### 路径
/data0/user/lidi8/MbSpam/Fwd_Small
### 训练脚本
auto_train.sh
### 训练样本
/data0/user/lidi8/MbSpam/Fwd_Small/corpus/case.qishika

## 3.2 模型验证
### 路径
/data0/user/lidi8/MbSpam/Fwd_Small
### 预测脚本
MbSpam.sh

## 3.3 模型服务
因为量较小,服务目前部署在阿里云测试机上10.85.125.23<br>
### 服务代码
/data1/www/htdocs/rcdc.as.weibo.com/rsc/thrift-0.7.0/server/smlmbspam<br>
### 客户代码
/data1/www/htdocs/rcdc.as.weibo.com/rsc/thrift-0.7.0/plugins/smlmbspam/gen-php <br>
/data1/www/htdocs/rcdc.as.weibo.com/v4/keywordRcdc.php <br>
/data1/www/htdocs/rcdc.as.weibo.com/v4/service/model/smThriftKeyWordServer.php<br>

# 四、邮件数据
## 4.1 统计邮件
邮件脚本在10.30.63.29上
### 数据统计邮件脚本
/data1/weibo_bigdata_spam/work_space/lidi/mail.sh
### 数据统计数据路径
/data1/weibo_bigdata_spam/work_space/lidi/mail_cnt/hol
## 4.2 标注数据邮件
邮件主题:微博监督员举报数据(色情)<br>
邮件脚本<br>
/data1/weibo_bigdata_spam/work_space/lidi/complain/mblog/cron_mail.sh
## 4.3 离线小模型数据
邮件主题:评论违规用户评估(色情,小模型)<br>
脚本路径<br>
/data1/weibo_bigdata_spam/work_space/lidi/small_model/uid/cron_mail.sh
## 4.4 高频低质数据
邮件主题:高频低质用户评论<br>
脚本路径<br>
/data1/weibo_bigdata_spam/work_space/lidi/FrqSim/cron_mail.sh
## 4.5 广告微博数据
邮件主题:微博举报数据(广告)<br>
脚本路径<br>
/data1/weibo_bigdata_spam/work_space/lidi/complain/mblog/AD/cron_mail.sh
## 4.6 离线回溯评论数据
10.79.40.85<br>
邮件主题:评论违规用户评估(色情)<br>
脚本路径<br>
/data0/users/lidi8/Mail/cron_mail.sh
## 4.7 评论举报数据
10.77.112.127
邮件主题:举报数据(色情)<br>
脚本路径<br>
/data1/user/work/fasttext/lidi8/find_emotion/cron_mail.sh



# 五、热点侧识别
热点侧广告识别,离线消费热点侧kafka,并写入对方kafka,目前在10.77.130.43机器上
## 代码路径
/data0/user/lidi8/HotSpot/bin
## 脚本
HotSpotMbSpam.py <br>
Watch_KeyWord.sh <br>
## git路径
ssh://git@git.intra.weibo.com:2222/antispam/amtispam-ml/hotspot.git

# 六、改状态
主要对线上广告模型识别的微博,进行“抽奖”业务方和“粉丝头条”业务方微博该状态,离线在10.79.40.85上进行
## 代码路径
/data0/users/lidi8/hongbao_mcq
## “粉丝头条”业务方改状态代码
FreeMbStatus.py
## “抽奖”业务方
Watch_Choujiang.sh
Choujiang.py
script.sh
## git路径
http://git.intra.weibo.com/antispam/amtispam-ml/offline-change-mb-status<br>
ssh://git@git.intra.weibo.com:2222/antispam/amtispam-ml/offline-change-mb-status.git

# 七、离线维纳斯展示界面
存放代码地址为
http://git.intra.weibo.com/lidi8/venus-datastatic-offlinecode

# 八、多分类transformer
代码为
http://git.intra.weibo.com/lidi8/transformer-classify

# 九、离线回溯
10.79.40.85<br>
根据评论举报数据计算得到举报次数较多的评论,按长度不同比例对不同字进行grep<br>
脚本地址<br>
/data0/users/lidi8/Offline_serv/Recall_serv.sh<br>
根据举报数据计算标的评论脚本<br>
/data0/users/lidi8/complain/bin/cron_get_cmnt.sh<br>

# 十、离线小模型
10.77.130.43<br>
## 10.1训练
### 10.1.1训练路径
/data0/user/lidi8/Train/Small
### 10.1.2训练脚本
auto_train.sh
### 10.1.3使用方式
 sh	auto_train.sh  input_dir  input_fil  epoch_times [no seg]  [mode]<br>
input_dir 为训练集路径<br>
input_fil 为训练集文件名<br>
epoch_times 为训练epoch 次数<br>
其余fasttext已经写入auto_train.sh 脚本 如想更改,进入脚本内更改即可<br>
### 10.1.4模型文件
训练出的模型文件 在输入的训练集路径下 即input_dir 名称为model.bin<br>
### 10.1.5 已有训练集
/data0/user/lidi8/Train/Small/Train_data/20200207/small.hol.0207<br>
文件格式:分类\t文本<br>
例:0               站长爱申论<br>
<br>
## 10.2验证
### 10.2.1验证路径
/data0/user/lidi8/Train/Small_test
### 10.2.2验证脚本
text_predict.sh
### 10.2.3使用方式
sh text_predict.sh in_dir/file<br>
in_dir 为待预测文件路径<br>
file 为待预测文件名<br>
### 10.2.4 预测的结果
预测结果路径为<br>
/data0/user/lidi8/Train/Small_test/data_predict/$today<br>
文件名分别为:pos1.file  和 predict.file <br>

## 10.3离线预测
### 10.3.1预测路径
/data0/user/lidi8/sml_model<br>
### 10.3.2预测脚本
run_real_comment.sh<br>
### 10.3.3使用方式
将之前训练好的模型文件放入此文件路径下即可完成模型更行<br>
### 10.3.4数据源
离线使用的是trigger的数据,每两分钟为一个文件<br>
#### 10.3.4.1数据源产生机器和路径
产生离线trigger数据的机器是10.30.63.35<br>
trigger数据路径为/data1/users/work/firehose/data/comment/logs/$today/$hour<br>
trigger数据dump的脚本为cron_parse.sh 核心文件为run_parse_content.py<br>
trigger数据2分钟级的数据rsync至10.77.130.43<br>
#### 10.3.4.2 数据在43机器存储路径
/data0/user/lidi8/sml_model/data_in/$day<br>
文件名为 comment.$today$hour$min.txt<br>
### 10.3.5预测数据存储路径
/data0/user/lidi8/sml_model/data_predict/$today<br>
本脚本产生三种数据:文本分类模型预测结果、昵称关键词识别的用户的评论、关键词识别的评论<br>
均以“privil_pos.”作为前缀,分别以“.txt”、“.nick.txt”和“.keywm.txt” 为后缀<br>
其中昵称关键词和评论内容关键词只是识别,未做处理<br>
如想对评论内容关键词识别结果设私 将脚本run_real_comment.sh 241~243行的注释去掉<br>
如想对昵称关键词识别的评论设私 将脚本run_real_comment.sh 244~247行的注释去掉<br>

