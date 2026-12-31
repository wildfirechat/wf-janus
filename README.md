# 野火音视频高级版媒体服务
野火音视频高级版媒体服务，基于[janus](https://github.com/meetecho/janus-gateway)二次开发而来，开发仅限于与野火IM对接，修改开源代码在[这里](https://github.com/heavyrain2012/janus-gateway)，没有做任何功能的修改。使用方法如下：

## 高级版的特点
高级版是通过云服务器中转，通信质量更有保障，详情请参考[链接](https://docs.wildfirechat.cn/blogs/野火音视频简介.html)，另外支持超级会议模式，支持无限人数参与，请参考[链接](https://docs.wildfirechat.cn/blogs/野火音视频之超级会议.html)。

## 服务器的选用
由于使用的是SFU架构，所有流量都经过媒体服务，对带宽的要求非常高。如果使用固定带宽，价格会非常高昂。建议使用按照流量计费，大部分云服务器都能达到200Mbps，可以支持较大的通话容量。按量计费相比按带宽计费，费用会节省更多。

客户端会跟Janus服务进行直连，所以就需要Janus服务部署在公网，或者有足够多的UDP端口映射到公网。

## 部署方式
媒体服务支持两种部署方式，任选其一：

- **方式一：Docker 部署**（适合已有 Docker 环境的服务器）
- **方式二：免 Docker 自包含运行时部署**（适合不方便安装 Docker 的服务器）

两种方式的配置、客户端使用完全一致，仅部署命令不同。

完整部署流程（两种方式通用，顺序如下）：

1. 按所选方式下载并部署媒体服务（见下）
2. 修改配置文件：[修改配置](#修改配置)
3. 开放防火墙端口：[防火墙和安全组设置](#防火墙和安全组设置)
4. 修改 IM 服务：[修改IM服务](#修改im服务)
5. 启动媒体服务：[启动媒体服务](#启动媒体服务)

### 方式一：Docker 部署

#### 下载 Docker 镜像
最新版本从这里下载：x86_64镜像在[这里](./release/2026.9.2/wildfire_janus_91f9b281_amd64.tar)；arm64镜像在[这里](./release/2026.9.2/wildfire_janus_91f9b281_arm64.tar)

选择对应架构的镜像，镜像下载之后通过如下命令导入:
```
sudo docker load -i wildfire_janus_amd64.tar
```
> arm服务器请导入对应的arm镜像，不能弄混了。

镜像导入后的后续步骤（按顺序）：
- 修改配置文件：[修改配置](#修改配置)（Docker方式把配置目录挂载到容器，见下方启动命令）
- 开放防火墙端口：[防火墙和安全组设置](#防火墙和安全组设置)
- 修改 IM 服务：[修改IM服务](#修改im服务)
- 启动服务：[启动媒体服务](#启动媒体服务) → "Docker 方式启动"

升级：下载新版本镜像后重新 `sudo docker load -i` 覆盖导入，然后重启容器即可；配置文件在宿主机上（启动时 `-v` 挂载），不会受影响。

### 方式二：免 Docker 自包含运行时部署

不需要安装Docker，也不依赖其他任何软件，适合无法安装Docker的环境。

#### 下载发布包
x86_64版本在[这里](./wf-janus-linux-x86_64-runtime.tar.gz)；arm64版本在[这里](./wf-janus-linux-aarch64-runtime.tar.gz)
> 用 `uname -m` 命令查看服务器架构：输出 `x86_64` 选 x86_64 包，输出 `aarch64` 选 arm64 包。

#### 部署步骤
1. 上传发布包到服务器，解压到```/var/janus```目录（**注意：一定要解压到/var/janus目录里面**）：
    ```
    mkdir -p /var/janus && tar xzf wf-janus-linux-x86_64-runtime.tar.gz -C /var/janus
    ```
    > arm服务器请使用对应的arm发布包，解压命令同理。

解压完成后，按顺序完成以下通用步骤（配置文件和启动命令的详细说明见各章节）：
- 修改配置文件：[修改配置](#修改配置)（免Docker方式直接修改 ```/var/janus/janus/etc/janus/``` 下的文件，主要是```janus.transport.mqtt.jcfg```中的```im_host```）
- 开放防火墙端口：[防火墙和安全组设置](#防火墙和安全组设置)
- 修改 IM 服务：[修改IM服务](#修改im服务)
- 启动服务：[启动媒体服务](#启动媒体服务) → "免 Docker 方式启动"

#### 开机自启（可选但推荐）
发布包内已带systemd服务文件，部署完成后执行：
```
sudo cp /var/janus/wf-janus.service /etc/systemd/system/
sudo vi /etc/systemd/system/wf-janus.service     # 把 DOCKER_IP= 后面改成你的服务器IP
sudo systemctl daemon-reload
sudo systemctl enable --now wf-janus
```
> 使用systemd自启后，就不要再手动执行```./run-janus.sh```，两者二选一。

> **⚠️ 多路并发必读：systemd 服务文件必须带 ```LimitNOFILE=655360```**（新版发布包内的 ```wf-janus.service``` 已自带）。
> systemd 默认文件描述符上限通常只有 1024，多路并发会议（如 100 席以上）会迅速耗尽 fd，
> janus 日志出现 ```No file descriptors available``` / ```Error getting list of interfaces... 24```，
> 随后 glib 断言失败（```GLib-ERROR **: Creating pipes for GWakeup: No file descriptors available```，
> 表现为 ```trap int3``` / SIGTRAP 崩溃），服务被 systemd 拉起但**所有会议会话全部中断**。
> 旧版发布包（service 文件没有 LimitNOFILE）请手动在 ```[Service]``` 段添加：
> ```
> LimitNOFILE=655360
> ```
> 然后执行 ```sudo systemctl daemon-reload && sudo systemctl restart wf-janus```。
> 验证：```systemctl show wf-janus -p LimitNOFILE``` 应输出 655360 而不是 1024。
> Docker 方式不受此影响（docker run 默认 fd 上限较高）。

#### 升级
**注意：发布包内包含配置文件，重新解压会覆盖你修改过的配置（如 ```janus.transport.mqtt.jcfg```）。** 升级请按下面步骤，先备份配置再解压：

```
# 1. 备份已修改的配置到 /var/janus 之外
sudo cp -r /var/janus/janus/etc/janus /tmp/janus_config_backup

# 2. 用新发布包覆盖解压
sudo tar xzf 新下载的发布包.tar.gz -C /var/janus

# 3. 恢复你修改过的配置（也可先备份，解压后逐项确认再合并）
sudo rm -rf /var/janus/janus/etc/janus
sudo cp -r /tmp/janus_config_backup /var/janus/janus/etc/janus

# 4. 重启服务
sudo systemctl restart wf-janus   # 或重新执行 ./run-janus.sh
```

> 如果新版本对配置有新增项，步骤3恢复后需要对照新包的 ```janus/etc/janus/``` 手动补充，或用 diff 合并：
> ```
> diff -r /tmp/janus_config_backup /var/janus/janus/etc/janus
> ```

## 修改配置
两种部署方式的配置文件内容完全一致，都来自本仓库的[janus_config](./janus_config)目录，仅存放位置不同：
> Docker方式：配置目录在**宿主机**上（下载本仓库[janus_config](./janus_config)目录到服务器），启动时通过 `-v` 参数挂载到容器内的 ```/var/janus/janus/etc/janus```。
> 免Docker方式：发布包已内置该配置目录，解压后直接修改 ```/var/janus/janus/etc/janus/``` 下的文件。

无论哪种方式，需要修改的文件和内容如下：
1. 修改目录下的```janus.transport.mqtt.jcfg```
    ```
    general: {
      enabled = true            # Whether the support must be enabled
      im_host = "im_server_host"  # Wildfire IM server host
      im_port = 80  # Wildfire IM server http port。请保持不变，仅当改动过客户端端口时修改
      client_id = "conference_server_1"				# 必须是IM服务配置conference.client_list的id之一，如果有多个Janus服务，不能重复。
      ...
    }
    ```
    >im_host和im_port是janus访问IM服务短连接的地址和端口，如果janus与im服务在同一个内网中，建议可以使用内网地址，如果使用域名，需要确保janus能够访问这个地址，client_id为了安全，请使用一个随机的uuid，如果部署多台，需要确保每台都的client_id都是唯一的，client_id需要配置到IM服务配置文件中的conference.client_list列表中去。
2. 修改```janus.jcfg```
    ```
    media: {
      ...
      rtp_port_range = "20000-40000"
      ...
    }

    nat: {
      ...
      ice_lite = true
      ...
      ice_enforce_list = "eth0"
      ...
    }

    ```
    > rtp_port_range 为媒体流使用的UDP端口范围，端口至少5000个。UDP端口范围默认是20000-40000，如果修改端口范围建议最小端口大于10000，最大不能超过65535。需要确保服务器防火墙和安全组放开权限，需要确保客户端网络防火墙放开权限。

    > 配置文件中的```ice_enforce_list```配置需要设置上外网IP所对应的网卡。查找网卡名称可以用```ifconfig```命令来查看。

## 防火墙和安全组设置
服务器需要开放UDP指定端口范围的入访权限（默认是20000-40000）。服务器需要去连接IM，需要开通到IM服务的80/1883端口。

## 修改IM服务
IM服务配置文件中修改音视频服务的client_id列表(conference.client_list)、signal_server_address(conference.signal_server_address)。其中：
1. client_id列表要包含所有janus服务的clientId，以逗号分割，为了以后扩展方便，可以预先写入多个id；
2. signal_server_address填写***当前IM服务的内网IP，不能是域名或者别名***，Janus服务只认IP地址，注意这个配置为***当前IM服务的内网IP地址，不是音视频服务的内网IP地址***；

修改配置后重新启动IM服务。

## 启动媒体服务
IM服务启动之后才可以启动媒体服务。根据部署方式选择对应的启动命令：

### Docker 方式启动
```
sudo docker run -it --privileged=true -e DOCKER_IP=YOUR_PUBLIC_IP(服务器公网IP) --name wf_janus_server --net host -v PATH_TO_janus_config(配置文件目录的绝对路径):/var/janus/janus/etc/janus -v PATH_TO_RECORDS_FOLDER(用来保存会议录制的目录的绝对路径):/opt/janus/share/janus/recordings wildfire_janus
```
注意```YOUR_PUBLIC_IP(服务器公网IP)```为Janus服务所在服务器的外网IP，```PATH_TO_janus_config(配置文件目录的绝对路径)```为配置文件的路径，```PATH_TO_RECORDS_FOLDER(用来保存会议录制的目录的绝对路径，需要有写权限)```为录制文件保存目录，**这三个占位符本身需要修改为具体的值，而不是修改```:```后面那部分，其他的不用修改**, 下面是修改后的命令示例:

```
sudo docker run -it --privileged=true -e DOCKER_IP=46.8.147.195 --name wfc_janus_server --net host -v /Users/userName/wf-janus/config:/var/janus/janus/etc/janus -v /Users/userName/records_folder:/opt/janus/share/janus/recordings wildfire_janus
```

上线时需要daemon方式运行，且设置为自动重启。命令如下：
```
sudo docker run -d --privileged=true -e DOCKER_IP=YOUR_PUBLIC_IP --name wf_janus_server --net host -v PATH_TO_janus_config:/var/janus/janus/etc/janus -v PATH_TO_RECORDS_FOLDER:/opt/janus/share/janus/recordings --restart=always wildfire_janus
```

> --restart=always 一定要设置上，因为当出现不可逆错误时，janus服务会退出，这样自动重启就能恢复。
> --net host 参数不能遗忘，janus服务需要跟外网通讯，要么host网络，要么做端口映射。建议host网络性能更好更容易。
> docker 挂载主机目录，请参考 [docker run -v](https://www.cnblogs.com/starfish29/p/10653960.html), [docker volumes](https://docs.docker.com/storage/volumes/)

### 免 Docker 方式启动
```
cd /var/janus && DOCKER_IP=YOUR_PUBLIC_IP(服务器公网IP) ./run-janus.sh
```
> DOCKER_IP为Janus服务所在服务器的外网IP，等价于Docker方式的```--nat-1-1```参数。
> 如需开机自启，参见上方"方式二：免 Docker 自包含运行时部署"中的systemd配置。

## 客户端
确保客户端能够正常运行，能够收发消息；替换音视频高级版的SDK；注意高级版是不需要stun/turn服务，去除掉turn服务的配置。

## 双流模式
双流模式下，客户端会发出去两路视频流，一路是标准流，另外一路是微流。标准流的参数可以通过设置profile接口来更改，微流的流量大小固定为10KB/s。客户端SDK会自动根据view的大小，设置其中最大的一个窗口为标准流，其他都为微流。这样就节省大量的带宽资源。如果不需要双流模式，可以关闭双流模式，客户端只发布和拉取标准流。

## 手动控制视频流
如果主播视频超过一屏，没有显示的主播拉取视频流就是浪费资源的，可以手动控制每个主播的视频流。SDK有个属性```autoSwitchVideoType```，当值为false时，可以通过```setParticipantVideoType```方法来控制主播```不拉取视频流```、```拉取视频大流```和```拉取视频小流```。

## 视频处理
美颜、虚化背景等功能需要处理视频流，SDK有回调，应用实现回调，可以处理视频Frame。

## 通话容量计算
野火普通模式和双流模式的容量计算是不同的。

普通模式下，对于N个参与者来说，每个人都会发送一路上行数据，所以上行路数就是参与者的个数，每个人都接受其他每个人的下行数据，这样下行路数就是N x (N-1)路。

双流模式下，对于N个参与者来说，每个人都会发送一路标准流和一路微，所以上行就是N路标准流，N路微流，每个人都接受一路标准流和N-2路微流，这样下行流量就是N路标准流 + N*(N-2)路微流。

默认情况下一路标准流的带宽需要100KB/s（可以配置），微流是10KB/s。所以普通模式下每个人上行是100KB/s，服务器的上行总流量为N * 100KB/s；双流模式下每个人是110KB/s，服务器的上行总流量为N * 110KB/s。下行时标准模式，每个人的流量为（N - 1） * 100KB/s，服务器总的下行流量为 N * （N - 1） * 100KB/s；双流模式下每个人的流量为 100KB/s +  (N - 2) * 10KB/s，服务器总的下行流量为 N * 100KB/s + N * (N - 2) * 10KB/s。

以9人通话为例子，标准模式下，每人上行100KB/s，下行 8 * 100 = 800KB/s，服务器总上行 9 * 100 = 900KB/s，服务器总下行为 7200KB/s。在双流模式下，每人上行110KB/s，下行 100 + 7 * 10 = 170KB/s，服务器的总上行 9 * 110 = 990KB/s，服务器的总下行为 1530KB/s。可以看出9人会议，双流模式流量上行比普通模式多消耗10%，但下行双流模式比普通模式少接近80%的流量。

野火音视频高级版可以支持会议模式，也就是有N个主播（发布自己的数据和接收其它主播的数据）和M个听众（只接收主播的数据)，同理可以计算对应流量。

如果更改过视频profile，可以实际测量每一路流量大小，从而计算整体容量大小（双流模式下，微流固定是10KB/s，上行数减去微流大小就是标准流的带宽)。

## 水平扩展
通过容量计算方法可以看出，受限于服务器的带宽，单台只能支持有限的通话容量。可以部署多台媒体服务来水平扩展媒体服务。当用户发起音视频通话时，IM服务会Hash分配会议到某台媒体服务。因此可以看出总的容量可以随着媒体服务器的增加而增加，但单个会议的最大容量还是受限于单台服务器的最大带宽。使用超级会议模式时，会议可以扩展到整个系统中，因此当发起大用户数量的视频会议直播时可以选择超级会议模式。

扩展时需要确保每台服务的```client_id```不能重复，请同步修改janus服务的配置文件和IM服务的配置文件，确保janus配置中```client_id```是唯一的，且在IM配置文件中janus ```client_id```列表中。

## 录制文件的处理
Janus支持服务器端录制，在IM服务的配置文件关于janus配置部分有如下配置：
```
#音视频服务录制策略。0 不允许录制，1 总是录制，2 客户端选择是否录制。
conference.record_strategy 1
```
当策略为0时，所有实时音视频都不录制；当策略为1时，所有实时音视频都录制；当策略为2时，客户端发起会议有个是否录制参数，决定是否录制。不支持实时音视频发起后再更改是否录制。

当录制完成后，会保存到启动命令中```PATH_TO_RECORDS_FOLDER```（Docker方式）或```rec_dir```配置（免Docker方式）指定的目录。录制文件的格式为```mjr```，这种格式是直接把每个流的RTP内容写入文件，这样就不会对服务器造成任何的计算压力。录制的文件是每个用户的每个流独立存储，文件名格式如下：
```
videoroom-${roomId}-user-${userId}-${timestamp}-[audio/video]-[0-2].mjr
```
roomId也就是会议id，如果是客户端生成格式是发起者的ID加上```|```加上随机数字，也可以应用层生产会议id发起时填入；userId为此媒体流所属的用户id；timestamp为此媒体流开始的时间；```[audio/video]``` 此媒体类是语音流还是视频流；```[0-2]```媒体类的id，一般音频是```0```，视频大流是```1```，视频小流是```2```。

以9人视频会议为例，每人会录制3个文件，分别是音频文件、视频大流文件和视频小流文件，一共录制27个文件。

janus只能支持这种处理方式，不能录制为常见格式也不能自动合流。因此需要进行后期处理才能够回放，下载[janus-pp-rec](./janus-pp-rec)，然后执行：
```
./janus-pp-rec  videoroom-${roomId}-user-${userId}-${timestamp}-audio-0.mjr 1.opus
./janus-pp-rec  videoroom-${roomId}-user-${userId}-${timestamp}-video-1.mjr 1.mp4
```
再使用ffmpeg把音频和视频结合成一个文件:
```
ffmpeg -i 1.mp4 -i 1.opus -c:v copy -c:a aac call.mp4
```
至此已经为一个用户合成了多媒体文件。回放还需要把多个用户的多媒体合流成一个多媒体文件（ffmpeg可以做到，具体命令请网上搜索，注意起始时间同步），或者播放时播放多个文件。

详情请参考[janus录制](https://janus.conf.meetecho.com/docs/recordings.html)

## 实时字幕和AI会议纪要
会议可以支持实时字幕和AI会议纪要功能，详情请参考野火会议纪要服务，下载链接（[码云](https://gitee.com/wfchat/minutes-server)，[Github](https://github.com/wildfirechat/minutes-server)）。

## 问题排查
0. 高并发会议（100席级）下丢包/重发异常偏高、janus CPU 占用过高。请确认 ```janus.jcfg``` 的 ```media``` 段已打开 ```nack_optimizations = true```（新版发布包默认已打开）。该开关让 janus 在发出关键帧后清空该连接的重发缓冲，打断"丢包→NACK→重发→占用带宽/CPU→更多丢包"的恶性循环。实测 100 席压测：掉会 12→1~2、janus CPU 250%→105%。个别极端场景（接收方迟迟收不到关键帧）可能适得其反，若遇到可改回 false 对比。
1. 音视频依赖IM作为信令通道的，首先确保通话双方能够互相发送文本消息。
2. Janus服务器公网IP配置不对，也就是启动命令中的```DOCKER_IP```参数。一定要使用***Janus服务器的公网IP地址***，不能是域名也不能是内网IP，也不能配置为IM服务的地址（分开部署的情况下）。
3. 没有配置```ice_enforce_list```或者配置错误。请指定为绑定公网IP的网卡。
4. Janus服务挂掉。当出现严重错误或者IM服务节点变动时，Janus会自动退出，需要设置自动重启：Docker方式在启动命令中添加```--restart=always```；免Docker方式使用systemd（```systemctl enable --now wf-janus```），systemd的```Restart=always```会自动拉起服务。
5. Janus没有配置好网络。janus服务需要跟外网通讯：Docker方式需要启动命令中添加参数```--net host```；免Docker方式直接在宿主机网络运行，天然满足。
6. 客户端到服务器的连通问题，这时需要检查云服务器的安全组和防火墙是否开放了对应的UDP端口。确认过安全组和防火墙后如果还是无法正常使用，请再按照下面说明检查端口是否是通的。
7. 移动客户端音视频SDK授权域名不对，请检查客户端配置文件中的***IM host***是不是跟音视频SDK绑定的地址一致。
8. 配置文件格式问题。配置文件都是Unix格式（LF换行），如果在Windows系统上修改配置文件，有可能变成Windows格式（CRLF换行），导致配置解析不正确。建议在Linux上修改配置文件；或者在Windows上修改后，在Linux上使用命令转换成Unix格式：
    ```
    dos2unix /path/to/config/file
    ```
    如果没有安装dos2unix，可以使用sed命令：
    ```
    sed -i 's/\r$//' /path/to/config/file
    ```
9. 免Docker方式下，多路并发会议（100席以上）时janus反复崩溃退出（```trap int3```/SIGTRAP，日志含```No file descriptors available```或```GLib-ERROR **: Creating pipes for GWakeup```）。原因是systemd默认文件描述符上限（通常1024）被耗尽。请确认/etc/systemd/system/wf-janus.service的```[Service]```段有```LimitNOFILE=655360```（新版发布包已自带），没有就加上，然后```sudo systemctl daemon-reload && sudo systemctl restart wf-janus```。用```systemctl show wf-janus -p LimitNOFILE```验证。详见上方"方式二"中的说明。
10. 如果上述检查还是无法解决问题，请抓取IM服务日志，janus服务日志和客户端日志发送给support@wildfirechat.cn，其中IM服务日志需要改成同步写，请参考[IM服务常见问题](https://docs.wildfirechat.cn/faq/server.html)中的问题45。


### UDP端口连通性检查
Janus服务处于公网，客户端无论处于任何NAT之内都应该可以连接。当出现连接超时的错误时，很有可能是Janus与客户端之间UDP端口无法互通。可以用[netcat](https://www.baidu.com/s?wd=netcat)来检查他们之间的连通性。
1. 环境准备: 需要在客户端网络之内准备一台linux或者mac作为测试客户端(不能用同一个机房的服务器，如果本地没有linux或者mac，可以去外网外地购买一台按小时计费的最低配云服务器，一天不到2元，测试完释放花不了多少钱)；在测试客户端和janus服务器上分别安装```netcat```，已知Ubuntu和mac已经预安装了，centos可以用命令```yum install -y nc```来安装。其它系统可以百度怎么安装。
2. 在Janus服务上，执行命令 ```nc -ulvp 30000```。30000为监听UDP端口，需要注意Janus服务配置的端口范围之内。
3. 在客户端上执行命令 ```nc -u YOUR_PUBLIC_IP 30000```。```YOUR_PUBLIC_IP```是Janus服务的公网IP，也是启动命令内的参数。
4. 在客户端输入内容，检查服务器端是否收到对应内容。
5. 服务器端收到后，在服务器端窗口输入内容，检查客户端是否收到对应内容。

如果4、5失败说明网络之间不通，需要运维检查网络环境。如果成功，客户端需要断开，再重试几次。再更换服务器端端口，重复测试几次。UDP检查方案来源于[这里](https://docs.azure.cn/zh-cn/articles/azure-operations-guide/virtual-network/aog-virtual-network-using-netcat-check-the-connectivity#测试-udp-端口连通性)。

## ffmpeg安装
录制音视频转换工具[janus-pp-rec](./janus-pp-rec)需要依赖ffmpeg库3.X，一般通过命令直接安装即可。如果无法直接安装，也可以下载源码编译安装：
```
wget https://github.com/FFmpeg/FFmpeg/releases/download/n3.0/ffmpeg-3.0.tar.gz
tar -xzvf ffmpeg-3.0.tar.gz
cd ffmpeg-3.0
./configure --prefix=/usr --enable-shared
make
sudo make install
```

## 服务兼容
服务在2021.8.4日和2022.7.14日有重大升级，需要确保janus服务、IM服务和客户端SDK同时使用这个日期之前的版本或者之后的版本。如果是新的janus服务和IM服务，旧的客户端SDK，可能会有部分旧型号的手机无法接通，已知影响手机为iphone8及之前型号，Android还没有发现有不能接通问题。请升级时注意janus服务和IM服务同时升级，客户端也要尽量升级。

## 关于野火音视频高级版的一些基础知识
如果需要更好地二次开发和使用，请详细阅读[野火音视频高级版的一些基础知识](https://docs.wildfirechat.cn/blogs/野火音视频高级版的一些知识.html)，确保您对野火音视频高级版有一定的了解。

## 历史版本
- 2025.10.11版本：x86_64镜像在[这里](http://static.wildfirechat.net/wildfire_janus_5742f701_amd64.tar)；arm64镜像在[这里](http://static.wildfirechat.net/wildfire_janus_5742f701_arm64.tar)
- 如果IM服务是2025.10.11日之前的版本：x86_64镜像在[这里](http://static.wildfirechat.net/wildfire_janus_amd64_ff1f4f4e.tar)；arm64镜像在[这里](http://static.wildfirechat.net/wildfire_janus_arm64_ff1f4f4e.tar)
- 如果IM服务是2024.10.4日之前的版本：x86_64镜像在[这里](http://static.wildfirechat.net/wildfire_janus_amd64_before_20241004.tar)；arm64镜像在[这里](http://static.wildfirechat.net/wildfire_janus_arm64_before_20241004.tar)
- 如果IM服务是2022.7.14日之前的版本：x86_64镜像在[这里](http://static.wildfirechat.cn/wildfire_janus_amd64_before_20220714.tar)；arm64镜像在[这里](http://static.wildfirechat.cn/wildfire_janus_arm64_before_20220714.tar)
- 如果IM服务是2021.8.4日之前的版本：x86_64镜像在[这里](http://static.wildfirechat.net/wildfire_janus_amd64_legacy.tar)；arm64镜像在[这里](http://static.wildfirechat.net/wildfire_janus_arm64_legacy.tar)

## 鸣谢
本产品基于[janus](https://github.com/meetecho/janus-gateway)二次开发而来，十分感谢他们的奉献！
