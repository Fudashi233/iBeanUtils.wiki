

### API学习

#### BeanUtils：Bean操纵工具类
```java
    @Test
    public void test9() throws InvocationTargetException, IllegalAccessException {

        Map<String, Object> map = new HashMap();
        map.put("username", "Fudashi233");
        map.put("password", "123456");
        Teacher teacher = new Teacher();
        BeanUtils.populate(teacher, map);
        System.out.println(teacher);
    }
    
    @Test
    public void test15() throws IllegalAccessException, NoSuchMethodException, InvocationTargetException {

        List<String> telephoneList = new ArrayList<>();
        Collections.addAll(telephoneList, "111", "222", "333");
        Address address = new Address();
        address.setTelephone(telephoneList);
        address.setContact("email");
        String[] strArr = BeanUtils.getArrayProperty(address,"telephone");
        System.out.println(Arrays.toString(strArr));
    }
```

#### ConvertUtils：类型转换工具类
```java
    @Test
    public void test10() {

        ConvertUtils.register(new Converter() {
            @Override
            public <T> T convert(Class<T> arg0, Object arg1) {
                try {
                    return (T) new SimpleDateFormat("yyyy-MM-dd HH:mm:ss")
                            .parse((String) arg1);
                } catch (ParseException e) {
                    return null;
                }
            }
        }, Date.class);

        System.out.println(ConvertUtils
                .convert("2016-04-09 12:41:00", Date.class));
    }
```

#### PropertyUtils：Bean属性操作工具类
```java
    @Test
    public void test6() throws IllegalAccessException, NoSuchMethodException, InvocationTargetException {

        Person person = new Person();
        PropertyUtils.setSimpleProperty(person,"username","Fudashi233");
        PropertyUtils.setSimpleProperty(person,"age",24);
        PropertyUtils.setSimpleProperty(person,"stature",176.2f);
        PropertyUtils.setSimpleProperty(person,"sex",true);
        System.out.println(person);
        
        List<String> list = new ArrayList<>();
        Collections.addAll(list,"item1","item2","item3");
        PropertyUtils.setSimpleProperty(person,"list",list);
        PropertyUtils.setIndexedProperty(person,"list[1]","new item2");
        System.out.println(list);

        String[] arr = new String[]{"item1", "item2", "item3"};
        PropertyUtils.setSimpleProperty(person, "friendNames", arr);
        PropertyUtils.setIndexedProperty(person,"friendNames[1]","new item2");
        System.out.println(PropertyUtils.getIndexedProperty(person,"friendNames[1]"));
        System.out.println(Arrays.toString(arr));

        Map<String, String> map = new HashMap<>();
        map.put("a", "1");
        map.put("b", "2");
        map.put("c", "3");
        PropertyUtils.setSimpleProperty(person, "map", map);
        PropertyUtils.setMappedProperty(person, "map", "a", "new 1");
        PropertyUtils.setMappedProperty(person, "map(b)", "new 2");
        System.out.println(PropertyUtils.getMappedProperty(person, "map", "a"));
        System.out.println(PropertyUtils.getMappedProperty(person, "map(b)"));

        List<String> telephone = new ArrayList<>();
        Collections.addAll(telephone,"1508382","189700","1887912");
        Address address = new Address();
        address.setContact("contact");
        address.setTelephone(telephone);
        person.setAddress(address);
        System.out.println(PropertyUtils.getNestedProperty(person,"address.contact"));
        System.out.println(PropertyUtils.getNestedProperty(person,"address.telephone[0]"));

        PropertyUtils.setNestedProperty(person,"address.contact","new contact");
        PropertyUtils.setNestedProperty(person,"address.telephone[1]","new 189700");
        System.out.println(PropertyUtils.getNestedProperty(person,"address"));
    }
```

