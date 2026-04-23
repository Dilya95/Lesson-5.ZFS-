# Домашнее задание 5: стенд ZFS

## Описание домашнего задания  
1. Определить алгоритм с наилучшим сжатием: <br>
   - определить какие алгоритмы сжатия поддерживает zfs (gzip, zle, lzjb, lz4);
   - ооздать 4 файловых системы на каждой применить свой алгоритм сжатия;
   - для сжатия использовать либо текстовый файл, либо группу файлов.
2. Определить настройки пула.<br>
С помощью команды zfs import собрать pool ZFS.<br>
Командами zfs определить настройки:<br>
    - размер хранилища;
    - тип pool;
    - значение recordsize;
    - какое сжатие используется;
    - какая контрольная сумма используется.
3. Работа со снапшотами:<br>
    - скопировать файл из удаленной директории;
    - восстановить файл локально. zfs receive;
    - найти зашифрованное сообщение в файле secret_message.



## Выполнение

### 1. Определяем алгоритм с наилучшим сжатием.
```
root@otus-homework:~# lsblk
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda      8:0    0   16G  0 disk 
├─sda1   8:1    0    1M  0 part 
├─sda2   8:2    0  100M  0 part /boot/efi
└─sda3   8:3    0 15.9G  0 part /
sdb      8:16   0   20G  0 disk 
sdc      8:32   0   20G  0 disk 
sdd      8:48   0   20G  0 disk 
sde      8:64   0   20G  0 disk 
sdf      8:80   0   20G  0 disk 
sdg      8:96   0   20G  0 disk 
sdh      8:112  0   20G  0 disk 
sdi      8:128  0   20G  0 disk 


root@otus-homework:~# apt install -y zfsutils-linux 


root@otus-homework:~# zpool create otus1 mirror /dev/sdb /dev/sdc
root@otus-homework:~# zpool create otus2 mirror /dev/sdd /dev/sde
root@otus-homework:~# zpool create otus3 mirror /dev/sdf /dev/sdg
root@otus-homework:~# zpool create otus4 mirror /dev/sdh /dev/sdi


root@otus-homework:~# zpool list
NAME    SIZE  ALLOC   FREE  CKPOINT  EXPANDSZ   FRAG    CAP  DEDUP    HEALTH  ALTROOT
otus1  19.5G   122K  19.5G        -         -     0%     0%  1.00x    ONLINE  -
otus2  19.5G   114K  19.5G        -         -     0%     0%  1.00x    ONLINE  -
otus3  19.5G   111K  19.5G        -         -     0%     0%  1.00x    ONLINE  -
otus4  19.5G   170K  19.5G        -         -     0%     0%  1.00x    ONLINE  -


root@otus-homework:~# zfs set compression=lzjb otus1
root@otus-homework:~# zfs set compression=lz4 otus2
root@otus-homework:~# zfs set compression=gzip-9 otus3
root@otus-homework:~# zfs set compression=zle otus4


root@otus-homework:~# zfs get all | grep compression
otus1  compression           lzjb                   local
otus2  compression           lz4                    local
otus3  compression           gzip-9                 local
otus4  compression           zle                    local


root@otus-homework:~# for i in {1..4}; do wget -P /otus$i https://gutenberg.org/cache/epub/2600/pg2600.converter.log; done
--2026-04-23 08:08:45--  https://gutenberg.org/cache/epub/2600/pg2600.converter.log
Resolving gutenberg.org (gutenberg.org)... 2610:28:3090:3000:0:bad:cafe:47, 152.19.134.47
Connecting to gutenberg.org (gutenberg.org)|2610:28:3090:3000:0:bad:cafe:47|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 41227642 (39M) [text/plain]
Saving to: ‘/otus1/pg2600.converter.log’

pg2600.converter.log      100%[==================================>]  39.32M  16.0MB/s    in 2.5s    

2026-04-23 08:08:48 (16.0 MB/s) - ‘/otus1/pg2600.converter.log’ saved [41227642/41227642]

--2026-04-23 08:08:48--  https://gutenberg.org/cache/epub/2600/pg2600.converter.log
Resolving gutenberg.org (gutenberg.org)... 2610:28:3090:3000:0:bad:cafe:47, 152.19.134.47
Connecting to gutenberg.org (gutenberg.org)|2610:28:3090:3000:0:bad:cafe:47|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 41227642 (39M) [text/plain]
Saving to: ‘/otus2/pg2600.converter.log’

pg2600.converter.log      100%[==================================>]  39.32M  11.2MB/s    in 3.5s    

2026-04-23 08:08:52 (11.2 MB/s) - ‘/otus2/pg2600.converter.log’ saved [41227642/41227642]

--2026-04-23 08:08:52--  https://gutenberg.org/cache/epub/2600/pg2600.converter.log
Resolving gutenberg.org (gutenberg.org)... 2610:28:3090:3000:0:bad:cafe:47, 152.19.134.47
Connecting to gutenberg.org (gutenberg.org)|2610:28:3090:3000:0:bad:cafe:47|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 41227642 (39M) [text/plain]
Saving to: ‘/otus3/pg2600.converter.log’

pg2600.converter.log      100%[==================================>]  39.32M  10.7MB/s    in 3.7s    

2026-04-23 08:08:56 (10.7 MB/s) - ‘/otus3/pg2600.converter.log’ saved [41227642/41227642]

--2026-04-23 08:08:56--  https://gutenberg.org/cache/epub/2600/pg2600.converter.log
Resolving gutenberg.org (gutenberg.org)... 2610:28:3090:3000:0:bad:cafe:47, 152.19.134.47
Connecting to gutenberg.org (gutenberg.org)|2610:28:3090:3000:0:bad:cafe:47|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 41227642 (39M) [text/plain]
Saving to: ‘/otus4/pg2600.converter.log’

pg2600.converter.log      100%[==================================>]  39.32M  10.9MB/s    in 3.6s    

2026-04-23 08:09:01 (10.9 MB/s) - ‘/otus4/pg2600.converter.log’ saved [41227642/41227642]


root@otus-homework:~# ls -l /otus*
/otus1:
total 22123
-rw-r--r-- 1 root root 41227642 Apr  2 07:31 pg2600.converter.log

/otus2:
total 18019
-rw-r--r-- 1 root root 41227642 Apr  2 07:31 pg2600.converter.log

/otus3:
total 10972
-rw-r--r-- 1 root root 41227642 Apr  2 07:31 pg2600.converter.log

/otus4:
total 40290
-rw-r--r-- 1 root root 41227642 Apr  2 07:31 pg2600.converter.log


root@otus-homework:~# zfs list
NAME    USED  AVAIL  REFER  MOUNTPOINT
otus1  21.8M  18.9G  21.6M  /otus1
otus2  17.7M  18.9G  17.6M  /otus2
otus3  10.9M  18.9G  10.7M  /otus3
otus4  39.5M  18.9G  39.4M  /otus4


root@otus-homework:~# zfs get all | grep compression | grep -v ref
otus1  compression           lzjb                   local
otus2  compression           lz4                    local
otus3  compression           gzip-9                 local
otus4  compression           zle                    local

```
Определили, что алгоритм gzip-9 самый эффективный по сжатию.


