Welcome to the java_algorithm wiki!

# java算法程序

## 一、2048

### 1、题目要求

输入10个数字，分别表示2、4、8、16、32、64、128、256、512、1024这10个数字的数量，从2开始加，比如2+2，则减少2个数字2，增加1个数字4，以此类推。。。，直到相加的结果等于2048，则输出相加的次数，和目前数字数量剩余情况。

### 2、题目分析

这个题有些公司出题不严谨，也不说具体规则，就只说2048游戏，但对于没有玩过这款游戏的就很蒙圈，一定要说明是不是必须要从最小的开始加，那假如最后一个数字是2，也得到2048.

所以从出题也能看出一个公司研发是否够严谨。

### 3、算法

如果是必须从最小的开始加，那就循环就可以。
见Game1024.java

## 二、脚本字符串替换

### 1、题目要求
     Linux shell脚本中${xxx}代表变量xxx的值,给定一个字符串中存在一个或多个${xxx},需要将字符串中所有的${xxx}替换成实际值.
     * 输入：
     * 4
     * xxx=lyf/${ttt}/test
     * ttt=www
     * yyy=seeyou
     * aa=/aaa/${xxx}/bbb/${yyy}/ccc
     * 说明：第一行4为输入总行数，其余为输入字符串，
     * 输出：
     * /aaa/lyf/www/test/bbb/seeyou/ccc
     * 说明：将最后一行等号右边的实际值输出

### 2、解题思路

  xxx=lyf/${ttt}/test

  等号左边是key，右边是value，但是右边value还会存在需要替换的。

  （1）使用hashmap对等号左右两边字符串进行整理，左边是key，右边是value

  （2）输入的几组字符串至少有一组应该是不包含${xxx}的，我们把它叫做干净串，否则如果所有的串都是包含${xxx}，是没办法进行替换的。

      找出干净串，然后把它跟所有字符串进行匹配替换

    String regex = ".*\\$\\{.*\\}.*";

    Pattern p = Pattern.compile(regex);

    private void change(HashMap<String, String> map) {
        
       Iterator<String> iterator1 = map.keySet().iterator();

       while (iterator1.hasNext()) {

         String key1 = iterator1.next();

         String value1 = map.get(key1);

         String shellKey = "${" + key1 + "}";

         //不匹配，则说明是已经替换完成的干净串，可以用于对其他串进行匹配替换
         if (!p.matcher(value1).matches()) {

           Iterator<String> iterator2 = map.keySet().iterator();

           while (iterator2.hasNext()) {

             String key2 = iterator2.next();

             String value2 = map.get(key2);

            //字符串里包含shell关键字内容，则进行替换

             if (value2.contains(shellKey)) {

                 value2 = value2.replace(shellKey, value1);

                 map.put(key2, value2);

                }

            }
         }
      }
        
    }

（3）循环一遍没办法替换干净，需要在外层写个循环，只要有shell格式，就循环遍历进行替换

    循环一遍就会产生新的干净串，直到所有的串都变成干净串

      while (isMatch(map)) {

          change(map);
      }

## 三、考勤

1、题目要求：

  一公司使用字符串来记录考勤，首行输入的数字代表接下来需要判断的员工数，

  后面每一行代表一个员工的出勤记录，每行不超过 10000 个字符，每个单词代表每天的出勤情况，

  present 代表正常出勤，absent 代表缺席，late 代表迟到，leaveearly 代表早退，单词之间用空格隔开。
 
  如下所示：
    present
    present present

    现需要判断每个员工是否能获得全勤奖，获得全勤奖的规则是：缺勤不超过 1 次，没有连续的迟到 / 早退，
    任意连续 7 天内出现缺勤 / 迟到 / 早退的次数不超过 3 次。

    输出要求：结果输出为一行，以空格隔开
    示例 1：
    输入：
    present
    present present
    输出：
    true true
    示例 2：
    present
    absent present late present present present present leaveearly late present present

2、解题

  （1）先对输入进行处理，一个数组，一个hashmap。hashmap用于统计每种考勤类型出现的次数。

    String[] arrWork;
    HashMap<String, Integer> map;

    public void treateInput(String workData) {

        arrWork = workData.split(" ");

        map = new HashMap();

        for (int i = 0; i < arrWork.length; i++) {
            String key = arrWork[i];

            if (map.containsKey(key)) {

                map.put(arrWork[i], map.get(key) + 1);

            } else {

                map.put(arrWork[i], 1);
            }
        }
  }

 (2) “任意连续 7 天内出现缺勤 / 迟到 / 早退的次数不超过 3 次 ” ：利用递归对数组指定位置开始往后寻找，是否满足条件

    int continuous = 0;

    int countDay = 0;

   
    private boolean isOKFor7WorkDay(String[] arrWork, int index) {

        String hit = "absent late leaveearly";

        if (index >= arrWork.length) {

            return true;
        }

        String key = arrWork[index];

        if (hit.contains(key)) {

            continuous++;

            countDay ++;
        }

        if(countDay <= 7 && continuous > 3){

            return false;
        }

        if(countDay < 7) {

            isOKFor7WorkDay(arrWork, index + 1);
        }

        return true;
    }
  
 循环调用：

   boolean isFullDayWork = true;

   for(int i=0; i< arrWork.length; i++){

        if(!countContinuous(arrWork, i)){

                isFullDayWork = false;

                break;
            }
        }

(3) 没有连续的迟到和早退

   就4种情况，直接字符串匹配就好了

   private boolean isOKForContinusLateleaveearly(String workData){

        String[] hit = {"late leaveearly", "leaveearly late", "late late", "leaveearly leaveearly"};

        for(int i=0; i< hit.length; i++){

            if(workData.contains(hit[i])){

                return false;
            }
        }

        return true;
    }

(4) 3种情况的调用判断

    public boolean treateFullWork(String workData) {
        
        treateInput(workData);
    
        //缺勤不超过 1 次，
    
        int absent = map.get("absent");
        if (absent > 1) {
            return false;
        }

        //没有连续的迟到 / 早退
        if(!isOKForContinusLateleaveearly(workData)){

            return false;
        }

        //任意连续 7 天内出现缺勤 / 迟到 / 早退的次数不超过 3 次。
        for(int i=0; i< arrWork.length; i++){

            if(!isOKFor7WorkDay(arrWork, i)){

                return false;
            }
        }

        return true;

    }


