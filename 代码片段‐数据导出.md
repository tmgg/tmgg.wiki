```java
        Map<String, Function<SysUser,Object>> columns = new LinkedHashMap<>();
        columns.put("姓名", SysUser::getName);
        columns.put("账号", SysUser::getAccount);
        columns.put("手机号", SysUser::getPhone);
        columns.put("部门", SysUser::getDeptLabel);
        columns.put("单位",SysUser::getUnitLabel);
        columns.put("角色", SysUser::getRoleNames);

        ExcelExportTool.exportTable("用户列表.xlsx", columns, list, response);
```