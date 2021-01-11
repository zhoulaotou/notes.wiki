### 简述
ie8浏览器, 采用 ajaxSubmit 进行上传文件, 后台接口也需要特殊处理
### 引入js
```<script src="/static/plugin/jquery-1.11.3/jquery-form.js"></script>```
### 前端写法
注意标签的id, 在JS方法中有对应的值
```
<div>
	<form class="form-horizontal" method="post" id="general_table_form" enctype="multipart/form-data">
		<input id="file" type="general_table_file" name="file" multiple="multiple" required>
	</form>
</div>
```
或使用封装好的标签
```
<@icol type="files" name="general_table" title="表格名称" required="true"/>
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
返回值为上传文件信息数组
```
{
	"code": 200,
	"data": [
		{
			"businesscode": "generalTable",
			"businessobjectid": "generalTable",
			"createcode": "admin",
			"createtime": 1610350360665,
			"createuser": "系统管理员",
			"filedirserverside": "/upload/common/generalTable/",
			"fileid": "1e133ac1cf8245cdaee94554ee99eade",
			"filename": "0.jpg",
			"filenameserverside": "20210111_1610350360557738",
			"filesize": "28916",
			"filetype": "image/jpeg"
		},
		{
			"businesscode": "generalTable",
			"businessobjectid": "generalTable",
			"createcode": "admin",
			"createtime": 1610350360780,
			"createuser": "系统管理员",
			"filedirserverside": "/upload/common/generalTable/",
			"fileid": "a78dcb51673445118a4b7d1eb0348412",
			"filename": "1.jpg",
			"filenameserverside": "20210111_1610350360757451",
			"filesize": "18384",
			"filetype": "image/jpeg"
		}
	],
	"odata": {},
	"success": true,
	"total": 0
}
```
### 接口方法
```
/**
     * 多文件上传
     * 由于 ie8 中 input 不支持 multiple, 最终仅支持ie8单文件上传, 多文件上传前端不支持
     * 返回上传文件信息集合
     * @param businesscode
     * @param businessobjectid
     * @param request
     * @return
     * @throws Exception
     */
    @RequestMapping(value = "uploads/{businesscode}/{businessobjectid}", consumes = "multipart/*", produces = "text/html;charset=utf-8")
    public Object uploads(@PathVariable String businesscode, @PathVariable String businessobjectid, MultipartHttpServletRequest request) throws Exception {
        MultiValueMap<String, MultipartFile> map = request.getMultiFileMap();
        List<MultipartFile> files = map.get("file");
        if (StringUtils.isBlank(businesscode) || StringUtils.isBlank(businessobjectid)) {
            return JSON.toJSONString(renderError("上传失败，请重试！"));
        }
        if (CollectionUtils.isEmpty(files)) {
            return JSON.toJSONString(renderError("请选择需要上传的文件！"));
        }
        if (files.size() > 5) {
            return JSON.toJSONString(renderError("仅可支持同时上传最大5个文件，请重新选择"));
        }
        for (MultipartFile file : files) {
            if (file == null) {
                return JSON.toJSONString(renderError("文件不存在，请重试"));
            }
            String fileName = file.getOriginalFilename();
            if (fileName == null) {
                return JSON.toJSONString(renderError("文件名错误，请重试！"));
            }
            fileName = fileName.substring(fileName.lastIndexOf("\\") + 1);
            String errorMsg = this.acceptFile(file, fileName, file.getContentType());
            if (errorMsg != null) {
                return JSON.toJSONString(renderError(errorMsg));
            }
        }
        List<UploadFileModel> uploadList = new ArrayList<>();
        for (MultipartFile file : files) {
            String myFileName = file.getOriginalFilename();
            myFileName = myFileName.substring(myFileName.lastIndexOf("\\") + 1);

            String fileName = this.generateRandomFileName(myFileName);

            String dir = this.findTargetFilesystemPath() + businesscode + File.separator;

            File targetDir = new File(dir);
            if (!targetDir.exists()) {
                targetDir.mkdirs();
            }
            File targetFile = new File(dir, fileName);
            try {
                file.transferTo(targetFile);
            } catch (Exception e) {
                e.printStackTrace();
                return JSON.toJSONString(renderError("上传文件失败！"));
            }
            UploadFileModel model = new UploadFileModel();
            model.setFileid(IdGenUtils.uuid());
            model.setFilename(myFileName);
            model.setFiletype(file.getContentType());
            model.setFilesize(StringUtils.toString(file.getSize()));
            model.setFilenameserverside(fileName.substring(0, fileName.lastIndexOf(".") == -1 ? 0 : fileName.lastIndexOf(".")));
            model.setFiledirserverside(this.getPath() + businesscode + this.WebSeparator);
            model.setBusinesscode(businesscode);
            model.setBusinessobjectid(businessobjectid);
            model.setCreatetime(new Date());
            model.setCreatecode(UserUtils.getUserModel().getUsercode());
            model.setCreateuser(UserUtils.getUserModel().getUserdesc());
            uploadFileService.insert(model);
            uploadList.add(model);
        }
        return JSON.toJSONString(renderSuccess(uploadList));
    }
```