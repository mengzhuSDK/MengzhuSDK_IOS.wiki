本文介绍IOS 推拉流、业务请求、下载器等所有API方法，及错误码或枚举

# **1. 推流控制器API及监听回调说明**
- MZPushStreamManager是推流的所有功能的控制器，具体功能及使用方式请查看demo或开发指南。
- 监听回调是指功能操作、状态、错误等SDK发起的异步监听回调。

## **1.1 推流控制器API及回调说明**
- MZPushStreamManager 管理器介绍

```objective-c
@property (nonatomic,   weak) id<MZAVCaptureDelegate> stateDelegate;//状态变化回调
@property (nonatomic, strong) UIView *preview;//预览view

/**
 * @brief 视频推流初始化 - 推荐此方法 (码率，帧率fps，音频, 都是根据分辨率自动配置的最优选项)
 *
 * @param videoSessionPreset 视频分辨率 参考 MZCaptureSessionPreset
 * @param outputImageOrientation 直播方向
 * @return self
 */
- (instancetype)initWithVideoSessionPreset:(MZCaptureSessionPreset)videoSessionPreset
                    outputImageOrientation:(UIInterfaceOrientation)outputImageOrientation;

/**
 * @brief 视频推流初始化 - 自定义帧率，码率
 *
 * @param videoSessionPreset 分辨率 参考 MZCaptureSessionPreset
 * @param videoBitRate 码率 单位是 bps（范围 400*1000 - 1440*1000）
 * @param videoFrameRate 帧率fps （范围 10 - 30）
 * @param outputImageOrientation 直播方向
 * @return self
 */
- (instancetype)initWithVideoSessionPreset:(MZCaptureSessionPreset)videoSessionPreset
                              videoBitRate:(NSUInteger)videoBitRate
                            videoFrameRate:(NSUInteger)videoFrameRate
                    outputImageOrientation:(UIInterfaceOrientation)outputImageOrientation;

/**
 * @brief 音频推流初始化 - 推荐此方法 （码率，采样率，都是根据音频质量自动适配的最优选项）（音频推流只支持竖屏）
 *
 * @param audioQuality 音频质量
 * @return self
 */
- (instancetype)initWithAudioQuality:(MZLiveAudioQuality)audioQuality;

/**
 * @brief 音频推流初始化 - 自定义码率，采样率（音频推流只支持竖屏）
 *
 * @param numberOfChannels 声道数目(default 2)
 * @param audioSampleRate 采样率
 * @param audioBitrate 码率
 * @return self
 */
- (instancetype)initWithAudioQuality:(MZLiveAudioQuality)audioQuality
                    numberOfChannels:(NSUInteger)numberOfChannels
                     audioSampleRate:(MZLiveAudioSampleRate)audioSampleRate
                        audioBitrate:(MZLiveAudioBitRate)audioBitrate;

/**
 * 开始直播
 *
 * @param rtmpUrl 推流地址
 * @return 是否成功
 */
- (BOOL)startCaptureWithRtmpUrl:(NSString *)rtmpUrl;

/**
 * 停止直播
 */
- (void)stopCapture;

/**
 * 切换摄像头
 *
 * @param isFront 是否设置为前置摄像头
 */
- (void)switchCameraIsFront:(BOOL)isFront;

/**
 * 美颜开关
 */
- (void)setBeautyFace:(BOOL)beautyFace;

/**
 * 镜像开关
 */
- (void)setMirroring:(BOOL)isMirroring;

/**
 * 设置是否静音
 */
- (void)setMute:(BOOL)isMute;

/**
 * 开启闪光灯（只有后置摄像头有此功能）
 */
- (BOOL)setTorch:(BOOL)isTorch;

/**
 * 是否正在推流
 */
- (BOOL)isCapturing;

```
- MZAVCaptureDelegate 回调介绍

```objective-c
/**
 * 直播状态的变更
 *
 * @param fromState 更改前的状态
 * @param toState 更改后的状态
 */
- (void)avCapture:(mz_rtmp_state)fromState toState:(mz_rtmp_state)toState;//推流状态回调
mz_rtmp_state//参考AIP介绍
/**
 * 获取实时码率
 *
 * @param currentBandwidth 带宽
 */
- (void)videoBitrateCurrentBandwidth:(CGFloat)currentBandwidth;
```

## **1.2 播放控制器API及回调说明**
MZMediaPlayerView - 视频展示的界面和控制栏工具（demo里的视频的任何操作和状态回调都通过此类）

