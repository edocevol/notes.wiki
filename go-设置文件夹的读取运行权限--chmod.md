- MkdirAll： 根据路径创建文件夹，并设置给定的mode
- Chmod: 更改文件的读取权限

```go
func TestChangeFileMod(t *testing.T) {
	paths := []string{
		"cache",
		filepath.Join("cache", "src"),
		filepath.Join("cache", "info"),
	}

	for _, l := range paths {
		err := os.Chmod(filepath.Join(path.Basepath(), l), 0755)
		if err != nil {
			t.Error("chmod file error")
		}
	}
}
```



![改变的结果](http://cdn.wanqing520.cn/blog/1547536578813.png)