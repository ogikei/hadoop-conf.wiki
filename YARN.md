## Container

YARN Resouce Managerは、ロジカルキューを通してアプリケーションにリソースを振り当てる。
そのロジカルキューはメモリ、CPU、ディスクといったリソースを含んでいる。
デフォルトでは、RMはApplication Masterコンテナのリソース要求に対して、8192MB（"`yarn.scheduler.maximum-allocation-mb`"にて設定）まで割り当てる。デフォルトの最小メモリ割り当て単位は1024MBである（"`yarn.scheduler.minimum-allocation-mb`"にて設定）。AMはRMから、"`yarn.scheduler.minimum-allocation-mb`"に設定したサイズ単位でのみリソース要求を行うことができて、"`yarn.scheduler.maximum-allocation-mb`"に設定したサイズを超えてリソース要求は行わない。AM は、"`mapreduce.map.memory.mb`"と"`mapreduce.reduce.memory.mb`"の値を、"`yarn.scheduler.minimum-allocation-mb`"に設定した値で割り切れるよう丸める役割がある。
以下の例では、RMは8192MBを超えたり、1024MBで割り切れない値のリソース要求は拒否する。

### yarn.scheduler.maximum-allocation-mb



### yarn.scheduler.minimum-allocation-mb