```objective-c
/**
 * @brief 播放
 *
 * @param URLString 直播地址/视频地址
 * @param isLive 是否是直播
 * @param showView 展示在哪个view上
 * @param delegate 代理
 * @param interfaceOrientation 使用哪套播放器控制UI，详见 MZMediaControlInterfaceOrientation
 * @param movieModel 播放模型
 *
 */
- (void)playWithURLString:(NSString *)URLString isLive:(BOOL)isLive showView:(UIView*)showView delegate:(id)delegate interfaceOrientation:(MZMediaControlInterfaceOrientation)interfaceOrientation movieModel:(MZMPMovieScalingMode)movieModel;

///显示播放
- (void)playerWillShow;
///隐藏播放
- (void)playerWillHide;
///暂停播放
- (void)pausePlayer;
///开始播放
- (void)startPlayer;
///快进退
- (void)seekTo:(NSTimeInterval)progress;
///网络预览图
- (void)showPreviewImage:(NSString *)imagePath;
///本地预览图
- (void)showLocalPreviewImage:(NSString *)imageName;
///被动进行切换横竖屏，非用户主动点击
- (void)fullScreen;
///主动隐藏播放栏
- (void)hideMediaControl;
///更新全屏按钮是否选中（兼容旧版本）
- (void)updateFullscreenIsSelected:(BOOL)isSelected;
///设置控制栏延迟隐藏的秒数,默认为5秒
- (void)updateSecondOfAfterDelayToHide:(double)second;
///设置控制栏常驻
- (void)updateToolToHideAtDistantFuture;
///设置是否响应手势事件
- (void)updateReponseTouchEvent:(BOOL)isReponse;

#pragma mark - 下面方法支持MZMediaControlInterfaceOrientationMaskAll_new和MZMediaControlInterfaceOrientationMaskPortrait)
///更换全屏按钮的图片
- (void)setFullScreenButtonImage:(UIImage *_Nonnull)image;
/// 设置倍速按钮图片
- (void)setPlayBackRateButtonImage:(UIImage * _Nonnull)image;
/// 设置投屏按钮图片
- (void)setDLNAButtonImage:(UIImage * _Nonnull)image;

/// 设置全屏按钮是否隐藏
- (void)setFullScreenButtonIsHidden:(BOOL)isHidden;
/// 设置倍速按钮是否隐藏
- (void)setPlayRateButtonIsHidden:(BOOL)isHidden;
/// 设置投屏按钮是否隐藏
- (void)setDLNAButtonIsHidden:(BOOL)isHidden;

///设置控制栏距离右边距
- (void)setRightToInset:(CGFloat)rightInset;
```

MZMediaPlayerView 变量介绍
```objective-c
@property (nonatomic, weak)   id<MZMediaPlayerViewDelegate> mediaPlayerViewDelegate;//mediaPlayerViewDelegate栏代理

@property (nonatomic, assign) BOOL                        shouldAutoplay;//是否自动播放
@property (nonatomic, assign) BOOL                        isFullScreen;//是否全屏播放
@property (nonatomic, assign) BOOL                        pushPlayerPause;//是否push到下个界面
@property (nonatomic, assign) NSString                    *historyPlayingTime;//历史播放时间
@property (nonatomic, strong) UIView                      *preview;//预览view
@property (nonatomic, strong) MZPlayerManager             *playerManager;//控制播放器

@property (nonatomic, strong) MZMediaControl              *mediaControl;//旧版播放器控制栏view 可更改ui,
@property (nonatomic, strong) MZNewMediaControl           *newMediaControl;//默认（横屏/二分屏）播放器控制栏第二版view，可更改ui，
@property (nonatomic, strong) MZOnlyVerticalMediaControl  *onlyVerticalMediaControl;//只支持竖版的播放器控制栏
```

MZMediaPlayerViewDelegate 播放工具的代理 && 播放状态的代理
```objective-c
/**
 全屏/非全屏切换
 */
- (void)playerView:(MZMediaPlayerView *)player fullscreen:(BOOL)fullscreen;
/**
 播放按钮
 */
- (void)playerPlayClick:(BOOL)isPlay;
/**
 快进退 进度回调
 */
- (void)playerSeekProgress:(NSTimeInterval)progress;
/**
 快进退 手势回调
 */
- (void)playerSeekLocation:(float)location;
/**
 声音大小手势回调
 */
- (void)playerVoiceSize:(float)size;
/**
 亮度手势回调
 */
- (void)playerLuminance:(float)luminance;
/**
 是否显示下方工具栏
 */
- (void)isPlayToolsShow:(BOOL)isShow;
/**
 倍速按钮点击
 */
- (void)playRateButtonClick:(id)sender;
/**
 投屏按钮点击
*/
- (void)dlnaButtonClick:(id)sender;
/**
 开始播放状态回调
 */
- (void)loadStateDidChange:(MZMPMovieLoadState)type;
/**
 播放中状态回调
 */
- (void)moviePlayBackStateDidChange:(MZMPMoviePlaybackState)type;
/**
 播放结束状态 包含异常停止
 */
- (void)moviePlayBackDidFinish:(MZMPMovieFinishReason)type;
/**
 已经准备好，开始播放
 */
- (void)mediaIsPreparedToPlayDidChange;
/**
 播放失败
 */
- (void)playerViewFailePlay:(MZMediaPlayerView *)player;
```

