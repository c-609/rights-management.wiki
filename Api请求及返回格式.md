登录 post
http://localhost:8088/login


    "msg": "success",
    "code": 0,
    "data": {
        "id": 3,
        "username": "admin1",
        "roles": [
            {
                "id": 1,
                "name": "ROLE_admin",
                "nameZh": "管理员"
            },
            {
                "id": 5,
                "name": "ROLE_superuser",
                "nameZh": "高级用户"
            }
        ],
        "menus": null
    }

### ConfigController
获取当前登录用户信息 http://localhost:8060/config/sysmenu

    "msg": "success",
    "code": 0,
    "data": [
        {
            "id": 3,
            "path": null,
            "component": null,
            "name": "权限管理",
            "iconCls": null,
            "children": [
                {
                    "id": 4,
                    "path": "/upms/user",
                    "component": null,
                    "name": "用户管理",
                    "iconCls": null,
                    "children": [
                        {
                            "id": 5,
                            "path": null,
                            "component": null,
                            "name": "添加用户",
                            "iconCls": null,
                            "children": null,
                            "meta": null
                        }
                    ],
                    "meta": null
                },
                {
                    "id": 8,
                    "path": "/upms/role",
                    "component": null,
                    "name": "角色管理",
                    "iconCls": null,
                    "children": [
                        {
                            "id": 9,
                            "path": null,
                            "component": null,
                            "name": "添加角色",
                            "iconCls": null,
                            "children": null,
                            "meta": null
                        }
                    ],
                    "meta": null
                },
                {
                    "id": 12,
                    "path": "/upms/menu",
                    "component": null,
                    "name": "菜单管理",
                    "iconCls": null,
                    "children": [
                        {
                            "id": 13,
                            "path": null,
                            "component": null,
                            "name": "添加菜单",
                            "iconCls": null,
                            "children": null,
                            "meta": null
                        }
                    ],
                    "meta": null
                }
            ],
            "meta": null
        }
    ]


获取当前登录用户的具体信息
http://localhost:8060/config/user

    "msg": "success",
    "code": 0,
    "data": {
        "id": 3,
        "username": "admin1",
        "roles": [
            {
                "id": 1,
                "name": "ROLE_admin",
                "nameZh": "管理员"
            },
            {
                "id": 5,
                "name": "ROLE_superuser",
                "nameZh": "高级用户"
            }
        ],
        "menus": null
    }


根据部门id获取角色列表

http://localhost:8060/config/getDeptIdByRoles

请求方式 get

参数：普通参数  deptId


    "msg": "success",
    "code": 0,
    "data": [
        {
            "id": 1,
            "name": "ROLE_admin",
            "nameZh": "管理员"
        }
    ]



### UpmsUserController 用户管理

获取所有用户
http://localhost:8088/upms/user/

    "msg": "success",
    "code": 0,
    "data": [
        {
            "id": 4,
            "username": "admin2",
            "roles": [
                {
                    "id": 1,
                    "name": "ROLE_admin",
                    "nameZh": "管理员"
                }
            ],
            "menus": null
        }
    ]

根据部门id获取用户列表 http://localhost:8088/upms/user/getListByDeptId

请求方式get

