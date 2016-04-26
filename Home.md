Welcome to the jvm-Optimization wiki!
1、
java -Xss <size> 栈内存大小调节
Java -Xmx1536m -Xms1024m 最大堆内存，最小堆内存
    Java堆内存包括三部分，新生区(Young Generation Space)，养老区(Tenure Generation Space)，永久存储区(Permanent Space)。新生区分为伊甸区(Eden Space)、幸存0区(Survivor 0 Space)、幸存1区(Survivor 1 Space)。new 一个对象，在伊甸区生成，如果满了，垃圾回收器进行回收，然后把剩余的对象移动到幸存区(0或1)，幸存区满了，垃圾回收器再回收一次，然后把剩余的对象移动到养老区，养老区也满了，会触发 Full GC，JVM会停止所有的执行，所有系统资源都让位给垃圾回收器，会对所有的对象过滤一遍，检查是否有可以回收的对象。如果还没有抛出 OutOfMemoryError。
    新生区和养老区比例1:3。java -XX:NewSize=32 -XX：MaxNewSize=640 -XX:MaxPermSize=1280m -XX:NewRatio=5。该设置指定新生区初始化32MB，最大不超过640MB，养老区最大不超过1280MB，新生区和养老区的比例为1:5。
2、变更GC的垃圾回收策略
    Java程序性能的最大障碍是垃圾回收，启用并行垃圾回收规定并行回收的线程数量。命令格式：
Java -XX：+UseParallelGC -XX:ParallelGCThreads=20  这里启动了并行垃圾收集机制，定义了20个收集线程（默认的收集线等于cpu的数量）。垃圾回收还有很多属性可以修改，UseSerialGC(启用串行GC，默认值)、ScavengeBeforeFullGC(新生代GC优先于Full GC) UseConcMarkSweepGC(对老生代采用并发标记交换算法进行GC)。
