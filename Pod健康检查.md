## 两种健康检查方式

- LivenessProbe(存活探针)
LivenessPro支持一下三种实现方式
* 执行命令，通过命令的返回值来确定服务的健康状态（返回0表示Pod正常）
```yaml
apiVersion: v1
kind: kind: Pod
metadata:
  name: myapp
  labels:
    name: myapp
spec:
  containers:
  - name: myapp
    image: <Image>
    args:
    - /bin/sh
    - -c
    - echo ok > /tmp/health; sleep 30; rm -rf /tmp/health; sleep 600
    livenessProbe:
      exec:
        command:
          - cat
          - /tmp/health
      initialDelaySeconds: 15 
      timeoutSeconds: 1
      periodSeconds: 5

```

该配置文件给Pod配置了一个容器。periodSeconds 规定kubelet要每隔5秒执行一次livenessProbe。 initialDelaySeconds 告诉kubelet在第一次执行probe之前要的等待15秒钟。探针检测命令是在容器中执行 cat /tmp/health命令。如果命令执行成功，将返回0，kubelet就会认为该容器是活着的并且很健康。如果返回非0值，kubelet就会杀掉这个容器并重启它。

**容器启动时，执行该命令：**

```
/bin/sh -c "echo ok > /tmp/health; sleep 30; rm -rf /tmp/health; sleep 600"
```

在容器生命的最初30秒内有一个 /tmp/health 文件，在这30秒内 cat /tmp/health命令会返回一个成功的返回码。30秒后， cat /tmp/health将返回失败的返回码，测试kublet则会认为当前Pod会更改Pod的状态。

**查看Pod中的事件**
```
kubectl get pod liveness-exec
```

* 建立TCP链接服务（能正常建立TCP服务链接表示Pod正常）
```yaml
apiVersion: v1
kind:kind: Pod
metadata:
  name: myapp
  labels:
    name: myapp
spec:
  containers:
  - name: nginx
    image: nginx
    ports:
      - containerPort: 80
    livenessProbe:
      tcpSocket:
        port: 80
      initialDelaySeconds: 30
      timeoutSeconds: 1
      periodSeconds: 3

```

该配置会让kubelet尝试在指定端口上打开容器的TCP套接字。 如果可以建立连接，容器被认为是健康的，如果不能就认为是失败的。TCP检查的配置与HTTP检查非常相似。容器启动后30秒钟，kubelet将运行第一个liveness probe，kubelet会尝试连接到goproxy容器上的8080端口。如果liveness probe失败，容器将重新启动。

* HTTP Service（通过容器IP、Port、路由信息调用GET请求）
```yaml
apiVersion: v1
kind: kind: Pod
metadata:
  name: myapp
  labels:
    name: myapp
spec:
  containers:
  - name: myapp
    image: nginx
    ports:
      - containerPort: 80
    livenessProbe:
      httpGet:
        path: /_status/healthz
        port: 80
      initialDelaySeconds: 30
      timeoutSeconds: 1
      periodSeconds: 3

```

该配置文件创建一个nginx容器，livenessProbe 指定kubelete需要每隔3秒执行一次livenessProbe。initialDelaySeconds 指定kubelet在该执行第一次探测之前需要等待30秒钟。该探针将向容器中的server的80端口发送一个HTTP GET请求。如果server的`/_status/healthz`路径的handler返回一个成功的返回码，kubelet就会认定该容器是活着的并且很健康。如果返回失败的返回码，kubelet将杀掉该容器并重启它。任何大于200小于400的返回码都会认定是成功的返回码。其他返回码都会被认为是失败的返回码。

**对于上面这三种检测存活的方式都需要指定`initialDelaySeconds`和`timeoutSeconds`两个参数**

- ReadinessProbe（就绪探针）

> 如果在应用程序可能需要在启动期间加载大量数据或配置文件，应用程序暂时无法对外部流量提供服务。在这种情况下，你不想杀死应用程序，但你也不想发送请求。 Kubernetes提供了readiness probe来检测和减轻这些情况。 Pod中的容器可以报告自己还没有准备，不能处理Kubernetes服务发送过来的流量。

```
apiVersion: v1
kind: kind: Pod
metadata:
  name: myapp
  labels:
    name: myapp
spec:
  containers:
  - name: myapp
    image: nginx
    args:
    - /bin/sh
    - -c
    - echo ok > /tmp/health; sleep 30; rm /tmp/health; sleep 600
    readinessProbe:
      exec:
        command:
          - cat
          - /tmp/health
      initialDelaySeconds: 15
      timeoutSeconds: 1
      periodSeconds: 5
```


## 更多参数

Probe中有很多精确和详细的配置，通过它们你能准确的控制liveness和readiness检查：

- initialDelaySeconds：容器启动后第一次执行探测是需要等待多少秒。
- periodSeconds：执行探测的频率。默认是10秒，最小1秒。
- timeoutSeconds：探测超时时间。默认1秒，最小1秒。
- successThreshold：探测失败后，最少连续探测成功多少次才被认定为成功。默认是1。对于liveness必须是1。最小值是1。
- failureThreshold：探测成功后，最少连续探测失败多少次才被认定为失败。默认是3。最小值是1。

**HTTP probe中可以给 httpGet设置其他配置项：**

- host：连接的主机名，默认连接到pod的IP。你可能想在http header中设置”Host”而不是使用IP。
- scheme：连接使用的schema，默认HTTP。
- path: 访问的HTTP server的path。
- httpHeaders：自定义请求的header。HTTP运行重复的header。
- port：访问的容器的端口名字或者端口号。端口号必须介于1和65525之间。


## 参考资料
1. Kubernetes 权威指南
2. https://github.com/rootsongjc/kubernetes-handbook/blob/master/guide/configure-liveness-readiness-probes.md