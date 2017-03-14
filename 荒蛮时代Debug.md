假如你创建了一个服务，它并没有按照你的预期运行，你该怎么调试呢？

MCDog并没有提供什么给力的工具，至少目前如此。

但，我们还是有方法来排查错误的，这里我们提供一个土鳖方案。

我们知道MCDog的服务解析后最终会生成可执行的js代码，并以`type_method_name_version_priority`命名规则来生成一个js文件，位置默认在`./compiled_services`下。

我们可以直接打开这个文件进行debug，不过需要一个“壳子”来执行代码，如下：

```javascript

let handler = require(__dirname + '/compiled_services/xxxxxxxx.js'); //这里提成对应的目标js文件

// 这里来模拟请求入参
let context = {
		request: {
			query:{
				id: 1
			},
			header:{}   // 一定要包含该属性
		},
		output: {}   // 一定要包含该属性
	};

handler(context, ()=>{
	console.log(context.output);
});

```