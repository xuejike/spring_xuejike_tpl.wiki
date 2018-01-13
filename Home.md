这是一个代码模板生成器，主要用于后台界面生成，整体ui是基于layui制作，主要包含以下功能：
1. 表单界面生成器
### 注解实体
```java
@JkForm(url = "/admin/menu/add",btns = {
        @JkButton(type = JkButtonType.submit,value = "保存")
})
public class AddMenu {
    @JkSelectFormField
    @JkDataSource(type = JkSourceType.beanClass,beanCls = MenuDataSource.class)
    @JkTitle("父菜单")
    private Long pid;

    @JkTextFormField
    @JkTitle("菜单名称")
    private String name;

    @JkTextAreaFormField
    @JkTitle("菜单描述")
    private String description;

    @JkTextFormField
    @JkTitle("菜单地址")
    private String url;
    @JkTextFormField
    @JkTitle("菜单图标")
    private String icon;
  
    private String method;
    @JkSelectFormField
    @JkDataSource(type = JkSourceType.enumType)
    @JkTitle("菜单类型")
    private PermissionType type;

    @JkTitle("菜单排序")
    @JkTextFormField
    private Integer sortIndex;
}

```
### 生成页面
```java
    @RequestMapping(value = "/add",method = RequestMethod.GET)
    public String add(AddMenu addMenu, Model model){
        return JkFormBuilder.create(addMenu).build(model);
    }
```
2. 表格界面生成器
3. 表单验证
