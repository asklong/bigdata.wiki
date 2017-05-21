1. 第一个问题问的设计题，一个track上有很多runner，还有很多sensor，sensor可以检测到哪个runner跑过了这个sensor
用这个系统生成一个dashboard显示runner现在的名次。  
sensor可以知道runner，那么每个runner设一个counter，任何sensor检测到经过，就给counter[runner_id]++，counter最高的那个就最前面的了吧？ 不太清楚相等的情况是不是按时间戳排序？如果是的话，每个sensor再有一个自己的sort就好。  
记录下每个runner的id，以及每个runner对应的经过sensor的个数，以及经过sensor时的最近的时间。如果经过sensor最多的肯定排名靠前，如果经过sensor数目相同，那么就比较两人经过sensor时的最新时间，时间小的更靠前。  
假设runner的编号为0,1,2,3,4,5... 那么用数组存储runner的信息，信息为{int sensorNum, time latestTime}, 当runner i经过一个sensor时，runner[i].sensorNum++, latestTime = currentTiem(); 只要有一个人经过sensor，那么排名会发生变化。