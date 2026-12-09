# 使用坤面板安装 V2Board

本教程适用于本项目的 `fix` 分支，以 Linux、原生 Nginx、PHP 8.5、MySQL 和 Redis 为例。V2Board 需要 64 位 PHP 8.4.1 或更新的兼容 8.x 版本。把命令中的 `api.example.com` 和站点目录换成你自己的值。

## 1. 安装软件并设置 PHP CLI

还没安装坤面板时，在 root SSH 终端执行下面两条命令。

```sh
curl -fsSL https://raw.githubusercontent.com/uyo8os/kunpanel/main/scripts/install.sh -o kp-install.sh &&
bash kp-install.sh
```

登录坤面板，在「应用商店」安装并启动原生 Nginx、PHP 8.5、MySQL 和 Redis。记下 Redis 的端口和访问密码。在「PHP 8.5 → 管理 → 扩展」安装 `redis`。

打开「网站 → PHP CLI」，选择 PHP 8.5。在终端检查版本和扩展。

```sh
php -v
php -m | grep -iE '^(redis|fileinfo|bcmath|pcntl|posix|gd|zip|pdo_mysql|openssl|curl|mbstring|dom|xml)$'
```

新版本原生 PHP 编译时会启用 `pcntl`。如果旧版 PHP 缺少该扩展，更新坤面板后升级对应 PHP 版本，再执行 `php --ri pcntl` 检查。

在「PHP 8.5 → 管理 → 禁用函数」检查 `putenv`、`proc_open`、`proc_get_status`、`proc_close`、`proc_terminate`、`pcntl_alarm`、`pcntl_signal`、`pcntl_async_signals` 和 `posix_kill`。若它们出现在禁用列表中，移除对应项并重启 PHP。

## 2. 创建网站

1. 在「网站 → 创建网站」选择「PHP 站点」，填写域名，PHP 版本选原生 PHP 8.5。
2. 勾选「同时创建数据库」，选择 MySQL，创建一个空库。记下数据库名、应用用户名、密码和端口。也可以先建站，再到「数据库」添加空库和应用账号。
3. 记下站点目录。安装期间可先关闭这个新网站的状态开关，设置好 `public` 运行目录后再开启。

## 3. 下载并安装 V2Board

打开「网站 → 设置 → 网站目录 → 站点终端」。终端会进入站点目录并使用该站点的 PHP，默认运行账号是 `kunpanel-www`，实际账号可在「网站目录」查看。

如果是全新站点，先清理面板生成的默认首页。已有项目跳到第 7 节更新。

```sh
cd /opt/kunpanel/data/websites/roots/api.example.com || exit 1
rm -f index.html index.php
git clone -b fix https://github.com/uyo8os/v2board.git .
cp .env.example .env
chmod 600 .env
```

编辑 `.env`，填入实际网站域名和 Redis 连接信息。

```dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL=https://api.example.com

REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD="替换成实际密码"
CACHE_DRIVER=redis
SESSION_DRIVER=redis
QUEUE_CONNECTION=redis
```

在同一个站点终端运行安装脚本。

```sh
sh init.sh
```

数据库地址填写 `127.0.0.1`，端口填写 MySQL 的实际端口。数据库名、用户名及密码使用建库时保存的资料。按提示输入管理员邮箱，安装完成后记录管理员密码和后台地址。如果 Composer 审计报告漏洞并中止安装，请更新相关依赖，使用通过审计的 `composer.lock` 再安装。

## 4. 设置运行目录、伪静态和 HTTPS

在「网站设置 → 网站目录」把运行目录填为 `public`，确认实际运行路径以 `/public` 结尾。在「默认文档」确认 `index.php` 在第一位。

在「伪静态」粘贴并保存以下规则。

```nginx
location /downloads {
}

location / {
    try_files $uri $uri/ /index.php$is_args$query_string;
}

location ~* \.(js|css)$ {
    expires 1h;
    access_log off;
    error_log /dev/null;
}
```

在网站列表打开状态开关，在「HTTPS」签发或上传证书。使用 HTTP 验证签发证书时，域名需已解析到服务器，且公网可访问 80 端口。

## 5. 添加计划任务

在「计划任务 → 创建任务」选择「Shell 脚本」，设为每 1 分钟运行，填入以下内容。若站点使用其他 PHP 运行用户，将 `kunpanel-www` 改成「网站目录」显示的账号。

```sh
cd /opt/kunpanel/data/websites/roots/api.example.com || exit 1
runuser -u kunpanel-www -- php artisan schedule:run
```

保存后手动执行一次，检查任务日志。

## 6. 启动 Horizon

在「网站设置 → 队列守护 → 添加队列」，名称填 `v2board`，启动命令填 `php artisan horizon`，进程数量填 `1`。运行用户和运行目录使用站点自身设置。勾选「退出后自动重启」「开机自启」「保存后启动」，保存后确认进程正在运行。

