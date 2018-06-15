
window.onload = function(f){
		var url = "http://localhost:8900/file/downloadFileTest";
		var xhr = new XMLHttpRequest();
		xhr.open('POST', url, true);
		xhr.onload = function () {
			if (this.status === 200) {
				// 返回200
			   var blob = this.response;
			   var reader = new FileReader();
			   var objecturl =  window.URL.createObjectURL(blob);
			   PDFObject.embed(objecturl, "#example1");
			   reader.readAsDataURL(blob);    // 转换为base64，可以直接放入a表情href
			   reader.onload = function (e) {
				   //PDFObject.embed(e.target.result, "#example1");
			   }
			}
		};
		xhr.responseType = "blob";  
		xhr.send({});
	}