MZPlayerManager 播放管理器方法介绍
```objective-c
///初始化
- (instancetype)initWithContentURL:(NSURL *)aUrl movieModel:(MZMPMovieScalingMode)movieModel frame:(CGRect)frame isLive:(BOOL)isLive;
///初始化
- (instancetype)initWithContentURLString:(NSString *)aUrlString movieModel:(MZMPMovieScalingMode)movieModel frame:(CGRect)frame isLive:(BOOL)isLive;
///准备播放
- (void)prepareToPlay;
///播放
- (void)play;
///暂停
- (void)pause;
///停止
- (void)stop;
///是否播放
- (BOOL)isPlaying;
///销毁
- (void)shutdown;
///实时下载速度
- (int64_t)trafficStatistic;
///bit率
- (float)dropFrameRate;//bit率
///设置frame
- (void)setViewFrame:(CGRect)frame;
///有背景方式暂停
- (void)setPauseInBackground:(BOOL)pause;
///获取背景是否暂停 NO=后台不暂停 YES=后台暂停
- (BOOL)getPauseInBackground;
///解码器是否开启 是否开始解码
- (BOOL)isVideoToolboxOpen;
///是否开启日志
+ (void)setLogReport:(BOOL)preferLogReport;
///设置指定位置log输出
+ (void)setLogLevel:(MZLogLevel)logLevel;
///检查ffmpeg版本匹配
+ (BOOL)checkIfFFmpegVersionMatch:(BOOL)showAlert;
///检查player版本匹配
+ (BOOL)checkIfPlayerVersionMatch:(BOOL)showAlert version:(NSString *)version;
///关闭
- (void)didShutdown;
```
MZPlayerDelegate 播放状态回调

```objective-c
/**
 开始播放状态回调
 */
- (void)loadStateDidChange:(MZMPMovieLoadState)type;
/**
 播放结束状态 包含异常停止
 */
- (void)moviePlayBackDidFinish:(MZMPMovieFinishReason)type;
/**
 是否准备完成
 */
- (void)mediaIsPreparedToPlayDidChange;
/**
 播放状态回调
 */
- (void)moviePlayBackStateDidChange:(MZMPMoviePlaybackState)type;
/**
 加载第一个画面
 */
- (void)moviePlayFirstVideoFrameRendered;
```

MZDLNA 投屏功能
```objective-c
/**
 搜设备
 */
- (void)startSearch;

/**
 DLNA投屏
 */
- (void)startDLNA;
/**
 DLNA投屏(首先停止)---投屏不了可以使用这个方法
 ** 【流程: 停止 ->设置代理 ->设置Url -> 播放】
 */
- (void)startDLNAAfterStop;

/**
 退出DLNA
 */
- (void)endDLNA;

/**
 播放
 */
- (void)dlnaPlay;

/**
 暂停
 */
- (void)dlnaPause;

/**
 设置音量 volume建议传0-100之间字符串
 */
- (void)volumeChanged:(NSString *)volume;

/**
 设置播放进度 seek单位是秒
 */
- (void)seekChanged:(NSInteger)seek;

/**
 播放切集
 */
- (void)playTheURL:(NSString *)url;
```

MZDLNADelegate 投屏代理
```objective-c
@protocol MZDLNADelegate <NSObject>

@optional
/**
 DLNA局域网搜索设备结果
 @param devicesArray <MZCLUPnPDevice *> 搜索到的设备
 */
- (void)searchDLNAResult:(NSArray *)devicesArray;

/**
 投屏成功开始播放
 */
- (void)dlnaStartPlay;
```

MZBarrageManager 弹幕功能
```objective-c
/**
 * @brief 打开展示弹幕功能
 *
 * @param view 弹幕展示的view
 */
+ (void)startWithView:(UIView *)view;

/**
 * @brief 发送弹幕
 *
 * @param message 消息内容，为空不发
 * @param userName 发消息的人的名字
 * @param avatar 发消息的人的头像地址
 * @param isMe 是否是自己发的消息
 * @param result 发送消息的结果回调
 *
 */
+ (void)sendBarrageWithMessage:(NSString *)message
                      userName:(NSString *)userName
                        avatar:(NSString *)avatar
                          isMe:(BOOL)isMe
                        result:(void(^)(BOOL isSuccess, NSError *error))result;

/**
 * @brief 销毁弹幕功能
 *
 */
+ (void)destory;
```

MZPreventRecordScreenLabel 防录屏功能
```objective-c
/// 显示防录屏label
+ (void)showRandomLabelWithShowView:(UIView *)showView text:(NSString *)text;

/// 隐藏防录屏label
+ (void)hideRandomLabel;

/// 更改防录屏的字体颜色
+ (void)updateTextColor:(UIColor *)textColor;

/// 更改防录屏的字号
+ (void)updateFont:(UIFont *)textFont;

/// 更改防录屏的时间间隔 - 最低5秒
+ (void)updateTimeInterval:(NSTimeInterval)timeInterval;
```

MZMoviePlayerPlaybackRateView 倍速
```objective-c
/// 非横屏时点倍速播放
- (instancetype)initRatePlayWithRate:(MZPlayBackRate)rate;

/// 横屏时点倍速播放
- (instancetype)initLandscapeRatePlayWithRate:(MZPlayBackRate)rate;

/// 更新倍速按钮的默认字体颜色
- (void)updateNormalTextColor:(UIColor *)color;

/// 更新倍速按钮的选中字体颜色
- (void)updateSelectedTextColor:(UIColor *)color;

/// 更新倍速按钮底部的点的颜色
- (void)updateDotColor:(UIColor *)color;

/// 展示倍速选择UI
- (void)showInView:(UIView *)view;

/// 重置倍速
- (void)renewRate;
```

