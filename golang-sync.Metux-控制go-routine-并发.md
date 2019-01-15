```go
func TestMutexWithRoutine(t *testing.T) {
	var mutex sync.Mutex
	for i := 0; i < 10; i++ {
		go func(mutex *sync.Mutex, i int) {
			mutex.Lock()
			defer mutex.Unlock()
			fmt.Println("hello world with num: #", i)
			time.Sleep(1 * time.Second)
		}(&mutex, i)
	}
	time.Sleep(50 * time.Second)
}

```

以上代码，可以控制到每分钟打印一个`hello world`
需要注意的是，需要将`metux`的指针传递给`go routine`.