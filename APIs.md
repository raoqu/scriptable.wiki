* extensionAjaxPost
```javascript
extensionAjaxPost('http://127.0.0.1:8080/service/create_crawl', 
			JSON.stringify({
			    table: 'something',
			    data: ''
			}),
			function(d){
			    console.log('' + obj.name + ',' + d.success);
			}
		);
```