MZPlaybackRateDelegate 回调
```objective-c
/**
 * @brief 倍速选择回调
 *
 * @param rate 倍速的索引
 * @param rateValue 播放倍速的值 e.g. 0.75/1/1.25/1.5/2
 */
- (void)playbackRateChangedWithIndex:(MZPlayBackRate)rate rateValue:(CGFloat)rateValue;

/**
 * @brief 退出倍速选择界面
 *
 */
-(void)playbackRateViewExit;
```

MZSmallPlayerView 小窗口播放
```objective-c
/// 显示小窗口播放
+ (void)show:(MZMediaPlayerView *)playView finished:(void(^)(void))finished;

/// 隐藏小窗口
+ (void)hide;
```

### **1.3 业务功能控制器API及回调说明**

MZSDKInitManager管理器方法介绍

```objective-c
///实例化SDK
- (void)initSDK:(void (^)(id responseObject))success failure:(void(^)(NSError*error))failure;
```

MZSDKBusinessManager管理器方法介绍
```objective-c
///获取主播信息
+ (void)reqHostInfo:(NSString*)ticketId success:(void (^)(MZHostModel*  responseObject))success failure:(void (^)(NSError *error))failure;
///视频详情
+ (void)reqPlayInfo:(NSString*)ticketId success:(void (^)(MZMoviePlayerModel*  responseObject))success failure:(void (^)(NSError *error))failure;
///回放历史数据
+(void)reqChatHistoryWith :(NSString *)ticketId  offset : (NSInteger)offset limit :(NSInteger)limit last_id:(NSString *)last_id success:(void(^)(NSMutableArray *responseObject))success failure:(void(^)(NSError * error))failure;
///活动商品列表
+(void)reqGoodsList:(NSString *)ticketId offset : (NSInteger)offset limit :(NSInteger)limit success:(void(^)(id responseObject))success failure:(void(^)(NSError * error))failure;
///获取在线用户
+(void)reqGetUserList:(NSString *)ticketId offset :(NSInteger)offset limit :(NSInteger)limit success:(void(^)(id responseObject))success failure:(void(^)(NSError * error))failure;
///点赞
+(void)reqPostPraise:(NSString *)ticketId channel_id:(NSString *)channel_id praises:(NSString *)praises chat_uid:(NSString *)chat_uid success:(void(^)(id responseObject))success failure:(void(^)(NSError * error))failure;
///设置是否debug
+(void)setDebug:(BOOL)isDebug;
///获取是否debug
+(BOOL)isDebug;

/**
 * 开始直播
 *
 * @param username 用户名字
 * @param userAvatar 用户头像
 * @param userId 用户ID
 * @param ticketId 直播活动ID
 * @param live_tk 直播活动凭证
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)startLiveWithUsername:(NSString *)username userAvatar:(NSString *)userAvatar userId:(NSString *)userId ticketId:(NSString *)ticketId live_tk:(NSString *)live_tk success:(void(^)(id response))success failure:(void (^)(NSError *error))failure;

/**
 * 结束直播
 *
 * @param channelId 频道ID
 * @param ticketId 直播活动ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+ (void)stopLive:(NSString *)channelId ticketId:(NSString *)ticketId success:(void(^)(MZLiveFinishModel * model))success failure:(void (^)(NSError *))failure;

/**
 * 禁言单个用户
 *
 * @param ticketId 直播活动ID
 * @param uid 用户ID
 * @param isBanned 是否开启禁言 e.g YES=开启，NO=关闭
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)bannedOrUnBannedUserWithTicketId:(NSString *)ticketId uid:(NSString *)uid isBanned:(BOOL)isBanned success:(void (^)(id))success failure:(void (^)(NSError *))failure;

/**
 * 聊天室里是否可以聊天
 *
 * @param channelId 频道ID
 * @param ticketId 直播活动ID
 * @param isChat 是否可以聊天 e.g YES=可以，NO=不可以
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)blockAllOrAlowChatWithChannelId:(NSString *)channelId ticketId:(NSString *)ticketId isChat:(BOOL)isChat success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;

/**
 * 获取文档列表信息
 *
 * @param channelId 频道ID
 * @param ticketId 直播活动ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getDocumentListWithChannelId:(NSString *)channelId ticketId:(NSString *)ticketId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;

/**
 * 获取文档详情
 *
 * @param documentId 文档ID - 直播的时候文档ID为空
 * @param ticketId 直播活动ID
 * @param isLive 是否是直播
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getDocumentInfoWithDocumentId:(NSString *)documentId ticketId:(NSString *)ticketId isLive:(BOOL)isLive success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;

/**
 * 获取文档下载信息
 *
 * @param channelId 频道ID
 * @param ticketId 直播活动ID
 * @param documentId 文档ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getDocumentURLStringWithChannelId:(NSString *)channelId ticketId:(NSString *)ticketId documentId:(NSString *)documentId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;

/**
 * 获取我下载的文档列表
 *
 * @param offset 偏移
 * @param limit  请求个数
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getMyDocumentListWithOffset:(NSInteger)offset limit:(NSInteger)limit success:(void(^)(NSMutableArray *responseObject))success failure:(void(^)(NSError * error))failure;

/**
 * 获取该活动的投票信息
 *
 * @param channelId 频道ID
 * @param ticketId 直播活动ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getVoteInfoWithChannelId:(NSString *)channelId ticketId:(NSString *)ticketId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;


/**
 * 获取该投票的所有选项
 *
 * @param voteId 该场投票的ID
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)getVoteOptionWithVoteId:(NSString *)voteId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;


/**
 * 对该场投票进行投票操作
 *
 * @param ticketId 直播活动ID
 * @param voteId 该场投票的ID
 * @param optionId 选项ID，多选的话，每个选项的ID用逗号连接
 * @param success 成功回调
 * @param failure 失败原因回调
 */
+(void)goToVoteWithTicketId:(NSString *)ticketId voteId:(NSString *)voteId optionId:(NSString *)optionId success:(void(^)(id responseObject))success failure:(void (^)(NSError *))failure;
```

