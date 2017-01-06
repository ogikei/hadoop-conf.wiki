## Container

### 概要

YARN Resouce Managerは、ロジカルキューを通してアプリケーションにリソースを振り当てる。
そのロジカルキューはメモリ、CPU、ディスクといったリソースを含んでいる。
デフォルトでは、RMはApplication Masterコンテナのリソース要求に対して、8192MB（"`yarn.scheduler.maximum-allocation-mb`"にて設定）まで割り当てる。デフォルトの最小メモリ割り当て単位は1024MBである（"`yarn.scheduler.minimum-allocation-mb`"にて設定）。AMはRMから、"`yarn.scheduler.minimum-allocation-mb`"に設定したサイズ単位でのみリソース要求を行うことができて、"`yarn.scheduler.maximum-allocation-mb`"に設定したサイズを超えてリソース要求は行わない。AMは、"`mapreduce.map.memory.mb`"と"`mapreduce.reduce.memory.mb`"の値を、"`yarn.scheduler.minimum-allocation-mb`"に設定した値で割り切れるよう丸める役割がある。
以下の例では、RMは8192MBを超えたり、1024MBで割り切れない値のリソース要求は拒否する。

### MapReduce

mapコンテナへのメモリ割り当て("`mapreduce.map.memory.mb`")が1536MBに設定されている場合、AMはRMに対して、mapコンテナ用に`2048MB`のメモリを要求することになる。なぜなら最小メモリ割り当て単位("`yarn.scheduler.minimum-allocation-mb`")が1024と設定されているためである。
この割り当ては、あくまでプロセスのメモリ使用率を監視するためのNMによる論理割り当てである。なので、もしヒープサイズが2048MBで、mapタスクのヒープ使用量が2048MBを超えた場合、NMは当該タスクをkillする。
なので、例えばJVMのヒープサイズは論理割り当ての2048MBに収まるように1024と設定してみる("`mapreduce.map.java.opts=-Xmx1024m`")。Reduceコンテナにも同様の方針で設定する。

### vMemory

デフォルトでは、"`yarn.nodemanager.vmem-pmem-ratio`"には2.1と設定されている。これは、NMがコンテナをkillするまでに、1つのmapもしくはreduceコンテナに対し、“`mapreduce.reduce.memory.mb`"もしくは"`mapreduce.map.memory.mb`"に設定した仮想メモリ値の`2.1倍`まで割り当て可能であることを意味する。もし、"`mapreduce.map.memory.mb`"が1536に設定されているならば、割り当て可能な仮想メモリ合計は`3225.6MB（=2.1 * 1536）`となる。