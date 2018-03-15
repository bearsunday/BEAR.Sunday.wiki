AkiMac:BEAR.Skeleton akihito$ composer dump

Requests per second:    349.08 [#/sec] (mean)
Requests per second:    354.49 [#/sec] (mean)

AkiMac:BEAR.Skeleton akihito$ composer dump -o

Requests per second:    331.51 [#/sec] (mean)
Requests per second:    336.60 [#/sec] (mean)

AkiMac:BEAR.Skeleton akihito$ composer dump -o --apcu

Requests per second:    335.80 [#/sec] (mean)
Requests per second:    339.86 [#/sec] (mean)

AkiMac:BEAR.Skeleton akihito$ composer dump -a

Requests per second:    341.51 [#/sec] (mean)
Requests per second:    342.86 [#/sec] (mean)

2017 iMac(3.8 GHz i5)付属のapacheでab -n 10 -t 10で測定