MZHostModel介绍
```objective-c
@property (nonatomic ,copy) NSString *uid;//用户内部的id
@property (nonatomic ,copy) NSString *nickname;//用户名字
@property (nonatomic ,copy) NSString *avatar;//用户头像地址
@property (nonatomic ,copy) NSString *unique_id;//用户唯一id
```
MZMoviePlayerModel介绍
```objective-c
@property (nonatomic, strong) NSString * channel_id;//频道ID
@property (nonatomic, strong) NSString * cover;//活动封面
@property (nonatomic, assign) int status;// 直播状态 1:直播 2:回放 3:断流
@property (nonatomic, assign) int live_type; // 直播类型 0:视频 1:语音
@property (nonatomic, strong) NSString *popular;//活动pv
@property (nonatomic, strong) MZMoviePlayerMsg_conf *msg_config;
@property (nonatomic, strong) MZMoviePlayerChat_conf *chat_config;
@property (nonatomic, strong) MZMoviePlayerVideoModel *video;
@property (nonatomic, strong) NSString *chat_uid;//自己在聊天室里的id
@property (nonatomic, strong) NSString *unique_id;//第三方传递过来的唯一id
@property (nonatomic, assign) int view_mode;// 观看权限 1:免费 2:vip 3:付费 4:密码  5:白名单观看 6:F码观看
@property (nonatomic, strong) NSString *ticket_id;//活动id
@property (nonatomic, assign) int user_status;// 用户状态 1:正常 2:被踢出 3:禁言
@property (nonatomic, strong) NSString *like_num;// 用户点赞数量
@property (nonatomic, strong) NSString *uv;//uv
@property (nonatomic, assign) int *live_style;// 直播样式 0:横屏 1:竖屏
@property (nonatomic,   copy) NSString *webinar_onlines;//进入频道的时候的总在线人数
@property (nonatomic, assign) BOOL isChat;//聊天室是否可以聊天
@property (nonatomic, assign) BOOL isBarrage;//聊天室配置是否可以发送弹幕
@property (nonatomic, assign) BOOL isRecord_screen;//活动是否开启防录屏
@property (nonatomic, strong) MZRoomNotice *notice;//公告配置
@property (nonatomic, assign) BOOL isHideChatHistory;//是否隐藏历史记录
@property (nonatomic, assign) BOOL isShowVote;//是否显示投票
@property (nonatomic, assign) BOOL isShowDocument;//是否显示文档
@property (nonatomic, assign) BOOL isShowSign;//是否显示签到
@property (nonatomic, strong) MZSignInfo *signInfo;//签到配置
```
MZMoviePlayerVideoModel介绍
```objective-c
@property (nonatomic, strong) NSString *url;//播放url
@property (nonatomic, strong) NSString *http_url;//http地址
```
MZMoviePlayerChat_conf介绍
```objective-c
@property (nonatomic, strong) NSString *pub_url;//发消息地址
@property (nonatomic, strong) NSString *receive_url;//收消息地址
@property (nonatomic, strong) NSString *token;//token
@property (nonatomic, strong) NSString *room;//房间id
@property (nonatomic, strong) NSString *chat_uid;//自己在直播间内的id
```
MZMoviePlayerMsg_conf介绍
```objective-c
@property (nonatomic, strong) NSString *msg_srv;
@property (nonatomic, strong) NSString *msg_listen_srv;
@property (nonatomic, strong) NSString *pub_url;
@property (nonatomic, strong) NSString *msg_online_srv;//长连接地址
@property (nonatomic, strong) NSString *domain;
@property (nonatomic, strong) NSString *room;
@property (nonatomic, strong) NSString *msg_token;//消息token
@property (nonatomic, strong) NSString *chat_uid;
```
MZRoomNotice 公告配置介绍
```objective-c
@property (nonatomic, assign) BOOL is_top_notice;//公告是否置顶
@property (nonatomic,   copy) NSString *notice_content;//公告内容
```

