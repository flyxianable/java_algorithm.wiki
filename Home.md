Welcome to the java_algorithm wiki!

# java算法程序

## 一、2048

### 1、题目要求

输入10个数字，分别表示2、4、8、16、32、64、128、256、512、1024这10个数字的数量，从2开始加，比如2+2，则减少2个数字2，增加1个数字4，以此类推。。。，直到相加的结果等于2048，则输出相加的次数，和目前数字数量剩余情况。

### 2、题目分析

这个题有些公司出题不太严谨，也不说具体规则，就只说2048游戏，但对于没有玩过游戏的就很蒙圈，一定要说明是不是必须从最小的开始加，那假如最后一个数字是2，那也得到2048.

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


