# MySpring

一个极简的类 Spring IoC（控制反转）容器实现。

## 核心思想

Spring 只做两件事：
1. **造对象**：Spring 初始化时就把对象创建出来
2. **拿对象**：对外提供获取 bean 的接口

## ApplicationContext 核心流程

### 1. 扫描（Scan）

```java
ApplicationContext applicationContext = new ApplicationContext("com.zh.spring");
```

构造时传入包名，通过 `Files.walkFileTree` 遍历该包路径下所有 `.class` 文件，收集所有类全限定名。

```java
private List<Class<?>> scanPackage(String packageName) {
    URL resource = this.getClass().getClassLoader()
        .getResource(packageName.replace(".", File.separator));
    Path path = Path.of(resource.toURI());
    // 递归遍历 .class 文件，收集为 Class<?> 列表
}
```

### 2. 过滤（Filter）

并非所有类都需要创建为 bean，只有标注了 `@Component` 的类才会被实例化：

```java
protected boolean isCreate(Class<?> type) {
    return type.isAnnotationPresent(Component.class);
}
```

### 3. 包装（Wrap）

将每个满足条件的 Class 包装为 `BeanDefinition`，这个对象封装了"造对象"所需的全部信息：

```java
public BeanDefinition(Class<?> beanClass) {
    this.beanName = ...;  // Component 注解的 value，或类名首字母小写

    this.constructor = beanClass.getConstructor();  // 无参构造器

    // 找到标注了 @PostConstruct 的方法
    this.postConstructMethod = Arrays.stream(beanClass.getDeclaredMethods())
        .filter(f -> f.isAnnotationPresent(PostConstruct.class))
        .findFirst().orElse(null);

    // 收集所有标注了 @Autowired 的字段
    this.autowiredFields = Arrays.stream(beanClass.getDeclaredFields())
        .filter(f -> f.isAnnotationPresent(Autowired.class))
        .toList();
}
```

### 4. 创建 Bean（Create）

#### 实例化

通过无参构造器创建对象：

```java
Object bean = constructor.newInstance();
```

#### 三级缓存（解决循环依赖）

| 缓存 | 用途 |
|------|------|
| `beanDefinitionMap` | 存储 BeanDefinition 元数据 |
| `lodingIoc` | 正在创建中的 bean（半成品） |
| `ioc` | 完全初始化好的 bean |

以 A → B → A 的循环依赖为例：
- 创建 A 时，将 A 放入 `lodingIoc`
- A 需要注入 B，创建 B，将 B 放入 `lodingIoc`
- B 需要注入 A，从 `lodingIoc` 中拿到正在创建的 A，完成 B 的初始化
- B 初始化完成后，A 也能继续完成初始化

```java
private Object doCreateBean(BeanDefinition beanDefinition) {
    Constructor<?> constructor = beanDefinition.getConstructor();
    Object bean = constructor.newInstance();

    // 半成品放入 lodingIoc，解决循环依赖
    lodingIoc.put(beanDefinition.getBeanName(), bean);

    // 自动注入（@Autowired）
    autowiredBean(bean, beanDefinition);

    // 生命周期钩子
    bean = initializeBean(bean, beanDefinition);

    lodingIoc.remove(beanDefinition.getBeanName());

    // 成品放入 ioc
    this.ioc.put(beanDefinition.getBeanName(), bean);
    return bean;
}
```

#### 依赖注入（@Autowired）

对于每个标注了 `@Autowired` 的字段，通过类型从容器中获取 bean 并注入：

```java
private void autowiredBean(Object bean, BeanDefinition beanDefinition) {
    for (Field autowiredField : autowiredFields) {
        autowiredField.setAccessible(true);
        autowiredField.set(bean, getBean(autowiredField.getType()));
    }
}
```

#### 初始化生命周期（@PostConstruct + BeanPostProcessor）

```
beforeInitializeBean()  →  @PostConstruct  →  afterInitializeBean()
```

```java
private Object initializeBean(Object bean, BeanDefinition beanDefinition) {
    // 前置处理器
    for (BeanPostProcessor beanPostProcessor : beanPostProcessorList) {
        bean = beanPostProcessor.beforeInitializeBean(bean, beanName);
    }

    // 调用 @PostConstruct 方法
    Method postConstruct = beanDefinition.getPostConstructMethod();
    if (postConstruct != null) {
        postConstruct.invoke(bean);
    }

    // 后置处理器
    for (BeanPostProcessor beanPostProcessor : beanPostProcessorList) {
        bean = beanPostProcessor.afterInitializeBean(bean, beanName);
    }
    return bean;
}
```

## 获取 Bean

```java
// 按名称获取
applicationContext.getBean("A");

// 按类型获取
applicationContext.getBean(A.class);

// 按类型获取所有匹配的 bean
applicationContext.getBeans(A.class);
```

## 扩展点：BeanPostProcessor

实现 `BeanPostProcessor` 接口并标注 `@Component`，即可拦截每个 bean 的初始化过程：

```java
@Component
public class MyBeanPostProcessor implements BeanPostProcessor {
    @Override
    public Object afterInitializeBean(Object bean, String beanName) {
        System.out.println("后置处理器：" + beanName + " 被创建完成");
        return bean;
    }
}
```

## 注解说明

| 注解 | 作用域 | 说明 |
|------|--------|------|
| `@Component` | 类 | 标记此类为 Spring 管理的 bean |
| `@Autowired` | 字段 | 按类型注入依赖 |
| `@PostConstruct` | 方法 | bean 创建完成后自动调用 |
| `BeanPostProcessor` | 接口 | 初始化前后拦截器 |

## 测试用例

`com.zh.spring.test` 包下的 A 和 B 类互为依赖，演示循环依赖场景：

```java
@Component
public class A {
    @Autowired private B b;
    @PostConstruct public void init() { ... }
}

@Component
public class B {
    @Autowired private A a;
    @PostConstruct public void init() { ... }
}
```

运行 `MainApp` 观察三级缓存如何处理 A → B → A 的循环依赖。
