登录 post
http://localhost:8088/login
    `"msg": "success",`
    `"code": 0,`
    `"data": {`
        `"id": 3,`
        `"username": "admin1",`
        `"roles": [`
            `{`
                `"id": 1,`
                `"name": "ROLE_admin",`
                `"nameZh": "管理员"`
            `},`
            `{`
                `"id": 5,`
                `"name": "ROLE_superuser",`
                `"nameZh": "高级用户"`
            `}`
        `],`
        `"menus": null`
    `}`

### ConfigController
http://localhost:8060/config/sysmenu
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
                        },
                        {
                            "id": 10,
                            "path": null,
                            "component": null,
                            "name": "更新角色",
                            "iconCls": null,
                            "children": null,
                            "meta": null
                        },
                        {
                            "id": 11,
                            "path": null,
                            "component": null,
                            "name": "删除角色",
                            "iconCls": null,
                            "children": null,
                            "meta": null
                        },
                        {
                            "id": 16,
                            "path": null,
                            "component": null,
                            "name": "角色授权",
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
                        },
                        {
                            "id": 14,
                            "path": null,
                            "component": null,
                            "name": "更新菜单",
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



