
root@PTC1-PGM-05 # netstat -an -f inet -P tcp | grep '\.21 ' | awk '{print $NF}' | sort | uniq -c
  93 CLOSE_WAIT
 208 ESTABLISHED
   1 LISTEN
  10 TIME_WAIT
root@PTC1-PGM-05 # netstat -an -f inet -P tcp | grep '\.21 ' | awk '{print $2}' | awk -F'.' '{print $1"."$2"."$3"."$4}' | sort | uniq -c | sort -nr | head -10
  12 192.168.105.39
   8 192.168.221.189
   5 210.94.41.89
   5 192.168.105.5
   2 192.168.221.22
   2 192.168.221.2
   2 192.168.221.170
   2 192.168.221.163
   2 192.168.221.122
   2 192.168.221.1
root@PTC1-PGM-05 #
root@PTC1-PGM-05 # ps -ef | grep vsftpd | wc -l
     624
root@PTC1-PGM-05 # netstat -an -f inet -P tcp | grep '\.21 ' | awk '{print $NF}' | sort | uniq -c
  92 CLOSE_WAIT
 166 ESTABLISHED
   1 LISTEN
  18 TIME_WAIT
root@PTC1-PGM-05 # netstat -an -f inet -P tcp | grep '\.21 ' | awk '{print $2}' | awk -F'.' '{print $1"."$2"."$3"."$4}' | sort | uniq -c | sort -nr | head -10
  17 192.168.105.39
  10 192.168.221.2
  10 192.168.221.163
  10 192.168.221.141
  10 192.168.105.5
  10 10.78.140.16
  10 10.78.140.107
   9 192.168.221.170
   9 10.78.140.89
   8 192.168.221.71
root@PTC1-PGM-05 #
