```bash
date
Sun Jan 18 02:46:13 PM EST 2026

date +%s
1768765583

datefmt='%Y/%m/%d %H:%M:%S'
echo $datefmt 
%Y/%m/%d %H:%M:%S

date +"$datefmt"
2026/01/18 14:47:40

printf 'the date is %s\n' "$(date +"$datefmt")"
the date is 2026/01/18 14:51:47

printf 'the date is %(%Y/%m/%d %H:%M:%S)T\n'
the date is 2026/01/18 14:52:28
```