## 7. 后续更新

先备份数据库、`.env`、`config/v2board.php` 和自定义主题。打开站点终端后执行更新。

```sh
sh update.sh
```

更新后在应用商店重启 PHP，并确认 Horizon 已恢复运行。启用了 Webman 时也重启它。见 [V2Board 更新教程](update.md)。

## 常见问题

### 500 错误或目录不可写

检查 Redis 服务、PHP 扩展和 `.env` 里的数据库与 Redis 连接。修改 `REDIS_PASSWORD` 后在站点终端执行 `php artisan config:cache`，再重启 Horizon 和已启用的 Webman。错误详情可在「网站日志」、PHP 错误日志和 `storage/logs` 查看，应用日志可能按日期生成。

如果提示目录不可写，在面板左侧「终端」或 root SSH 里执行。下面的 `chown` 使用新装原生 PHP 的默认用户和组，旧站请以实际运行账号为准。

```sh
cd /opt/kunpanel/data/websites/roots/api.example.com || exit 1
chown -R kunpanel-www:kunpanel-www storage bootstrap/cache config public/theme
```

如果 Webman 需要在站点根目录写入 PID 或日志文件，在同一目录执行。

```sh
chgrp kunpanel-www .
chmod g+w .
```

要重设整个站点的属主和权限，可以直接指定站点路径。

```sh
chown -R kunpanel-www:kunpanel-www /opt/kunpanel/data/websites/roots/api.example.com
chmod -R 755 /opt/kunpanel/data/websites/roots/api.example.com
```

如果确实要把整站权限设为 `777`，可单独执行下面这条命令。`777` 会让服务器上的其他用户也可写入整个站点。若只需调整 `storage`，把命令路径改到 `storage` 目录即可。

```sh
chmod -R 777 /opt/kunpanel/data/websites/roots/api.example.com
```

常用检查命令如下。

```sh
ls -lt storage/logs
php -m | grep -iE 'redis|fileinfo|pcntl'
```

### 页面空白

先看 PHP 和 Nginx 错误日志。如果与配置或视图缓存有关，在站点终端执行。

```sh
php artisan config:clear
php artisan view:clear
php artisan config:cache
```

使用独立缓存库的站点也可执行 `php artisan cache:clear`。需要重建 Composer 自动加载文件时执行 `composer dump-autoload`。如果安装脚本下载的是站点目录里的 `composer.phar`，使用 `php composer.phar dump-autoload`。最后重启 PHP、Horizon 和已启用的 Webman。

### 队列不消费

在「网站设置 → 队列守护」检查 `v2board` 是否在运行，并查看日志。需要让 Horizon 重新加载代码时，在站点终端执行。

```sh
php artisan horizon:terminate
```

完成后确认守护进程已自动启动，或在面板手动启动。

### 更新代码后功能异常

在「应用商店 → 已安装」重启网站绑定的 PHP 版本，并重启 Horizon 及已启用的 Webman。重启 PHP-FPM 会刷新它的 OPcache。CLI 的 `opcache_reset()` 作用于命令行进程。

### PHP 版本不对

在「网站设置」和「网站 → PHP CLI」分别选好对应的 PHP 版本，用 `php -v` 确认 CLI。计划任务仍用旧版本时，把命令里的 `php` 换成对应的完整路径，例如 `/opt/kunpanel/data/native/php/8.5/current/bin/php`。

### 邮件发送失败

先核对 V2Board 后台的邮件配置和邮件记录，并检查 Horizon 的 `send_email` 队列。要测试 Laravel 当前的邮件配置，在站点终端执行 `php artisan tinker`，再输入以下代码，收件地址换成你自己的邮箱。

```php
Mail::raw('test', function ($msg) {
    $msg->to('test@example.com')->subject('Test');
});
```

## 可选：使用 Webman

在「网站设置 → 队列守护」添加一个名为 `v2board-webman` 的进程，数量为 `1`，使用以下启动命令。

```sh
php -c cli-php.ini -d display_errors=0 -d display_startup_errors=0 webman.php start
```

确认 Webman 已监听 `127.0.0.1:6600` 后，将「伪静态」替换为下面的配置。Horizon 仍需运行。

```nginx
location /downloads {
}

location ~ (/config/|/manage/|/webhook|/payment|/order|/theme/) {
    try_files $uri $uri/ /index.php$is_args$query_string;
}

location ~* \.(js|css)$ {
    expires 1h;
    access_log off;
    error_log /dev/null;
}

location / {
    try_files $uri $uri/ @v2board_webman;
}

location @v2board_webman {
    proxy_set_header Host $http_host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_pass http://127.0.0.1:6600;
}
```
