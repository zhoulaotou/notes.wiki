### 简述
ie8浏览器, 采用 ajaxSubmit 进行上传文件, 后台接口也需要特殊处理
### 引入js
```<script src="/static/plugin/jquery-1.11.3/jquery-form.js"></script>```
### 前端写法
```
<div>
	<form class="form-horizontal" method="post" id="general_table_form" enctype="multipart/form-data">
		<input id="file" type="general_table_file" name="file" multiple="multiple" required>
	</form>
</div>
```
### js方法
```
$("#general_table_file").change(function () {
	var options = {
		url: "/api/core/upload/uploads/generalTable/generalTable",  //同action
		type: 'post',
		dataType: 'json',
		beforeSend: function (xhr) {//请求之前
			// top.fileId = null
		},
		success: function (result) {

		},
		complete: function (xhr) {//请求完成
		},
		error: function (xhr, status, msg) {
		}
	};
	$("#general_table_form").ajaxSubmit(options);
});
```
### 返回值