MZSignInfo 签到配置介绍
```objective-c
@property (nonatomic,   copy) NSString *channel_id;//频道ID
@property (nonatomic,   copy) NSString *ticket_id;//活动ID
@property (nonatomic,   copy) NSString *title;//投票标题
@property (nonatomic, assign) int sign_id;//签到的ID
@property (nonatomic, assign) int status;//签到的状态，0-未开始，1-已开始， 2-已结束
@property (nonatomic, assign) BOOL is_sign;//是否已经签到
@property (nonatomic, assign) int delay_time;//延迟多久展示投票界面
@property (nonatomic, assign) BOOL is_force;//是否强制显示
@property (nonatomic, assign) int force_type;//1,填写后才可观看   2，可跳过观看
@property (nonatomic,   copy) NSString *access_url;//签到web地址
@property (nonatomic, assign) int redirect_sign;//是否显示webView签到
@property (nonatomic, assign) int is_expired;//是否过期
```

### **1.4互动消息控制器API及回调说明**
MZChatKitManager介绍
```objective-c
///直播发送聊天信息
 + (void)sendText:(NSString *)msgText host:(NSString *)hostUrl token:(NSString *)token userID:(NSString*)userID userNickName:(NSString*)userNickName userAvatar:(NSString*)userAvatar isBarrage:(BOOL)isBarrage success:(void(^)(MZLongPollDataModel * msgModel))success failure:(void(^)(NSError * error))failure;

///直播长连接
- (void)setLongPoll:(NSString *)receive_url;
///断开直播长连接
- (void)closeLongPoll;

///直播socketIO
- (void)setSocketIO:(NSString *)srv token:(NSString*)token block:(void(^)(BOOL result))block;
///关闭直播socketIO
- (void)sendSocketMessageWithEvent:(NSString *)event content:(NSArray *)content;

///启动即时消息及socket
- (void)startTimelyChar:(NSString *)ticket_id receive_url:(NSString *)receive_url srv:(NSString *)srv token:(NSString *)token;
///关闭Socket
- (void)closeSocketIO;

//发送统计事件（play) 自动播放或者开始播放
- (void)sendStatisticsOfPlayEventWithTicket_id:(NSString *)ticket_id speed:(CGFloat)speed;

//发送统计事件（end）播放暂停/结束 e.g.
- (void)sendStatisticsOfEndEventWithTicket_id:(NSString *)ticket_id;

//发送切换倍速事件（changeSpeed）
- (void)sendStatisticsOfChangeSpeedWithTicket_id:(NSString *)ticket_id speed:(CGFloat)speed;
```
MZChatKitDelegate回调介绍
```objective-c
/*!
 直播时参会人数发生变化
 */
- (void)activityOnlineNumberdidchange:(NSString *)onlineNo;
/*!
 直播时礼物数发生变化
 */
- (void)activityOnlineNumGiftchange:(NSString *)onlineGiftMoney;
/*!
 直播时收到一条新消息
 */
- (void)activityGetNewMsg:(MZLongPollDataModel *)msg;
```
MZLongPollDataModel介绍
```objective-c
@property (nonatomic,   copy) NSString * id;
@property (nonatomic,   copy) NSString * userId;
@property (nonatomic,   copy) NSString * userName;
@property (nonatomic,   copy) NSString * userAvatar;
@property (nonatomic,   copy) NSString * room;
@property (nonatomic, assign) MsgType    event; //消息类型
@property (nonatomic,   copy) NSString * time;
@property (nonatomic,   copy) NSString * app;
@property (nonatomic,   copy) NSString * realRoom;
@property (nonatomic, assign) UserRoleType role;
@property (nonatomic, strong) MZActMsg * data;
@property (nonatomic, strong) NSString * goods_name;
@property (nonatomic, assign) int      goods_id;
@property (nonatomic, strong) NSString * goods_pic;
@property (nonatomic, assign) int      buy_num;
@property (nonatomic, strong) NSString * imgSrc;

//数据解析
+(MZLongPollDataModel *)initWithDict:(NSDictionary *)data;

//历史数据解析
+ (MZLongPollDataModel *)initWithChatHistoryDict:(NSDictionary *)dictionary;
```
# **2.枚举、状态常亮、错误码描述**
### **2.1播放器枚举介绍**
IJKLogLevel 指定位置输出log

```objective-c
k_MZ_LOG_UNKNOWN //不输出
k_MZ_LOG_DEFAULT //默认输出
k_MZ_LOG_VERBOSE 
k_MZ_LOG_DEBUG  
k_MZ_LOG_INFO 
k_MZ_LOG_WARN 
k_MZ_LOG_ERROR 
k_MZ_LOG_FATAL
k_MZ_LOG_SILENT 
```
MZMPMovieLoadState 开始播放状态

```objective-c
MZMPMovieLoadStateUnknown  //不确定
MZMPMovieLoadStatePlayable  //可播放
MZMPMovieLoadStatePlaythroughOK   //播放
MZMPMovieLoadStateStalled //失效
```
MZMPMovieFinishReason 结束状态

