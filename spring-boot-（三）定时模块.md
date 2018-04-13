## 定时模块使用
* cron位数说明
```$xslt
* 第一位，表示秒，取值0-59
* 第二位，表示分，取值0-59
* 第三位，表示小时，取值0-23
* 第四位，日期天/日，取值1-31
* 第五位，日期月份，取值1-12
* 第六位，星期，取值1-7，星期一，星期二...，注：不是第1周，第二周的意思
          另外：1表示星期天，2表示星期一。
* 第七位，年份，可以留空，取值1970-2099
```
* cron符号说明
```$xslt
(*)星号：可以理解为每的意思，每秒，每分，每天，每月，每年...
(?)问号：问号只能出现在日期和星期这两个位置，表示这个位置的值不确定，每天3点执行，所以第六位星期的位置，我们是不需要关注的，就是不确定的值。同时：日期和星期是两个相互排斥的元素，通过问号来表明不指定值。比如，1月10日，比如是星期1，如果在星期的位置是另指定星期二，就前后冲突矛盾了。
(-)减号：表达一个范围，如在小时字段中使用“10-12”，则表示从10到12点，即10,11,12
(,)逗号：表达一个列表值，如在星期字段中使用“1,2,4”，则表示星期一，星期二，星期四
(/)斜杠：如：x/y，x是开始值，y是步长，比如在第一位（秒） 0/15就是，从0秒开始，每15秒，最后就是0，15，30，45，60    另：*/y，等同于0/y
```

* 例子
```$xslt
0 0 3 * * ?     每天3点执行
0 5 3 * * ?     每天3点5分执行
0 5 3 ? * *     每天3点5分执行，与上面作用相同
0 5/10 3 * * ?  每天3点的 5分，15分，25分，35分，45分，55分这几个时间点执行
0 10 3 ? * 1    每周星期天，3点10分 执行，注：1表示星期天    
0 10 3 ? * 1#3  每个月的第三个星期，星期天 执行，#号只能出现在星期的位置

```
# 代码模块
> 启动类 SpringSchedulerApplication.java

```
@SpringBootApplication
@EnableScheduling
public class SpringSchedulerApplication {

    public static void main(String args[]){
        SpringApplication.run(SpringSchedulerApplication.class,args);
    }

}
```

>定时组件 SpringSchedulerTask.java

```
@Component
public class SpringSchedulerTask {
    private int a = 0;

    /**
    * 标识：在此调度执行完毕1分钟后再次执行 
    */  
    @Scheduled(fixedDelay= 60 * 1000)
    public void fixedDelayProcess(){
        System.out.println("this is scheduler task 《fixedDelayProcess》 runing  "+(a++));
    }

    /**
    * 标识：一分钟自动执行一次（不管此任务会执行多长时间） 
    */  
    @Scheduled(fixedRate= 60 * 1000)
    public void fixedRateProcess(){
        System.out.println("this is scheduler task 《fixedRateProcess》 runing  "+(a++));
    }

    /**
     * 根据cron表达式格式触发定时任务
     *  cron表达式格式:
     *      1.Seconds Minutes Hours DayofMonth Month DayofWeek Year
     *      2.Seconds Minutes Hours DayofMonth Month DayofWeek
     *  顺序:
     *      秒（0~59）
     *      分钟（0~59）
     *      小时（0~23）
     *      天（月）（0~31，但是你需要考虑你月的天数）
     *      月（0~11）
     *      天（星期）（1~7 1=SUN 或 SUN，MON，TUE，WED，THU，FRI，SAT）
     *      年份（1970－2099）
     *
     *  注:其中每个元素可以是一个值(如a6),一个连续区间(9-12),一个间隔时间(8-18/4)(/表示每隔4小时),一个列表(1,3,5),通配符。
     *  由于"月份中的日期"和"星期中的日期"这两个元素互斥的,必须要对其中一个设置?.
     */
    @Scheduled(cron="*/6 * * * * ?")
    public void process(){
        System.out.println("this is scheduler task 《process》 runing  "+(a++));
    }

}
```
代码地址：[https://github.com/hmmzhtx/hmmzhtx_multi_spring_boot/tree/master/Spring_Boot_Scheduler](https://github.com/hmmzhtx/hmmzhtx_multi_spring_boot/tree/master/Spring_Boot_Scheduler)