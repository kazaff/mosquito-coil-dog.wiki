MCDog提供的管理后台REST接口包括：

- 服务列表（GET http[s]://host:port/services）
- 服务创建（POST http[s]://host:port/services）
- 服务上下线（PUT http[s]://host:port/service/:domain/:status）
- 服务删除（DELETE http[s]://host:port/service/:domain）

成功调用后，服务会返回响应头200。失败则在响应体中会包含失败信息。

上面提到的服务中包含的参数含义：

- domain：服务的唯一标识符，根据dsl中的相关属性生成（type_method_name_version_priority）
- status：服务的状态（0：下线，1：上线）