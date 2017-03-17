根据我们的设计，MCDog需要解析基于json的DSL。

当使用者（接口规则定制者）将动态定义的服务提交给MCDog后，MCDog会进行最终的有效性校验，方式为解析用户提交的服务DSL片段。

原计划在校验和解析dsl采用AST方案，不过，考虑到这个方案的复杂性和收益，最终放弃了。举个例子，例如自定义函数类型的任务校验规则中，原本考虑增加对`done()`的调用监督，以确保用户自定义的函数一定会调用该回调函数。但实际情况是，很难简单的断定该回调在函数体的任何分支中最终都会被调用。即便我们拿到语法树，也很难做出期望的判断。相反，在生成代码时我们只需要将函数包装在promis中并提供默认的超时时间即可更好的完成目标。

![](https://github.com/kazaff/mosquito-coil-dog/blob/master/docs/state_machine.png)

将DSL定义最终生成可执行的代码片段，其它语言中类似的场景会采用生成代码片段并动态编译加载，该方案依然适配nodejs。

其实，我们可以在开发环境下搭建MCDog，并将需要的工作流都创建好并设置为上线状态，然后在生产环境跑一套没有管理后台的MCDog，完全不需要在生产环境中搭建Redis（默认的工作流元数据持久化介质）。这是因为，MCDog将上线的工作流解析并生成对应的执行逻辑js文件（放在MCDog目录下的`compiled_services`文件夹中），每次启动MCDog时都会扫描这些文件并直接加载并绑定它们供第三方调用。

```java

{	// 正式的dsl定义是不允许携带注释的，下面的注释只是方便理解
	"name": "example",	// 该工作流名称+版本号必须唯一
	"version": 0.1,	// 版本号参数需要在请求头中携带对应的参数
	"priority": 0, // 接口处理优先级，范围0-9
	"description": "",	// 工作流描述
	"type": "rest",		// 暂时对外只提供rest协议
	"method": "get",
	"tasks": [		// []表示其中定义的任务以并发方式执行
		{
			"name": "totalTask",	// 任务名称在该工作流中必须唯一
			"type": "rest",
			"method": "get",
			"domain": "http://xxxx/xxxx/:a",	// url中的参数会使用input属性中的定义的值
			"body": {	// 该属性可以是对象，也可以是json字符串（例如："'{}'"），若属性值以$.output.开头，则会进行jsonpath解析，若method为put或post，则必须包含body
				'b': "request.query.xxx",
			},
			"header": {
				"x-auth-token": "request.header['x-auth-token']"	// 根据历史原因，若没有声明这个请求头，MCDog也会自动为所有rest型任务添加该请求头
			},
			"input": {
				"a": "'1'"   // 若需要传递字面常量，一定要记得内部的引号
			},
			"output": {	// 若没有声明该属性，则相当于任务得到的响应数据全部保留
				"total": "output.totalTask.data.total"      // 任务的输出数据都会被封装到该任务名字下的"data"属性中，如果任务有异常，则异常信息会放在'error'属性中
			},
			"timeout": 3000,	// 若不设置，则使用工作流默认的配置
			"retry": {
				"interval": 2000,
				"times": 2
			}
		},
		{
			"name": "listTask",
			"type": "rest",
			"method": "get",
			"domain": "//xxxx/xxxx/:a",	 // 地址中的参数默认MCDog会直接绑定请求中对应的变量，也可以在input中手动定义
			"input": {
				"a": "request.query.a",
				"num": "request.query.num",	// 会以querystring方式添加在domain中
			},
			"tasks": [	// 外层任务执行完后才会执行嵌套的任务
				{
					"name": "userTask",
					"type": "rest",
					"method": "get",
					"domain": "//xxxx/xxxx/:uids",
					"input": {
						"uids": "$.output.listTask.data.list[*].uid"
					},
					"tasks": {		// {}表示其中定义的任务以串行方式执行
						"mergeTask": {
								"conditions": [	// 条件属性相当于if...else...或switch...case语法
									"input.list.length > 0",    // 条件会以&&连接， 表达式中变量需要以"$."或"input."开头
									"input.users.length > 0"
								],
								"type": "function",
								"defination": function(input, output, done){	// 自定义函数会被MCDog封装到promise中，自定义函数体内不允许有setTimeout, setinterval, eval调用
									for(var i = 0, max = input.list.length; i < max; i++){
										for(var j = 0, inMax = input.users.length; j < inMax; j++){
											if(input.list[i].uid === input.users[j].id){
												input.list[i].username = input.users[j].name;	// 默认允许直接对上下文对象进行扩展
												break;
											}
										}
									}
                                                                        // 若想直接操作root上下文对象，请使用`$`变量，不过需要自行来处理属性undefined异常
									// input和output参数使用时避免对其进行重新赋值，以免数据丢失
									done();	// 必须回调该函数，否则会触发超时
								},
								"input": {
									"list": "$.output.listTask.data.list",	// 若jsonpath获取不到对应的值，则返回null
									"users": "output.userTask.data.users",
								}
							}
						}
				},
				{
					"name": "checkCodeTask",	// 任务名称在该工作流中必须唯一
					"type": "pass",
					"output": {	// 该类型的任务必须包含output定义
						"checkCode": "request.checkCode"
					}
				}
			]
		}
	],
	"output": {	// 工作流最外成定义的output将决定最终的响应数据，若不提供该属性，则会将上下文中的output节点下的全部数据返回
		"total": "output.totalTask.data.total",
		"list": "$.output.listTask.data.list.*"   // "$.output."开头的值会使用jsonpath，所以需要按照对应的语法来声明
	},
	"setting": {
		"timeout": 5000,	// 若该工作流没有默认配置，则使用MCDog提供的对一个设置
		"error": {	// 定义该工作流中所有任务的异常默认返回数据，若不设置，则将任务的异常结果原样输出
			"timout": 'xxxxxxxx'
			"default":'xxxxxxx'
		}
	}
}

```

原本计划将函数调用上下文对象结构依照DSL定义的层级进行逐一匹配，但在实际开发时发现，这样不仅会使开发成本增高，同样DSL编写时也会增加难度。最终决定将所有任务的返回值都简单的直接以任务名称为key挂载到`output`对象中。
这样做的弊端是将任务和任务之间的作用域隔离丢弃了，任何任务都可以修改任何其它任务的返回值。不过，目前我们暂时可以接受这样的情况。

### input & output

在dsl编写时，任务支持两种配置：input，output。从名字可以理解它们对应的用处，它们分别用来定义该任务的输入和输出。

首先需要注意的一点是，它们的值是支持jsonpath语法的。不过这有个前提：必须以`$.output.`开头，换句话说，你只能针对请求上下文对象的output属性进行jsonpath描述。这是为什么呢？因为请求上下文对象其实就是webserver在接受请求后为其创建的对象（MCDog基于KOA），而往往这个上下文对象并不是简单的json对象，所以jsonpath语法在很多时候可能都无法正常获取到数据。

而上下文对象中的output属性是MCDog创建并维护的，是一个简单的json对象，所以你可以尽情的使用jsonpath语法。

目前这么做，是因为考虑到使用场景，我们往往在客户端对请求参数进行处理，所以MCDog暂时不会对request进行特殊处理使其能支持jsonpath。而对于output对象，我们可以通过jsonpath对其进行筛选过滤，以达到避免返回冗余数据的目的。

### 自定义函数类型

目前，自定义函数体内不允许使用的函数有：

- function
- eval
- setTimeout
- setinterval
- require


### 超时

关于调用超时问题，分两种情况，对于Rest类型任务，MCDog会根据配DSL中定义的超时配置来进行设置（暂时没有提供最大值限制）。而对于自定义函数类型，MCDog一律按照最大执行时间不超过3秒中来设置。

### 并发异常

若两个并发任务，其中一个提前返回异常，另外一个是否应该不受影响的话题，我认为是一个哲学问题（嘿）。放在不同的场景下都有不同的答案，我并没有做最终的选择，而是把选择权交给了`Async`库，具体可以参考[相关文档](http://caolan.github.io/async/docs.html#applyEach)。


### 参考：

- [jsonpath](https://github.com/dchester/jsonpath)