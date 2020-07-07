# MyListView使用说明

## 第一步：在项目的build.gradle的allprojects - repositories中增加maven仓库依赖
**注意：必须要写在allprojects目录下** 
```
allprojects {
    repositories {
        google()
        jcenter()
        maven{
            url 'https://jitpack.io'
        }
    }
}
```
## 第二步：在app的build.gradle的dependencies中增加依赖，注意必须要使用最新版本
可以去https://jitpack.io/查看一下版本，输入cdxone/MyListView
```
 implementation 'com.github.cdxone:MyListView:1.0.4'
```

## 第三步：让Activity继承BaseListActivity,重写addData方法。
```
public class MainActivity extends BaseListActivty {

    @Override
    protected void addData(ArrayList<ItemObject> data) {
        data.add(new ItemObject("测试",TestActivity.class));
    }
}

```