### 2. Определяем настройки пула.
```
root@otus-homework:/home# wget -O archive.tar.gz --no-check-certificate 'https://drive.usercontent.google.com/download?id=1MvrcEp-WgAQe57aDEzxSRalPAwbNN1Bb&export=download'
--2026-04-23 08:12:29--  https://drive.usercontent.google.com/download?id=1MvrcEp-WgAQe57aDEzxSRalPAwbNN1Bb&export=download
Resolving drive.usercontent.google.com (drive.usercontent.google.com)... 2a00:1450:4010:c08::84, 64.233.164.132
Connecting to drive.usercontent.google.com (drive.usercontent.google.com)|2a00:1450:4010:c08::84|:443... connected.
HTTP request sent, awaiting response... 200 OK
Length: 7275140 (6.9M) [application/octet-stream]
Saving to: ‘archive.tar.gz’

archive.tar.gz            100%[==================================>]   6.94M  16.3MB/s    in 0.4s    

2026-04-23 08:12:36 (16.3 MB/s) - ‘archive.tar.gz’ saved [7275140/7275140]


root@otus-homework:/home# ls -la
total 7112
drwxr-xr-x  2 root root      28 Apr 23 08:12 .
drwxr-xr-x 26 root root    4096 Apr 23 08:04 ..
-rw-r--r--  1 root root 7275140 Dec  6  2023 archive.tar.gz


root@otus-homework:/home# tar -xzvf archive.tar.gz
zpoolexport/
zpoolexport/filea
zpoolexport/fileb


root@otus-homework:/home# zpool import -d zpoolexport/
   pool: otus
     id: 6554193320433390805
  state: ONLINE
status: Some supported features are not enabled on the pool.
	(Note that they may be intentionally disabled if the
	'compatibility' property is set.)
 action: The pool can be imported using its name or numeric identifier, though
	some features will not be available without an explicit 'zpool upgrade'.
 config:

	otus                         ONLINE
	  mirror-0                   ONLINE
	    /home/zpoolexport/filea  ONLINE
	    /home/zpoolexport/fileb  ONLINE


root@otus-homework:/home# zpool import -d zpoolexport/ otus


root@otus-homework:/home# zpool status
  pool: otus
 state: ONLINE
status: Some supported and requested features are not enabled on the pool.
	The pool can still be used, but some features are unavailable.
action: Enable all features using 'zpool upgrade'. Once this is done,
	the pool may no longer be accessible by software that does not support
	the features. See zpool-features(7) for details.
config:

	NAME                         STATE     READ WRITE CKSUM
	otus                         ONLINE       0     0     0
	  mirror-0                   ONLINE       0     0     0
	    /home/zpoolexport/filea  ONLINE       0     0     0
	    /home/zpoolexport/fileb  ONLINE       0     0     0

errors: No known data errors


root@otus-homework:/home# zpool get all otus
NAME  PROPERTY                       VALUE                          SOURCE
otus  size                           480M                           -
otus  capacity                       0%                             -
otus  altroot                        -                              default
otus  health                         ONLINE                         -
otus  guid                           6554193320433390805            -
otus  version                        -                              default
otus  bootfs                         -                              default
otus  delegation                     on                             default
otus  autoreplace                    off                            default
otus  cachefile                      -                              default
otus  failmode                       wait                           default
otus  listsnapshots                  off                            default
otus  autoexpand                     off                            default
otus  dedupratio                     1.00x                          -
otus  free                           478M                           -
otus  allocated                      2.09M                          -
otus  readonly                       off                            -
otus  ashift                         0                              default
otus  comment                        -                              default
otus  expandsize                     -                              -
otus  freeing                        0                              -
otus  fragmentation                  0%                             -
otus  leaked                         0                              -
otus  multihost                      off                            default
otus  checkpoint                     -                              -
otus  load_guid                      16758692997975375996           -
otus  autotrim                       off                            default
otus  compatibility                  off                            default
otus  bcloneused                     0                              -
otus  bclonesaved                    0                              -
otus  bcloneratio                    1.00x                          -
otus  feature@async_destroy          enabled                        local
otus  feature@empty_bpobj            active                         local
otus  feature@lz4_compress           active                         local
otus  feature@multi_vdev_crash_dump  enabled                        local
otus  feature@spacemap_histogram     active                         local
otus  feature@enabled_txg            active                         local
otus  feature@hole_birth             active                         local
otus  feature@extensible_dataset     active                         local
otus  feature@embedded_data          active                         local
otus  feature@bookmarks              enabled                        local
otus  feature@filesystem_limits      enabled                        local
otus  feature@large_blocks           enabled                        local
otus  feature@large_dnode            enabled                        local
otus  feature@sha512                 enabled                        local
otus  feature@skein                  enabled                        local
otus  feature@edonr                  enabled                        local
otus  feature@userobj_accounting     active                         local
otus  feature@encryption             enabled                        local
otus  feature@project_quota          active                         local
otus  feature@device_removal         enabled                        local
otus  feature@obsolete_counts        enabled                        local
otus  feature@zpool_checkpoint       enabled                        local
otus  feature@spacemap_v2            active                         local
otus  feature@allocation_classes     enabled                        local
otus  feature@resilver_defer         enabled                        local
otus  feature@bookmark_v2            enabled                        local
otus  feature@redaction_bookmarks    disabled                       local
otus  feature@redacted_datasets      disabled                       local
otus  feature@bookmark_written       disabled                       local
otus  feature@log_spacemap           disabled                       local
otus  feature@livelist               disabled                       local
otus  feature@device_rebuild         disabled                       local
otus  feature@zstd_compress          disabled                       local
otus  feature@draid                  disabled                       local
otus  feature@zilsaxattr             disabled                       local
otus  feature@head_errlog            disabled                       local
otus  feature@blake3                 disabled                       local
otus  feature@block_cloning          disabled                       local
otus  feature@vdev_zaps_v2           disabled                       local
root@otus-homework:/home# 


root@otus-homework:/home# zfs get all otus
NAME  PROPERTY              VALUE                  SOURCE
otus  type                  filesystem             -
otus  creation              Fri May 15  4:00 2020  -
otus  used                  2.04M                  -
otus  available             350M                   -
otus  referenced            24K                    -
otus  compressratio         1.00x                  -
otus  mounted               yes                    -
otus  quota                 none                   default
otus  reservation           none                   default
otus  recordsize            128K                   local
otus  mountpoint            /otus                  default
otus  sharenfs              off                    default
otus  checksum              sha256                 local
otus  compression           zle                    local
otus  atime                 on                     default
otus  devices               on                     default
otus  exec                  on                     default
otus  setuid                on                     default
otus  readonly              off                    default
otus  zoned                 off                    default
otus  snapdir               hidden                 default
otus  aclmode               discard                default
otus  aclinherit            restricted             default
otus  createtxg             1                      -
otus  canmount              on                     default
otus  xattr                 on                     default
otus  copies                1                      default
otus  version               5                      -
otus  utf8only              off                    -
otus  normalization         none                   -
otus  casesensitivity       sensitive              -
otus  vscan                 off                    default
otus  nbmand                off                    default
otus  sharesmb              off                    default
otus  refquota              none                   default
otus  refreservation        none                   default
otus  guid                  14592242904030363272   -
otus  primarycache          all                    default
otus  secondarycache        all                    default
otus  usedbysnapshots       0B                     -
otus  usedbydataset         24K                    -
otus  usedbychildren        2.01M                  -
otus  usedbyrefreservation  0B                     -
otus  logbias               latency                default
otus  objsetid              54                     -
otus  dedup                 off                    default
otus  mlslabel              none                   default
otus  sync                  standard               default
otus  dnodesize             legacy                 default
otus  refcompressratio      1.00x                  -
otus  written               24K                    -
otus  logicalused           1020K                  -
otus  logicalreferenced     12K                    -
otus  volmode               default                default
otus  filesystem_limit      none                   default
otus  snapshot_limit        none                   default
otus  filesystem_count      none                   default
otus  snapshot_count        none                   default
otus  snapdev               hidden                 default
otus  acltype               off                    default
otus  context               none                   default
otus  fscontext             none                   default
otus  defcontext            none                   default
otus  rootcontext           none                   default
otus  relatime              on                     default
otus  redundant_metadata    all                    default
otus  overlay               on                     default
otus  encryption            off                    default
otus  keylocation           none                   default
otus  keyformat             none                   default
otus  pbkdf2iters           0                      default
otus  special_small_blocks  0                      default


root@otus-homework:/home# zfs get available otus
NAME  PROPERTY   VALUE  SOURCE
otus  available  350M   -


root@otus-homework:/home# zfs get readonly otus
NAME  PROPERTY  VALUE   SOURCE
otus  readonly  off     default


root@otus-homework:/home# zfs get recordsize otus
NAME  PROPERTY    VALUE    SOURCE
otus  recordsize  128K     local


root@otus-homework:/home# zfs get compression otus
NAME  PROPERTY     VALUE           SOURCE
otus  compression  zle             local


root@otus-homework:/home# zfs get checksum otus
NAME  PROPERTY  VALUE      SOURCE
otus  checksum  sha256     local

```


