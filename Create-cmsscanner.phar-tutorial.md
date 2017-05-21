## Create cmsscanner.phar tutorial

1. Get a copy of the cmsscanner repo

```bash
$ cd /tmp
$ git clone --depth 1 https://github.com/CMS-Garden/cmsscanner 
```

2. Download and setup box.phar

```bash
$ curl -LSs https://box-project.github.io/box2/installer.php | php
$ chmod +x box.phar 
$ sudo mv box.phar /usr/local/bin/box
$ export PATH="$PATH"
```

3. Change the php.ini

Open the php.ini file and set the parameter `phar.readonly = Off`.

4. Create cmsscanner.phar erstellen and make it globally available

```bash
$ cd /tmp/cmsscanner
$ box build
$ chmod +x cmsscanner.phar
$ sudo mv cmsscanner.phar /usr/local/bin/cmsscanner
$ export PATH="$PATH"
```