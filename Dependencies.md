You should have the following stuff installed on your server(s):

- LAMP or LEMP stack.
- VirtualHost setup is recommended if you have Apache.
- php-gd graphic library.

My framework supports some Netease Music and Bilibili badges. If you want to use them:

- [This PHP API](https://github.com/yeyuxingchen/music163API) library of Netease Music is recommended; just extract that zip archive and put everything inside your webroot.
- My document [here](https://lingduo.net.cn/bilibili-institute/api) explains how to call Bilibili APIs (in Chinese).

If you want Zhihu support, try [this](https://github.com/yfgeek/ZhihuAPI) easy-to-use PHP API. Again, just extract and move everything to your webroot.

Configure your servers so that all your APIs function properly.