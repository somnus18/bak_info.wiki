### 编码字符
    var code = window.btoa('hello,world');   // aGVsbG8sd29ybGQ=

### 解码字符
    window.atob(code);   // 'hello,world';

### H5上传base64图片格式
    解码base64字符串  window.atob(base64.split(',')[1]);
