last pid: 11303;  load avg: 116.0,  43.0,  29.9;  up 546+05:20:42                                                                                                                                    14:31:34

6599 processes: 6586 sleeping, 2 zombie, 2 stopped, 9 on cpu

CPU states: 77.5% idle,  3.0% user, 19.4% kernel,  0.0% iowait,  0.0% swap

Kernel: 169113 ctxsw, 114467 trap, 123093 intr, 417225 syscall, 844 fork, 85592 flt

Memory: 254G phys mem, 144G free mem, 96G total swap, 96G free swap

  

   PID USERNAME NLWP PRI NICE  SIZE   RES STATE    TIME    CPU COMMAND

 24565 infra       1  30    0 2688K 2304K cpu/50   1:26  0.88% find

 19684 infra       1   0   10 2304K 1856K cpu/**   0:12  0.86% find

 17252 infra       1   0   10 2304K 1864K cpu/**   0:14  0.85% find

 16193 infra       1  60   10 2320K 1944K cpu/**   0:15  0.83% find

  8946 root        1  53    0   13M   12M cpu/**   0:00  0.24% top

 24803 infra       1   3   10  111M  104M cpu/35  11:39  0.19% dcp_PrcOnlineSe

 27801 infra       1   0   10   11M 8448K sleep    0:00  0.14% mtbi_file_copy.

 12021 root      139  59    0  291M   68M sleep  101.6H  0.09% nscd

 11257 infra       1   9   10 2480K 2136K cpu/14   0:00  0.06% ps

 11341 root        1  40    0 2064K 1624K cpu/36   0:00  0.06% grep

  4634 infra       1  21   10   38M   34M sleep   21:19  0.05% dcp_EMP900

  2171 root       28  59    0  233M  207M sleep   90.8H  0.05% v3netd

 23597 infra       1  16   10  128M  124M sleep    5:27  0.04% dcp_ProcessingM

 28818 infra      45  19   10 1092M  402M sleep   13:50  0.04% java

 26191 infra       1  14   10   31M   27M sleep    3:14  0.04% dcp_MRRTHIS

 25682 infra       1  29   10   30M   27M sleep    3:30  0.04% dcp_EQPSTATUS

  5044 infra       1  19   10   35M   30M sleep    3:27  0.04% dcp_SPLIT128

 22674 infra       1  29   10   31M   25M sleep   94.7H  0.04% dcp_SBLTRIGGER

 23832 infra       1  24   10  111M  108M sleep    5:53  0.04% dcp_PrcAdd

  1012 infra       1  29   10   35M   30M sleep    2:17  0.04% dcp_EDSSUM900

 24439 infra       1  24   10   55M   51M sleep    3:27  0.03% dcp_PrcRH_MERGE

 12200 infra       1  29   10   35M   30M sleep    2:49  0.03% dcp_AutoSummary

 24124 infra       1  29   10   35M   31M sleep    3:05  0.03% dcp_PrcCopyData

 25228 infra       1  19   10   80M   76M sleep    3:44  0.03% dcp_PrcFinalSen

   276 infra       1  19   10   35M   30M sleep    2:32  0.03% dcp_EDSSUM128

  3375 infra       1  29   10   36M   33M sleep    2:32  0.03% dcp_EMP_new

  8670 infra      73  29   10  103M   72M sleep  565:29  0.02% java

 25176 root        1  51    0   11M   10M sleep  446:16  0.02% csh

     1 root        1  59    0 3032K 2024K sleep  132.8H  0.01% init

 25836 webadmin  204  59    0 1353M 1168M sleep  132.8H  0.01% java

  

root@PTC1-PGM-05 # top

root@PTC1-PGM-05 # ps -ef | grep defunct

    root 12447 12376   0 14:30:58 pts/14      0:00 grep defunct

     eds 13166     1   0        - ?           0:00 <defunct>

     eds  4221     1   0        - ?           0:00 <defunct>

root@PTC1-PGM-05 #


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

260819 15:18
root@PTC1-PGM-05 # netstat -an -f inet -P tcp | grep '\.21 ' | awk '{print $NF}' | sort | uniq -c
  10 CLOSE_WAIT
  14 ESTABLISHED
   1 LISTEN
  30 TIME_WAIT
root@PTC1-PGM-05 # netstat -an -f inet -P tcp | grep '\.21 ' | awk '{print $2}' | awk -F'.' '{print $1"."$2"."$3"."$4}' | sort | uniq -c | sort -nr | head -10
  16 210.94.41.89
   9 192.168.20.119
   8 192.168.221.189
   5 192.168.20.87
   2 203.241.151.21
   2 10.78.140.29
   2 10.78.140.16
   1 192.168.221.44
   1 192.168.221.22
   1 192.168.221.178
root@PTC1-PGM-05 #
root@PTC1-PGM-05 # ps -ef | grep vsftpd
   infra  4143  4116   0 15:17:45 ?           0:00 /usr/local/sbin/vsftpd
   infra 23889 23845   0 15:19:05 ?           0:00 /usr/local/sbin/vsftpd
    root 23845 18435   0 15:19:05 ?           0:00 /usr/local/sbin/vsftpd
    root 23954 18435   0 15:19:05 ?           0:00 /usr/local/sbin/vsftpd
   infra  1264  1230   0 15:15:14 ?           0:00 /usr/local/sbin/vsftpd
    root 18435     1   0 14:44:46 ?           0:17 /usr/local/sbin/vsftpd
     eds 23979 23954   0 15:19:05 ?           0:00 /usr/local/sbin/vsftpd
    root 23931 18435   0 15:19:05 ?           0:00 /usr/local/sbin/vsftpd
    root 23973  2207   0 15:19:05 pts/6       0:00 grep vsftpd
    root  1230 18435   0 15:15:13 ?           0:00 /usr/local/sbin/vsftpd
    root  4116 18435   0 15:17:45 ?           0:00 /usr/local/sbin/vsftpd
root@PTC1-PGM-05 #