#### MethodUtils：Bean方法操作工具类
```java
    @Test
    public void test7() throws NoSuchMethodException, IllegalAccessException, InvocationTargetException {

        Teacher teacher = new Teacher();
        Object[] args = new Object[]{"name1","name2"};
        MethodUtils.invokeMethod(teacher, "say", args);
    }
    
    @Test
    public void test12() {

        Class[] classArr = new Class[]{ArrayList.class};
        Method method = MethodUtils.getMatchingAccessibleMethod(Teacher.class,"say",classArr); //say()的方法签名是public void cn.edu.jxau.bean.Teacher.say(java.util.List)
        System.out.println(method);
    }

    @Test
    public void test13() throws NoSuchMethodException, IllegalAccessException, InvocationTargetException {

        Teacher teacher = new Teacher();
        List<String> list = new ArrayList<>();
        MethodUtils.invokeExactMethod(teacher, "say", list); // 精确调用，不支持多态（向上转型），这里会抛出异常
        MethodUtils.invokeMethod(teacher, "say", list); // 非精确调用，支持多态（向上转型）
    }
```

#### ConstructorUtils：Bean构造函数工具类
```java
    @Test
    public void test8() throws IllegalAccessException, InvocationTargetException, InstantiationException, NoSuchMethodException {

        Constructor constructor = ConstructorUtils.getAccessibleConstructor(Teacher.class, new Class[0]);
        System.out.println(constructor);
    }
```

#### 几个copy方法
Apache BeanUtils中有多个copy方法，如下：PropertyUtils.copyProperties()，BeanUtils.copyProperties()，BeanUtils.copyProperty()，BeanUtils.cloneBean()。他们都有什么区别呢？
```java
    @Test
    public void test18() throws InvocationTargetException, IllegalAccessException {

        List<String> telephoneList = new ArrayList<>();
        Collections.addAll(telephoneList, "111", "222", "333");
        Address address = new Address();
        address.setTelephone(telephoneList);
        address.setContact("email");

        Address addressX = new Address();
        BeanUtils.copyProperties(addressX,address);
        telephoneList.add("xxx");
        System.out.println(addressX);
        System.out.println(address);
    }

    @Test
    public void test19() throws InvocationTargetException, IllegalAccessException {

        List<String> telephoneList = new ArrayList<>();
        Collections.addAll(telephoneList, "111", "222", "333");
        Address address = new Address();

        BeanUtils.copyProperty(address,"telephone",telephoneList);
        telephoneList.add("xxx");
        System.out.println(address);
    }

    @Test
    public void test20() throws InvocationTargetException, NoSuchMethodException, InstantiationException, IllegalAccessException {

        List<String> telephoneList = new ArrayList<>();
        Collections.addAll(telephoneList, "111", "222", "333");
        Address address = new Address();
        address.setTelephone(telephoneList);
        address.setContact("email");

        Address addressX = (Address) BeanUtils.cloneBean(address);
        telephoneList.add("xxx");
        System.out.println(addressX);
        System.out.println(address);
    }

    @Test
    public void test21() throws IllegalAccessException, NoSuchMethodException, InvocationTargetException {

        List<String> telephoneList = new ArrayList<>();
        Collections.addAll(telephoneList, "111", "222", "333");
        Address address = new Address();
        address.setTelephone(telephoneList);
        address.setContact("email");

        Address addressX = new Address();
        PropertyUtils.copyProperties(addressX,address);
        telephoneList.add("xxx");
        System.out.println(addressX);
        System.out.println(address);
    }
```


#### BeanUtils.copyProperty和BeanUtils.setProperty()的区别

### 引用
官方网站  
https://commons.apache.org/proper/commons-beanutils/

1.9.3 API doc  
http://commons.apache.org/proper/commons-beanutils/javadocs/v1.9.3/apidocs/index.html

1.9.2 API doc  
http://commons.apache.org/proper/commons-beanutils/javadocs/v1.9.2/apidocs/index.html

1.8.3 API doc  
http://commons.apache.org/proper/commons-beanutils/javadocs/v1.8.3/apidocs/index.html

PropertyUtils的使用  
http://jhlishero.iteye.com/blog/753612

commons-beanutils使用介绍  
https://blog.csdn.net/jianggujin/article/details/51104949

java内省机制及PropertyUtils使用方法  
https://blog.csdn.net/hu199055/article/details/67634982

使用BeanUtils.describe将对象转换成Map时，数组字段的值只获取到第一个元素  
https://blog.csdn.net/akili_007/article/details/74391326  
http://blog.sina.com.cn/s/blog_6560efc901018kst.html