```objective-c
MZMPMovieFinishReasonPlaybackEnded,//播放结束
MZMPMovieFinishReasonPlaybackError,//结束失败
MZMPMovieFinishReasonUserExited//用户退出
```
MZMPMoviePlaybackState 播放状态

```objective-c
MZMPMoviePlaybackStateStopped,//停止
MZMPMoviePlaybackStatePlaying,//正在播放
MZMPMoviePlaybackStatePaused,//暂停
MZMPMoviePlaybackStateInterrupted,//中断
MZMPMoviePlaybackStateSeekingForward,//快进
MZMPMoviePlaybackStateSeekingBackward,//后退
MZInitPlayerError//播放错误
```

MZMPMovieScalingMode播放视频的填充模式
```objective-c
MZMPMovieScalingModeNone,       
MZMPMovieScalingModeAspectFit,  
MZMPMovieScalingModeAspectFill, 
MZMPMovieScalingModeFill       
```

MZMediaControlInterfaceOrientation播放器控制栏的UI版本
```objective-c
MZMediaControlInterfaceOrientationMaskAll_old = 0,//播放器控制栏（横屏/二分屏自适应）旧版
MZMediaControlInterfaceOrientationMaskAll_new,//播放器控制栏（横屏/二分屏自适应）新版
MZMediaControlInterfaceOrientationMaskPortrait,//播放器控制栏（纯竖屏版本）
```

### **2.2推流枚举**
mz_rtmp_state推流状态

```objective-c
mz_rtmp_state_idle,//默认情况
mz_rtmp_state_connecting,//连接中
mz_rtmp_state_connected,//连接成功
mz_rtmp_state_opened,//已打开，可以streaming了
mz_rtmp_state_closed,//关闭，发送后回到idle状态
mz_rtmp_state_error_write,//写入失败，发送完毕回到open状态
mz_rtmp_state_error_open,//打开失败，发送后回到idle
mz_rtmp_state_error_net,//多次连接失败，网络错误
```

MZCaptureSessionPreset直播视频分辨率

```objective-c
MZCaptureSessionPreset360x640 = 0,//低分辨率
MZCaptureSessionPreset540x960 = 1,//中分辨率
MZCaptureSessionPreset720x1280 = 2//高分辨率
```

MZLiveAudioQuality直播音频分质量

```objective-c
MZLiveAudioQuality_Low = 0,//低质量
MZLiveAudioQuality_Medium = 1,//中质量
MZLiveAudioQuality_High = 2,//高质量
MZLiveAudioQuality_VeryHigh = 3,//超高质量
```

MZLiveAudioBitRate直播音频码率
```objective-c
MZLiveAudioBitRate_32Kbps = 32000,// 32Kbps 音频码率
MZLiveAudioBitRate_64Kbps = 64000,// 64Kbps 音频码率
MZLiveAudioBitRate_96Kbps = 96000,// 96Kbps 音频码率
MZLiveAudioBitRate_128Kbps = 128000,// 128Kbps 音频码率
MZLiveAudioBitRate_Default = MZLiveAudioBitRate_96Kbps//默认音频码率，默认为 96Kbps
```

MZLiveAudioSampleRate直播音频采样率
```objective-c
MZLiveAudioSampleRate_16000Hz = 16000,// 16KHz 采样率
MZLiveAudioSampleRate_44100Hz = 44100,// 44.1KHz 采样率
MZLiveAudioSampleRate_48000Hz = 48000,// 48KHz 采样率
MZLiveAudioSampleRate_Default = MZLiveAudioSampleRate_44100Hz// 默认音频采样率，默认为 44.1KHz
```


# 3. 下载器
## 3.1 下载任务回调
```
/**
 单个任务下载成功
 */
- (void)downloaderFinished:(MZDownLoader *)download;
/**
 单个任务下载失败
 */
- (void)downloaderFailed:(MZDownLoader *)download;
/**
 单个任务的下载进度
 */
- (void)downloader:(MZDownLoader *)download Progress:(double)progess;
/**
 单个任务下载开始/继续
 */
- (void)downloaderStart:(MZDownLoader *)download;
/**
 单个任务下载暂停
 */
- (void)downloaderPause:(MZDownLoader *)download;
```

## 3.2 给下载任务添加代理
```
/**
 给某个任务添加代理
 
 @param target 接受代理的target
 @param loader 任务模型
 */
- (void)addDelegateWithTarget:(id)target loader:(MZDownLoader *)loader;
/**
 给某个任务移除代理
 
 @param loader 任务模型
 */
- (void)removeDelegateWithLoader:(MZDownLoader *)loader;
```

