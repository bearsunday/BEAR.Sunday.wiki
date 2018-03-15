```
$ composer dump

Requests per second:    449.94 [#/sec] (mean)
Requests per second:    453.24 [#/sec] (mean)
Requests per second:    445.73 [#/sec] (mean)

$ composer dump -o --apcu

Requests per second:    450.93 [#/sec] (mean)
Requests per second:    440.79 [#/sec] (mean)
Requests per second:    449.79 [#/sec] (mean)

```

2017 iMac(3.8 GHz i5)付属のapacheでab -n 10 -t 10で測定