### 3. Работа со снапшотом, поиск сообщения от преподавателя.
```
root@otus-homework:/home# wget -O otus_task2.file --no-check-certificate https://drive.usercontent.google.com/download?id=1wgxjih8YZ-cqLqaZVa0lA3h3Y029c3oI&export=download
[1] 3472
Redirecting output to ‘wget-log’.
[1]+  Done                    wget -O otus_task2.file --no-check-certificate https://drive.usercontent.google.com/download?id=1wgxjih8YZ-cqLqaZVa0lA3h3Y029c3oI


root@otus-homework:/home# ls -la
total 12424
drwxr-xr-x  3 root root      86 Apr 23 08:26 .
drwxr-xr-x 27 root root    4096 Apr 23 08:16 ..
-rw-r--r--  1 root root 7275140 Dec  6  2023 archive.tar.gz
-rw-r--r--  1 root root 5432736 Dec  6  2023 otus_task2.file
-rw-r--r--  1 root root     853 Apr 23 08:26 wget-log
drwxr-xr-x  2 root root      32 May 15  2020 zpoolexport


root@otus-homework:/home# zfs receive otus/test@today < otus_task2.file


root@otus-homework:/home# find /otus/test -name "secret_message" 
/otus/test/task1/file_mess/secret_message


root@otus-homework:/home# cat /otus/test/task1/file_mess/secret_message
https://otus.ru/lessons/linux-hl/
```
