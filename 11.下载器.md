## 概述
盟主下载器是一款可以下载m3u8视频到本地的下载器。根据播放地址自动解析视频的所有ts切片，并进行多线程下载，下载完毕后可使用盟主播放器进行播放（播放器使用请参照 5. 播放器）。具体可下载demo查看示例。

## 快速集成
- cocoapods集成
```objective-c
* pod 'MZDownLoaderSDK','2.4.0'#如需使用后台下载功能，请在工程的Background Modes里选中Audio
```

## 功能使用
```
// 可自行控制播放器
@property (nonatomic, strong, readonly) AVAudioPlayer *player;//后台常驻音乐播放器

// 进入后台是否支持下载，默认是支持
[[MZDownLoaderCenter shareInstanced] setBackgroundModeSupportDownLoad:YES];

// 通过下载地址判断任务是否存在
[[MZDownLoaderCenter shareInstanced] taskExits:url];

// 添加下载任务
[[MZDownLoaderCenter shareInstanced] addDownloadWithM3u8URL:[NSURL URLWithString:list[index]] completeBlock:^(MZDownLoader *downloader, NSString *errorString) {
    dispatch_async(dispatch_get_main_queue(), ^{
        if (errorString) {
             NSLog(@"errorString = %@",errorString);
        } else {
            [self.dataArray insertObject:downloader atIndex:0];
            [self reloadTableData];
            // 开始/继续下载
            [[MZDownLoaderCenter shareInstanced] start:downloader];
        }
    });
}];

// 暂停下载任务
[[MZDownLoaderCenter shareInstanced] pause:downloader];

// 删除下载任务
[[MZDownLoaderCenter shareInstanced] cancel:loader];

// 开始所有任务
[[MZDownLoaderCenter shareInstanced] startAll];

// 暂停所有任务
[[MZDownLoaderCenter shareInstanced] pauseAll];

// 给指定任务添加进度和状态监听
[[MZDownLoaderCenter shareInstanced] addDelegateWithTarget:self loader:self.loader];

// 移除任务代理
[[MZDownLoaderCenter shareInstanced] removeDelegateWithLoader:loader];

// 获取任务的本地播放地址
[[MZDownLoaderCenter shareInstanced] getLocalPlayM3U8URLString:self.loader handle:^(NSString * _Nonnull m3u8URLString, NSString * _Nonnull errorString) {
    if (errorString.length) {
        NSLog(@"errorString = %@",errorString);
    } else {
        self.playVC = [[PlayerViewController alloc] init];
        self.playVC.mvUrl = m3u8URLString;
        [[self viewController] presentViewController:self.playVC animated:YES completion:nil];
        return;
    }
}];

/// 获取某个任务的状态
MZDownLoaderState taskState = [[MZDownLoaderCenter shareInstanced] getTaskState:loader];

// 获取某个任务的大小 返回文件大小字符串 eg. 3.5M（只有下载完成才会获取到）
NSString *fileSize = [[MZDownLoaderCenter shareInstanced] getFileSize:loader];

// 通过模型获取任务的m3u8的下载地址
NSString *taskURLString = [[MZDownLoaderCenter shareInstanced] getTaskM3U8DownLoadURLString:loader];

// 获取某个任务的当前缓存进度
double taskProgress = [[MZDownLoaderCenter shareInstanced] getTaskCacheProgress:loader];

```
## MZDownLoaderCenter 下载代理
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

## MZDownLoaderCenter 任务状态
```
typedef enum : NSUInteger {
    MZDownLoaderState_Wait = 0,//等待
    MZDownLoaderState_Downloading,//下载
    MZDownLoaderState_Pause,//暂停
    MZDownLoaderState_Finish,//完成
    MZDownLoaderState_Fail,//失败
    MZDownLoaderState_Stop,//停止
} MZDownLoaderState;
```

## MZDownLoaderCenter 任务列表管理的方法
```
// 获取所有任务
self.dataArray = [[MZDownLoaderCenter shareInstanced] getAllTask];
[self.tableView reloadData];

// 分页获取所有任务
self.dataArray = [[MZDownLoaderCenter shareInstanced] getAllTaskWithPage:1 number:10];
[self.tableView reloadData];

// 获取所有完成的任务
self.dataArray = [[MZDownLoaderCenter shareInstanced] getAllCompleteTask];
[self.tableView reloadData];

// 分页获取所有已完成的任务
self.dataArray = [[MZDownLoaderCenter shareInstanced] getAllCompleteTaskWithPage:1 number:10];
[self.tableView reloadData];

// 获取所有未完成的任务
self.dataArray = [[MZDownLoaderCenter shareInstanced] getAllNotCompleteTask];
[self.tableView reloadData];

// 分页获取所有未完成的任务
self.dataArray = [[MZDownLoaderCenter shareInstanced] getAllNotCompleteTaskWithPage:1 number:10];
[self.tableView reloadData];
```
## 常见问题
- 是否支持后台下载？

下载器采用后台播放无声音乐方式进行后台保活，如需使用后台下载功能，请在工程的Background Modes里选中Audio。
```
// 进入后台是否支持下载，默认是支持
[[MZDownLoaderCenter shareInstanced] setBackgroundModeSupportDownLoad:YES];//YES为支持
```

- 后台常驻逻辑?

```
1，无任务或者任务未开始 - 进入后台程序停止。

2，有任务正在下载 - 如果支持后台下载，将后台长驻，直到所有任务下载完成，程序自动停止。如果不支持后台下载，程序直接停止。
```

- 播放下载好的视频的注意事项

再使用盟主播放器的时候，有个isLive字段来区分是直播还是回放视频，如果播放下载好的视频，请将此字段设置为YES。比如：
```
self.playerManager = [[MZPlayerManager alloc]initWithContentURL:self.url movieModel:self.movieModel frame:self.view.bounds isLive:YES];
```
