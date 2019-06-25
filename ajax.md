    ts.ajax({
			url:'',
			method:'',
			timeout:4000,
			success(){},
			failure(){},
			ontimeout(){},
			start(){},
			loading(){},
			end(){}
		})

***

## 1.必填
### url
请求的地址，目前不支持跨域

### method
GET/POST,请求的方式。

## 2.选填
### async
不写这个属性默认异步请求
* true 为 异步
* false 为 同步
### timeout
不写这个属性默认6000ms超时后请求自动断开。
### success
是readystate == 4 && status == 200时的回调函数。这个函数也可以理解为 **请求成功** 的回调

    success(xhr){}//xhr中包含了请求到的内容
### failure
是readystate == 4 && status != 200时的回调函数。

    failure(xhr){}//xhr和success中的一样
### ontimeout
通过监听XMLHttpRequest对象的timeout事件，调用的函数。当请求超时时触发。（超时后会先调用failure，再调用这个函数）。
### start，loading，end
* start函数的返回值决定了，是否进行ajax请求。
* loading函数是在open后调用的
* end函数是在success或failure前调用，即使不写这两个函数end也会执行。也可以理解为在对请求成功或失败作出处理前调用。