传送普通数据（模拟）  "deptId":1

    "msg": "success",
    "code": 0,
    "data": [
        {
            "id": 59,
            "username": "www",
            "roles": [
                {
                    "id": 1,
                    "name": "ROLE_admin",
                    "nameZh": "管理员"
                }
            ],
            "menus": null,
            "depts": [
                {
                    "id": 1,
                    "name": "所有",
                    "createTime": null,
                    "updateTime": null,
                    "parentId": null,
                    "status": null
            

增加用户 http://localhost:8088/upms/user/add?username=wodet&password=123&rids=5,6

    "msg": "success",
    "code": 0,
    "data": 2

删除用户 http://localhost:8088/upms/user/delete?uid=31

    "msg": "success",
    "code": 0,
    "data": 1

更新用户 http://localhost:8088/upms/user/update 

请求方式post

传送json数据（模拟） { "id":59, "username":"www"}

    "msg": "success",
    "code": 0,
    "data": 1


### UpmsRoleController 角色管理
获取所有角色 

请求方式 get

 http://localhost:8088/upms/role/


    "msg": "success",
    "code": 0,
    "data": [
        {
            "id": 1,
            "name": "ROLE_admin",
            "nameZh": "管理员"
        },
        {
            "id": 5,
            "name": "ROLE_superuser",
            "nameZh": "高级用户"
        },
        {
            "id": 6,
            "name": "ROLE_user",
            "nameZh": "普通用户"
        }
    ]


增加角色

请求方式 post

http://localhost:8088/upms/role/add?role=test&roleZh=测试

    "msg": "success",
    "code": 0,
    "data": 1

删除角色

请求方式 post

http://localhost:8088/upms/role/delete

    "msg": "success",
    "code": 0,
    "data": 1

修改角色

http://localhost:8088/upms/role/update

附带数据（强制）

id:8  name:ROLE_name nameZh:测试一下下

    "msg": "success",
    "code": 0,
    "data": 1


角色授权

http://localhost:8088/upms/role/auth?rid=8&mids=10,11 

请求方式 post

测试数据 rid:8 mids:10,11

    "msg": "success",
    "code": 0,
    "data": 2


为角色的部门授权

http://localhost:8088/upms/role/deptAuthForRole

请求方式 post

参数 int rid, int[] deptIds

    "msg": "success",
    "code": 0,
    "data": 2



### UpmsMenuController 菜单管理

http://localhost:8088/upms/menu/ # 废弃 使用一下url

http://localhost:8088/upms/menu

请求方式 get


    "msg": "success",
    "code": 0,
    "data": [
        {
            "id": 3,
            "path": "/home",
            "component": null,
            "name": "权限管理",
            "iconCls": null,
            "children": [
                {
                    "id": 4,
                    "path": null,
                    "component": null,
                    "name": "用户管理",
                    "iconCls": null,
                    "children": [
                        {
                            "id": 5,
                            "path": null,
                            "component": null,
                            "name": "添加用户",
                            "iconCls": null,
                            "children": null,
                            "meta": null
                        },
                        {
                            "id": 6,
                            "path": null,
                            "component": null,
                            "name": "修改用户",
                            "iconCls": null,
                            "children": null,
                            "meta": null
                        },
                        {
                            "id": 7,
                            "path": null,
                            "component": null,
                            "name": "删除用户",
                            "iconCls": null,
                            "children": null,
                            "meta": null
                        }
                    ],
                    "meta": null
                },
            ],
            "meta": null
        }
    ]

http://localhost:8088/upms/menu/tree 返回树形菜单集合

http://localhost:8088/upms/menu/all 废弃

请求方式 get

http://localhost:8088/upms/menu/getMenusByRid 根据角色id查询菜单

必备参数 rid（角色id）

    "msg": "success",
    "code": 0,
    "data": [
        10,
        11
    ]


http://localhost:8088/upms/menu/add 增加菜单

请求方式 post

参数包括 {url},#{path},#{component},#{name},#{iconCls},1,#{parantId}
模拟数据  { "url":59, "path":"www","parentId":4}

    "msg": "success",
    "code": 0,
    "data": 1

http://localhost:8088/upms/menu/delete 删除用户 

请求方式 post

参数 mid:235

    "msg": "success",
    "code": 0,
    "data": 1

http://localhost:8088/upms/menu/update 更新菜单

请求方式

参数 id必须 其他自选

    "msg": "success",
    "code": 0,
    "data": 1


### UpmsDeptController 部门管理
根据部门id获取部门信息 

请求方式 get

http://localhost:8088/upms/dept/{id}

    
    "msg": "success",
    "code": 0,
    "data": {
        "id": 1,
        "name": "所有",
        "createTime": "2019-05-07 15-27-45",
        "updateTime": null,
        "parentId": 0,
        "status": "0"
    }

返回树形菜单集合

请求方式 get

http://localhost:8088/upms/dept/tree

    "msg": "success",
    "code": 0,
    "data": [
        {
            "id": 2,
            "parentId": -1,
            "children": [
                {
                    "id": 5,
                    "parentId": 2,
                    "children": [],
                    "name": "一  1"
                },
                {
                    "id": 6,
                    "parentId": 2,
                    "children": [],
                    "name": "一  2"
                }
            ],
            "name": "部门一"
        }

增加部门

请求方式 post

http://localhost:8088/upms/dept/dept_add

使用json传值（如下，请传入name,和parentId）
{ "name":"快乐部门" ,"parentId":4}

    "msg": "success",
    "code": 0,
    "data": [
        {
            "id": 2,
            "parentId": -1,
            "children": [
                {
                    "id": 5,
                    "parentId": 2,
                    "children": [],
                    "name": "一  1"
                },
                {
                    "id": 6,
                    "parentId": 2,
                    "children": [],
                    "name": "一  2"
                }
            ],
            "name": "部门一"
        }

删除部门

请求方式 post

http://localhost:8088/upms/dept/dept_delete?id={id}


    "msg": "success",
    "code": 0,
    "data": 1


编辑部门

请求方式 post

http://localhost:8088/upms/dept/dept_update
请求参数格式 json 固定参数 id, name

"id": 100,
"name":"快乐部门",
"parentId":4 


    "msg": "success",
    "code": 0,
    "data": 1