## 3.3 下载任务的增删改查
```
/**
 添加下载任务
 
 @param url 下载地址
 */
- (void)addDownloadWithM3u8URL:(NSURL *)url completeBlock:(void (^)(MZDownLoader *downloader, NSString *errorString))completeBlock;

/**
 通过下载链接，获取下载模型
 
 @param url 下载地址
 @return MZDownLoader
 */
- (MZDownLoader * _Nullable)getDownLoader:(NSURL *)url;

/**
 获取全部任务
 */
- (NSMutableArray <MZDownLoader *>*)getAllTask;

/**
 获取所有未完成的下载任务
 
 @return 返回模型列表，为空则返回空
 */
- (NSMutableArray <MZDownLoader *>*)getAllNotCompleteTask;

/**
 获取所有已完成的下载任务
 
 @return 返回模型列表，为空则返回空
 */
- (NSMutableArray <MZDownLoader *>*)getAllCompleteTask;

/**
 获取所有执行中的任务
 
 @return 返回模型列表，为空则返回空
 */
- (NSMutableArray <MZDownLoader *>*)getAllDownLoadingTask;

/**
 分页获取所有已经完成的任务
 
 @param page 当前页，不能小于1
 @param number 每页数量，不能小于1
 @return 返回模型列表，为空则返回空
 */
- (NSMutableArray <MZDownLoader *>*)getAllCompleteTaskWithPage:(NSInteger)page number:(NSInteger)number;

/**
 分页获取所有未完成的普通任务
 
 @param page 当前页，不能小于1
 @param number 每页数量，不能小于1
 @return 返回模型列表，为空则返回空
 */
- (NSMutableArray <MZDownLoader *>*)getAllNotCompleteTaskWithPage:(NSInteger)page number:(NSInteger)number;

/**
 分页获取所有下载任务
 
 @param page 当前页，不能小于1
 @param number 每页数量，不能小于1
 @return 返回模型列表，为空则返回空
 */
- (NSMutableArray <MZDownLoader *>*)getAllTaskWithPage:(NSInteger)page number:(NSInteger)number;
```
## 3.4 获取下载任务的各种状态
```
/**
 获取某个任务的状态
 
 @param loader 任务模型
 @return MZDownLoaderState
 */
- (MZDownLoaderState)getTaskState:(MZDownLoader *)loader;

/**
 获取某个任务的大小（只有下载完成才会获取到）
 
 @param loader 任务模型
 @return 文件大小字符串 eg. 3.5M
 */
- (NSString *)getFileSize:(MZDownLoader *)loader;

/**
 获取某个任务的m3u8的下载地址
 
 @param loader 任务模型
 */
- (NSString *)getTaskM3U8DownLoadURLString:(MZDownLoader *)loader;

/**
 获取某个任务的当前缓存进度
 
 @param loader 任务模型
 */
- (double)getTaskCacheProgress:(MZDownLoader *)loader;

/**
 下载任务是否存在
 @param url 下载地址
 @return bool
 */
- (BOOL)taskExits:(NSURL *)url;
```

## 3.5 下载任务的各种控制
```
/**
 开始所有的任务
 */
- (void)startAll;
/**
 开始/继续单一任务
 
 @param loader 任务模型
 */
- (BOOL)start:(MZDownLoader *)loader;

/**
 暂停所有的任务
 */
- (void)pauseAll;
/**
 暂停单一任务
 
 @param loader 任务模型
 */
- (void)pause:(MZDownLoader *)loader;

/**
 取消所有的任务，删除不可恢复
 */
- (void)cancelAll;
/**
 取消单一任务，，删除不可恢复
 
 @param loader 任务模型
 */
- (void)cancel:(MZDownLoader *)loader;

```

# 1. 概述
盟主直播SDK是一款辅助于盟主直播的推流及拉流工具，此工具仅限用于盟主直播业务，需在盟主开放平台进行认证授权方可使用。盟主直播SDK主要实现功能有视频直播推流、视频直播、点播拉流及聊天等业务功能，其推流功能采用摄像头数据抓取并进行编码后推送至盟主服务器，播放功能实现对盟主直播及点播视频的编解码播放。盟主直播SDK接入方式简洁、方便，其功能实现效果稳定、高效。
通过本项目，开发者可以详细了解到如何使用盟主直播SDK，如何进行直播推流，拉流，回放视频播放，如何实现聊天功能，发送礼物，在线文档直播，商城搭建，问答系统搭建，倍速，弹幕，小窗口播放等，开发者还可以在本项目基础上，进行定制和二次开发。

本项目包含以下功能：
** 直播 **
固定推流UI、普通视频直播、纯语音直播、静音、美颜动态调节、分辨率动态调节、镜像、闪光灯、镜像、前后置摄像头动态切换、直播开始倒计时、实时展示帧率、直播时长等

** 播放 **
固定播放UI、竖屏播放、二分屏播放、横屏播放、投屏、倍速、防录屏、小窗口播放、弹幕组件、
视屏封面等

** 聊天 **
文字聊天、表情聊天(可自定义表情)、聊天历史、在线观众列表等

** 互动 **
文档功能、问答功能、礼物功能、签到功能、投票功能、公告功能(支持后台配置)等

** 商品 **
商品列表、循环播放推荐商品

** 下载 **
视频多线程下载、实时展示进度、支持后台下载等

** 其他 **
支持踢出直播间、聊天室禁言、个人禁言、弹幕开关、举报系统、支持后台配置是否显示历史记录支持自定义菜单和页面、
