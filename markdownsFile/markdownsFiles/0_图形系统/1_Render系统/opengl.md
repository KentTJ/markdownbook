# 目录

#  3D 性能测试 ：GLmark2 

编译： https://www.cnblogs.com/xiaomawo/p/17984783


# 3D 基础
粒子系统
骨骼系统
蒙皮系统

光照系统

法向贴图 ---->  平面  到   立体文理（包括光照）
      1、局限:本质仍然是平面，所以从侧面的角度，就完全变成平面了
      2、纯色+光影。。。非纯色+光影呢？


# 环境搭建

## 运行opengl的环境

clion：    [【OpenGL】Clion配置](https://blog.csdn.net/weixin_62264287/article/details/134716198 )  -------->没试过

VsCode：    [VsCode下配置OpenGL开发环境](https://www.bilibili.com/video/BV1BX4y1g7R6/?spm_id_from=333.337.search-card.all.click&vd_source=3eebd10b94a8a76eaf4b78bee8f23884       )

AS： 直接使用AS，调用NDK接口



## 实时预览shader(GLSL)的环境

vscode安装插件：

> GLSL：用来编译
>
> glsl-canvas：用来显示



```
// test.frag
precision mediump float;

void main()
{
    vec3 color = vec3(1,0,0);
    gl_FragColor = vec4(color, 1);
}
```

------------>  运行： ctrl + shift + P ，搜索 show  glslcanvas

[参考](https://www.bilibili.com/video/BV1LV411b7uE?p=1&spm_id_from=pageDriver&vd_source=3eebd10b94a8a76eaf4b78bee8f23884)



## 机器环境确认

EGL有1.0、1.1、1.2、1.3、1.4这几个版本，Android中使用的是1.4，EGL提供了查询版本的API，以下为Android中例子：

[具体见](https://www.bilibili.com/video/BV1LV411b7uE?p=1&spm_id_from=pageDriver&vd_source=3eebd10b94a8a76eaf4b78bee8f23884)





# 基本概念

## OpenGL ES 与 OpenGL 关系

![img](opengl.assets/10bf527f3e7b4293dfaf57333cda9e8c.png)

**子集关系：**

>   ~~OpenGL ES 是 OpenGL 的**子集**（删除了一些**低效能的操作方式**）~~

## 图形渲染管线（Graphics Pipeline）

一个输送<font color='red'>管道</font>: 图形数据 到 屏幕过程

作用：

> 1、平面化：将3D坐标 ------> 2D坐标
>
> 2、光栅化：2D坐标  ------>  像素(实际的有颜色的)

注意：坐标是精准表达

渲染管线流程：

> ![img](opengl.assets/pipeline.png)
>
> ~~[图片来源](https://learnopengl-cn.github.io/01%20Getting%20started/04%20Hello%20Triangle/)~~

数据流：

>   ![image-20240326011116467](opengl.assets/image-20240326011116467.png)
>

（1）建模型（比如兔子）： 顶点数据  +   面数据  ~~三角形面数据（面1基于点：点1 点3  点5）~~  

（2）序列化为数组[] int = {1,5，........}

   必然有：~~(3) 序列化的东西跨越到GPU~~

   （4）存到GPU的VBO（<font color='red'>一块buffer</font>）上

```
unsigned int VBO;
glGenBuffers(1, &VBO);
```

（5）VBO中的数据，反序列化为结构数据，VAO： 顶点数据  + 面数据 

  ----------------->  即兔子模型

（6）VAO中，顶点数据 -------------> 灌入，即vertext



# 一些接口/效果

## window

创建window（对于安卓，不需要）

[参考](https://www.youtube.com/watch?v=ZoXqI2gOugs&list=PL0luF_aDUOooIB56NOFVTS4ahMzBHS_6z&index=2)



## Triangle



## 安卓openGLE接口

[湖广午王OpenGLES系列](http://blog.csdn.net/junzia/article/category/6462864)

[一篇搞懂OpenGL中的着色器和如何使用](https://blog.csdn.net/CodeWorld1999/article/details/134863461)



# 着色器shader



## 0层纵向流程

![shader](opengl.assets/shader.png)

![shader_2](opengl.assets/shader2.jpg)

[图来源](https://zhpower.github.io/blog/jekyll/2003-08-20-OpenGL_misc.html#:~:text=Copy-,shader,-%E5%88%9D%E5%A7%8B%E5%8C%96)



## 输入

![image-20240327014627804](opengl.assets/image-20240327014627804.png)

[图来源](https://youtu.be/AL3W2JfVVgw?list=PL0luF_aDUOooIB56NOFVTS4ahMzBHS_6z&t=441)



输入来源：

1、GPU可以从voa中挖数据（比如 从顶点数据中直接接收输入）

> layout (location = 0)  -------> 0顶点的位置
>
> layout (location = 0) in vec3 aPos;  ---->  赋值给aPos

2、从CPU获取（比如时间），uniform 通道：

> （1） uniform 全局唯一
>
> （2） 是更新一个uniform之前你必须先使用程序（调用glUseProgram)： glUseProgram(shaderProgram);

3、前面的shader的输出，可以作为后面shader的输入。比如：



## 输出：

片段着色器，必然有一个vec4颜色输出变量，作为最终颜色（RGBA）

推论：自然，这个颜色赋值，很可能计算于顶点着色器，最后传给片段着色器



[一篇搞懂OpenGL中的着色器和如何使用](https://blog.csdn.net/CodeWorld1999/article/details/134863461)









## 片元着色器  输入输出图：



>   ![img](opengl.assets/20200325214115433.png)
>
>   [图来源](https://blog.csdn.net/wudexiaoade2008/article/details/105105364#:~:text=简要说明了-,片元着色器涉及的输入输出参数,-。)

输入: 片元坐标texCoord、纹理数据iChannel0

输出：gl_FragColor



## shader 变量类型

参考：[着色器详解](https://www.cnblogs.com/keguniang/p/9873052.html)

1、uniform  （自然，全局统一）： 数据流： cpp（CPU） < ------------> shader

>   [使用参考](https://www.cnblogs.com/keguniang/p/9873052.html#:~:text=vertexColorLocation%20%3D%20glGetUniformLocation)

2、attribute变量

3、varying ：  数据流： vertex  shader <----> fragment  shader

4、in/out





# 纹理（即贴图）

## 抛开代码，纹理来源

Texture ------> 另一个翻译更贴切：贴图

> 把一个已有的图，贴到模型上

来源：

>   1、从现有的buffer内获取的（比如应用传过来的dma、shm等等） --------> 关键代码：见下
>
>   2、从图片（jpg）

**本质：**

>   <font color='red'>拾取图片颜色，</font>将颜色值赋值给 `fragColor` 输出

## 主要 ---- cpu侧（cpp侧）构造纹理

### 0层

**见《wl_surface_commit 大纲》，有各种详细代码**

### 已有shm构造纹理 --------- glTexImage2D

已有的代码参考：

```java
unsigned int texture;
glGenTextures(1, &texture);
glBindTexture(GL_TEXTURE_2D, texture);

glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB, width, height, 0, GL_RGB, GL_UNSIGNED_BYTE, data);
--------------> 当前绑定的纹理对象texture就会被附加上纹理图像data
```

cpp 侧应用纹理：

> 新增纹理坐标------即截取：
>
> ```java
> float vertices[] = {
> //     ---- 位置 ----       ---- 颜色 ----     - 纹理坐标 -
>   0.5f,  0.5f, 0.0f,   1.0f, 0.0f, 0.0f,   1.0f, 1.0f,   // 右上
>   0.5f, -0.5f, 0.0f,   0.0f, 1.0f, 0.0f,   1.0f, 0.0f,   // 右下
>  -0.5f, -0.5f, 0.0f,   0.0f, 0.0f, 1.0f,   0.0f, 0.0f,   // 左下
>  -0.5f,  0.5f, 0.0f,   1.0f, 1.0f, 0.0f,   0.0f, 1.0f    // 左上
> };
> 
> 注意：行数 = 顶点数量！！！！！！
> ```
>
> 告诉OpenGL新的顶点格式（**顶点属性**）：
>
> ```java
> glVertexAttribPointer(2, 2, GL_FLOAT, GL_FALSE, 8 * sizeof(float), (void*)(6 * sizeof(float)));
> glEnableVertexAttribArray(2);
> ```



TODO: color 与 texture，一般情况下，只有一个！！！！！！

>   -<font color='red'>color代表着画图，texture是贴图</font>



-<font color='red'>**glTexImage2D详解：**</font>

>   who：cpu端执行、驱动执行  -------->   **消耗CPU，性能开销大** 
>
>   ​           ---------> 推论：必然是一个同步操作，等待CPU操作完，GPU才.........
>
>   作用： **内存copy： 将 CPU 内存中的图像数据加载并定义到 GPU 内存中的一个二维纹理对象上**
>
>   >   具体：（1）**分配和初始化** 一个 GPU 纹理对象------**GPU内存**
>   >
>   >   ​              (2)  内存copy
>   >
>   >   当 data = NULL的时候，仅做了（1）
>
>   <font color='red'>存在内存copy的根本原因：</font>  系统内存（比如shm），无法让GPU直接使用
>
>   必然推论：图形领域，**应该避免 glTexImage2D使用**
>
>   **与之相反的操作**（GPU内存-->CPU内存）：glreadpixels



### 已有dma 构造纹理 --------- glEGLImageTargetTexture2DOES

法一(同shm)：~~mmap获取内存地址，直接读取为image  （<font color='red'>同shm， 存在copy</font>）~~

法二：dma import ---->  EGLImage 对象 ---->关联到 texture对象上： <font color='red'>0 copy</font>

已有的代码参考：TODO

```java

```



-<font color='red'>**glEGLImageTargetTexture2DOES详解：**</font>

>   dma import ----> EGL的EGLImage 对象 ---->关联到opengl的 texture对象
>
>   优势：**0 copy**
>
>   <font color='red'>0 copy的根本原因：dma，打通了各个进程和各个硬件（CPU、GPU、NPU）</font>
>
>   ​                              ------------><font color='red'> dma</font>在整个系统内都不需要copy。<font color='red'>是整个系统的硬通货</font>



### ~~jpg、png构造纹理~~（与shm完全一样）

加载纹理到 内存，成为pixels：

```java
// 使用 stb_image.h
int width, height, nrChannels;
unsigned char *data = stbi_load("container.jpg", &width, &height, &nrChannels, 0);
```

```java
//中间验证验证：

打印前50个pixel
for (size_t i = 0; i< 50; i++) { cout << (int)data[i] << endl; }
```



**创建纹理，同shm**：~~glTexImage2D~~











RGB: 三个Channel，比如（0,122，144）

alpha：第四通道





## GPU侧（glsl侧）接收纹理

顶点着色器新增：

```java
#version 330 
....................
layout (location = 2) in vec2 aTexCoord;

out vec2 TexCoord;


void main()
{
   ....................
    TexCoord = aTexCoord;
}
```

把TexCoord输入给片段着色器：

```java
#version 330 core
............

................
in vec2 TexCoord;

uniform sampler2D ourTexture; // 【】cpp侧赋值 采样器

void main()
{
    FragColor = texture(ourTexture, TexCoord);
                        采样器         纹理坐标
}
```



【】cpp侧赋值 采样器ourTexture：-----> TODO

```java
glBindTexture(GL_TEXTURE_2D, texture);
glBindVertexArray(VAO);
glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, 0);
```





TODO：

[为什么`sampler2D`变量是个uniform，我们却不用glUniform给它赋值](https://learnopengl-cn.github.io/01%20Getting%20started/06%20Textures/#_8:~:text=%E4%B8%BA%E4%BB%80%E4%B9%88sampler2D%E5%8F%98%E9%87%8F%E6%98%AF%E4%B8%AAuniform%EF%BC%8C%E6%88%91%E4%BB%AC%E5%8D%B4%E4%B8%8D%E7%94%A8glUniform%E7%BB%99%E5%AE%83%E8%B5%8B%E5%80%BC)

## 混合色 TODO：



```java
纹理颜色*顶点颜色
```









## 顶点坐标 & 纹理坐标





## 图片过大----截取一部分图片-----纹理坐标

以左下角为（0,0）

**采样**，即截取出三角形贴图： ----------> [用纹理坐标截取](https://learnopengl-cn.github.io/01 Getting started/06 Textures/#_1:~:text=的插值。-,纹理坐标,-看起来就像这样)   

```java
 float texCoords[] = {
     0.0f, 0.0f, // 左下角
     1.0f, 0.0f, // 右下角
     0.5f, 1.0f  // 上中
 };
```

-----------> 这里本质上截取了三个点，[内部插值](https://learnopengl-cn.github.io/01 Getting started/06 Textures/#_1:~:text=解释非常宽松，-,它可以采用几种不同的插值方式,-。所以我们需要)







## 图片过小，不足以覆盖模型------- 延拓

GL_REPEAT      重复贴图

GL_CLAMP_TO_EDGE   超出部分，拉伸

GL_CLAMP_TO_BORDER   超出的坐标为用户指定的边缘颜色。

## 纹理过滤------没懂

https://youtu.be/mZM15IKuNWY?list=PL0luF_aDUOooIB56NOFVTS4ahMzBHS_6z&t=1341



## 纹理不要多次申请 & 资源释放 -------> TODO

[参考](https://zhpower.github.io/blog/jekyll/2003-08-20-OpenGL_misc.html#%E8%B5%84%E6%BA%90%E9%87%8A%E6%94%BE:~:text=%E4%BD%BF%E7%94%A8%E6%AD%A4%E5%8F%98%E9%87%8F%E3%80%82-,%E8%B5%84%E6%BA%90%E9%87%8A%E6%94%BE,-dmabuf%E8%B5%84%E6%BA%90%E9%87%8A%E6%94%BE)











# Opengl 课程



## OpenGL课程

第9章

https://youtu.be/DVvDd_acJoQ?list=PL0luF_aDUOooIB56NOFVTS4ahMzBHS_6z&t=1158     图没看得懂

补充：uniform

换图：https://youtu.be/AxrrrI6hzKw?list=PL0luF_aDUOooIB56NOFVTS4ahMzBHS_6z&t=27

## 时间上变化

见 HOM

```java
 cpp内：
 int vertexColorLocation = glGetUniformLocation(g_programObject, "ourColor"); // 获取 glsl内 "ourColor"字段位置
 glUseProgram(g_programObject);
 glUniform4f(vertexColorLocation, 0.0f, greenValue, 0.0f, 1.0f); // cpp侧设置值
```

[andriod_cpp_openGL-Demo/app/src/main/cpp/RendererJNI.cpp at master · KentTJ/andriod_cpp_openGL-Demo (github.com)](https://github.com/KentTJ/andriod_cpp_openGL-Demo/blob/master/app/src/main/cpp/RendererJNI.cpp)

## 空间上变化

空间上，色彩默认是插值的（光栅化阶段）：

> 顶点颜色值不一样：渐变色插值
>
> 顶点颜色值一样：也是插值，插值结果都是一样颜色

-------------------> TODO: 从这个角度来：

> 两个 glsl文件，只是提供了  顶点的location + 顶点的color？？？？？？？？？？？？？？？？并没有提供中间点？？？

vs.glsl：

```java
 #version 300 es

 layout(location = 0) in vec3 position;  // 挖值
 layout(location = 1) in vec3 acolor;  // 挖值
 
 out vec3 vertexcolor;

 void main()
 {
     gl_Position = vec4(position.x, position.y, position.z, 1.0);
     vertexcolor = acolor;
 }
```

fs.glsl：

```java
 #version 300 es

 precision mediump float;
 
 // add by kent
 in vec3 vertexcolor;
 
 out vec4 fragColor;
 

 void main()
 {
     // fragColor = vec4(1.0, 0.0, 0.0, 1.0);
     // add by kent
     fragColor = vec4(vertexcolor.x, vertexcolor.y, vertexcolor.z, 1.0);
 }
```

RendererJNI.cpp：

```java
 JNIEXPORT void JNICALL Java_opengl_panjq_com_opengl_1demo_RendererJNI_glesRender
   (JNIEnv *pEnv, jobject obj){
 //    GLfloat vVertices[] = {  0.0f,  0.5f, 0.0f,
 //                             -0.5f, -0.5f, 0.0f,
 //                             0.5f, -0.5f, 0.0f
 //    };
 
     // cg modify
     GLfloat vVertices[] = {
             // 位置(x,y,z)           // 颜色（RGB）
             0.5f, -0.5f, 0.0f,   1.0f, 0.0f, 0.0f,   // 右下
             -0.5f, -0.5f, 0.0f,  0.0f, 1.0f, 0.0f,   // 左下
             0.0f,  0.5f, 0.0f,   0.0f, 0.0f, 1.0f    // 顶部
     };
 
     // Set the viewport
     glViewport ( 0, 0, g_width, g_height );
 
     // Clear the color buffer
     glClear ( GL_COLOR_BUFFER_BIT );
 
     // Use the program object
     glUseProgram ( g_programObject );
 
     // -------------------modify by kent------------------------------
     //  Load the vertex data ------> to glsl
     // location data------define location index = 0
     glVertexAttribPointer ( 0, 3, GL_FLOAT, GL_FALSE,  6 * sizeof(float),  vVertices);
          // ---------> para解释： index 是定义出来的协议，glsl中会用
          //                      size  是location数据的数据大小
          //                      type  .............
          //                      stride  步长：下一个location的跨度：6*float数据大小
          //                      pointer 偏移量：颜色属性是有偏移量的 6*float数据大小
     glEnableVertexAttribArray ( 0 );
 
     // color data------define index = 1
     float* pVertices = &vVertices[0]; // 获取数组的起始地址
     pVertices += 3; // 移动到第四个元素的位置
     glVertexAttribPointer ( 1, 3, GL_FLOAT, GL_FALSE,  6 * sizeof(float),    pVertices );
     glEnableVertexAttribArray ( 1 );
     / -------------------modify by kent------------------------------
 
     glDrawArrays ( GL_TRIANGLES, 0, 3 );
 }
```

效果：

<img src="opengl.assets/shaders3.png" alt="img" style="zoom:33%;" />









## EGL操作

###  清除GPU缓冲区buffer -------glClear & glClearColor



#### 功能之  <font color='red'>按照区域clear：</font>

```java
// add by kent
glScissor(0, 0, 800, 400);  //  限制的区域
glEnable(GL_SCISSOR_TEST);

// add by kent
glClearColor(0.0, 0.0, 0.0, 0.0);
glClear(GL_COLOR_BUFFER_BIT);

// add by kent
glDisable(GL_SCISSOR_TEST);  //  解除限制



// add by kent
glScissor(800, 200, 800, 400); 
glEnable(GL_SCISSOR_TEST);

// add by kent
glClearColor(0.0, 0.0, 0.0, 0.0);
glClear(GL_COLOR_BUFFER_BIT);

// add by kent
glDisable(GL_SCISSOR_TEST);
```



效果：

>   ![image-20240811215751573](opengl.assets/image-20240811215751573.png)

### eglMakeCurrent

[OpenGL ES EGL eglMakeCurrent-CSDN博客](https://blog.csdn.net/ZhaDeNianQu/article/details/127412561)             ------------------>  非常详细，系列文章



与线程绑定

TODO: 多个**`EGLContext`**

**具体例子，**见 《eglMakeCurrent 绑定、创造环境（为后续gl操作）》







### **顶点的属性值**（位置、颜色、纹理坐标）传递 给 **顶点shader**：

>   EGL内指定:
>
>   ```java
>    // position: 顶点位置    指定了index = 0一组数据
>   glVertexAttribPointer(0, 2, GL_FLOAT, GL_FALSE, 4 * sizeof *v, &v[0]); // 在这里给定顶点数据！！！
>   // texcoord: 纹理坐标
>   glVertexAttribPointer(1, 2, GL_FLOAT, GL_FALSE, 4 * sizeof *v, &v[2]);
>   ```
>
>   与shader的对应：
>
>   >    EGL内再次指定 : **index = 0 与  shader里 "position"绑定**
>   >
>   >   ```java
>   >   glBindAttribLocation(shader->program, 0, "position");
>   >   glBindAttribLocation(shader->program, 1, "texcoord");
>   >   ```
>   >
>   >   或者
>   >
>   >   ```java
>   >   // 在shader内绑定 location = 0 与  position
>   >   layout(location = 0) in vec3 position;  // 挖值
>   >   layout(location = 1) in vec3 acolor;  // 挖值
>   >   ```
>
>   参考：[opengl学习glBindAttribLocation-CSDN博客](https://blog.csdn.net/hyl999/article/details/133639798)



### eglSwapBuffers

[eglSwapBuffers详解-CSDN博客](https://blog.csdn.net/happy19850920/article/details/50773875?spm=1001.2014.3001.5502)



一句话总结，多态：

>   ---<font color='red'>初始化的context（display不一样），eglswap的实现不一样</font>



#### 具体，字典

`eglSwapBuffers` 想象成面向对象编程中的一个 **Virtual Function（虚函数）**。它的具体行为（Implementation），完全取决于程序在 `eglGetDisplay()` 时注入的 **Context（上下文环境）**。

```java
[ Client (App, e.g., 浏览器/Flutter) ]           [ Compositor (Weston) ]
                     |                                            |
      1. 传入 wl_display (Wayland 协议句柄)           1. 传入 gbm_device (底层裸设备句柄)
                     |                                            |
                     v                                            v
======================================================================================
||                           EGL 统一接口层 (The Interface)                           ||
||                              eglSwapBuffers()                                    ||
======================================================================================
                                     |
                          (Mesa 驱动内部的多态路由机制)
                                     |
             +-----------------------+-----------------------+
             |                                               |
             v                                               v
  [ Platform: Wayland (实现 A) ]                  [ Platform: GBM/DRM (实现 B) ]
  (底层实例如: dri2_wl_swap_buffers)               (底层实例如: dri2_drm_swap_buffers)
             |                                               |
             |                                               |
  +----------+----------+                         +----------+----------+
  | 1. 触发 GPU 渲染管线  |                         | 1. 触发 GPU 渲染管线  |
  | 2. 推进 Buffer 队列   |                         | 2. 推进 Buffer 队列   |
  |---------------------|                         |---------------------|
  | 3. 隐式组装 wl_buffer |                         | 3. (无附加操作，直接返回)|
  | 4. 隐式调用           |                         | 4. 留下写好的 Back Buffer|
  |    wl_surface_commit|                         |    等待被 Weston 提取  |
  | 5. 通过 Socket 发送   |                         |                       |
  +---------------------+                         +---------------------+
             |                                               |
             v                                               v
    [ 跨进程通信 (IPC) ]                             [ 留在本进程内存池 ]
  (将绘制结果交接给 Weston)                (等待后续 weston调用 drmModeAtomicCommit 上屏)
```

`eglSwapBuffers` 表面上是一个统一的 API 函数，但在底层，它其实是一个“虚函数”（函数指针）。它到底执行什么逻辑，完全取决于**程序在初始化 EGL 时，选择了哪个“平台环境”（Platform）**。

分歧点：初始化的那一刻 (`eglGetDisplay`)：

>   决定 `eglSwapBuffers` 命运的，根本不是绘制结束的时候，而是**在程序刚启动、初始化 EGL 环境的时候。**
>
>   -   **Client (App) 侧的初始化：** 当 App 启动时，它会把 Wayland 的显示句柄传给 EGL： `eglGetDisplay((EGLNativeDisplayType) wl_display)` Mesa 驱动一看：“哦，你传进来的 Native Display 是个 Wayland Display。” 于是，Mesa 在内部加载了 `platform_wayland` 后台。在这个后台的实现里，Mesa 把 `eglSwapBuffers` 这个函数指针，偷偷绑定到了一个包含了 `wl_surface_commit` 逻辑的内部函数上。
>   -   **Weston (Compositor) 侧的初始化：** 当 Weston 启动时，它是直接跟底层硬件打交道的，它会把 GBM（Generic Buffer Manager）的设备句柄传给 EGL： `eglGetDisplay((EGLNativeDisplayType) gbm_device)` Mesa 驱动一看：“哦，老大来了，Native Display 是底层 GBM 裸设备。” 于是，Mesa 加载了 `platform_drm/gbm` 后台。在这个后台里，`eglSwapBuffers` 被绑定到了一个非常纯粹的函数上——只做 GPU 渲染管线的 Flush 和前后 Buffer 队列指针的推移。



注：flutter应用走的左边，具体实现在：
platform/linux_embedded/surface/elinux_egl_surface.cc



### 优化之限制局部区域的操作 glScissors

glScissors是OpenGL中的一个函数，用于定义一个矩形区域，只有在该区域内的像素才会被绘制。



[参考](https://cloud.tencent.com/developer/information/OpenGL%20glScissors%E5%9D%90%E6%A0%87%E7%B3%BB%E7%9A%84%E4%B8%AD%E5%BF%83-ask)

**glScissors  ------限制局部，操作比如：**

>   限制gldraw
>
>   限制 glClear







局部clear：

>   ```java
>   // add by kent
>   glScissor(0, 0, 800, 400);  //  限制的区域
>   glEnable(GL_SCISSOR_TEST);
>   
>   // add by kent
>   glClearColor(0.0, 0.0, 0.0, 0.0);
>   glClear(GL_COLOR_BUFFER_BIT);
>   
>   // add by kent
>   glDisable(GL_SCISSOR_TEST);  //  解除限制
>   ```
>
>   
>
>   >   ![image-20240811215751573](opengl.assets/image-20240811215751573.png)





### glPixelStorei  TODO

https://blog.csdn.net/weixin_38432324/article/details/135251289



### 捞取实时图片：glReadpixels 从缓冲区里







### glDrawArrays(GL_TRIANGLE_FAN, 0, 3);



https://blog.csdn.net/code09/article/details/41377847   绘制三角形序列的三种方式 ：GL_TRIANGLES、GL_TRIANGLE_STRIP和GL_TRIANGLE_FAN

>   ![img](opengl.assets/35a15308288155090ab0eb8576e1468e.jpeg)



## 内建变量

大全 ： [GLSL内置变量和内置函数](https://blog.csdn.net/danshiming/article/details/131511445)

[内建函数集合](https://blog.csdn.net/hgl868/article/details/7876257)

[内建函数的图像解释](https://blog.csdn.net/a_codecat/article/details/127469057)

### gl_FragCoord

参考：shader着色器变量gl_FragCoord 的含义

>   openGL默认以左下为原点!
>
>   原点并非(0, 0)而是(0.5, 0.5)  !!!      ----> 则： 若viewport范围 为(0, 0, 2560, 1440)时， x, y 的取值范围就为(0.5, 0.5, 2559.5, 1439.5)；

## ~~glsl内建函数~~  --------字典

大全 ： GLSL内置变量和内置函数

### 插值函数 mix

genType mix (genType x, genType y, float a)

----------> 返回线性混合的x和y，如：x⋅(1−a)+y⋅a。

### 台阶函数step(a, x)

0到1的台阶（如果 x<a，返回 0；否则，返回 1）

图：

### 距离函数distance

判断两个vec的距离 distance(color1.rgb, color2.rgb) < 0.05

### clamp

genType clamp (genType x, genType minVal, genType maxVal) genType clamp (genType x, float minVal, float maxVal)

clamp翻译为夹具，clamp实际上是获得三个参数中大小处在中间的那个值

###   abs

比如： vec2  abs(vec2 x)，即向量  向  第一象限

![img](opengl.assets/7fd5cc66fa1e4e6a9f99329e3821d6ff.png)

[图来源](https://blog.csdn.net/a_codecat/article/details/127469057#:~:text=abs(vec3 x)-,vec4 abs(vec4 x),-sign)

### 台阶step

y = step(0.5, x)

![img](opengl.assets/87b15eb7d9eb4a6cbdf2a36d52797fe9.png)

### smoothstep

y = smoothstep(0.0,1.0,x);

**作用：将step的突变，优化成渐变**  ------->  用于抗锯齿

![img](opengl.assets/2ffd0d5428874b2cb37f753ee21b2e7d.png)

### smoothstep 和自定义的 linearstep

参数意义相同，<font color='red'>完全可以等价替换</font>







## 补充： Texture ------> 另一个翻译更贴切：贴图

**纹理即贴图！！！！！！！！！！**

## 混合 & 透明

[混合 - LearnOpenGL CN (learnopengl-cn.github.io)](https://learnopengl-cn.github.io/04 Advanced OpenGL/03 Blending/)

[第十课：透明 (opengl-tutorial.org)](https://www.opengl-tutorial.org/cn/intermediate-tutorials/tutorial-10-transparency/)



## 抗锯齿

### 锯齿产生的根源

TODO:

根源：

>   连续 ------> 离散造成的 (即： 光栅器将顶点数据转化为片段)

注意：不是屏幕分辨率造成的，**分辨率造成的锯齿很小！！！**

### 如何抗锯齿

参考：

>   Shadertoy 的坐标转换 - 知乎 ([zhihu.com](http://zhihu.com))
>
>   [A Simple Circle (shadertoy.com)](https://www.shadertoy.com/view/XsjGDt)
>
>   [抗锯齿实现](https://juejin.cn/post/7060050476238110750)   
>
>   [抗锯齿](https://learnopengl-cn.github.io/04 Advanced OpenGL/11 Anti Aliasing/)

抗锯齿的**思想：**

>   1、在边缘预留一段缓冲区间
>
>   2、在区间内**渐变**（颜色、透明度）

根据**渐变策略**的不同：

1、多重采样(MSAA)：一个像素，多点采样，求平均？   [缓冲区间内多重采样，计算缓冲区内颜色值](https://learnopengl-cn.github.io/04 Advanced OpenGL/11 Anti Aliasing/#:~:text=子做之后，-,颜色缓冲中所有的图元边缘将会,-产生一种更)

![img](opengl.assets/anti_aliasing_rasterization_samples_filled.png)

[图：](https://learnopengl-cn.github.io/04 Advanced OpenGL/11 Anti Aliasing/#:~:text=三角形填充颜色，-,就能得到以下的效果：,-对于每个)

具体代码：

```java
glfwWindowHint2
glEnable(GL_MULTISAMPLE);
```

2、............

3、自定义抗锯齿算法：smoothstep、自制smoothstep函数、自制linearstep函数

有锯齿的圆------**if else形式：**

```java

// 【】 if else  等价于  数学中的step函数
void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
    vec2 uv = (2.0 * fragCoord.xy - iResolution.xy) / min(iResolution.y, iResolution.x);
    float r = 0.5;
    float len = length(uv) - r;  // length(uv)是距离原点的距离   // r是圆半径


    if (len <= 0.0) {
        fragColor = vec4(1.0, 0.0, 0.0, 1.0);
    } else {
        fragColor = vec4(0.0, 0.0, 0.0, 1.0);
    }
}
```



有锯齿的圆------**step形式：**

```java

```

-<font color='red'>参考</font>：[Unity Shader：优化GPU代码--用step()代替if else等条件语句](https://gwb.tencent.com/community/detail/128137)





没有锯齿的圆：

```java

// 抗锯齿：mix + linearstep
float linearstep(float edge0, float edge1, float x) {  // 极小缓冲区, 宽度 edge1 - edge0  ------> 经验值！！！
    float t = (x - edge0)/(edge1 - edge0);             //             中心（edge1 + edge0）/2 ------> 由边界决定！！！！！
    return clamp(t, 0.0, 1.0);                         // 输出 --> 换算到[0, 1]之间一个值
}

void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
    vec2 uv = (2.0 * fragCoord.xy - iResolution.xy) / min(iResolution.y, iResolution.x);
    float r = 0.5;
    float len = length(uv) - r;

    float Edgewidth = 0.002;
    float linear = linearstep(r - Edgewidth, r + Edgewidth, len); // 获取线性系数
    fragColor = mix(vec4(1.0, 0.0, 0.0, 1.0),vec4(0.0, 0.0, 0.0, 1.0), linear); // 线性插值----【】关键一行
}
```

从数学角度，本质：

>   step函数 ---> LinearStep函数

### 其他

抗锯齿 圆角矩形

```java

float linearstep(float edge0, float edge1, float x) {  // 极小缓冲区, 宽度 edge1 - edge0  ------> 经验值！！！
    float t = (x - edge0)/(edge1 - edge0);             //             中心（edge1 + edge0）/2 ------> 由边界决定！！！！！
    return clamp(t, 0.0, 1.0);                         // 输出 --> 换算到[0, 1]之间一个值
}

float drawBox( in vec2 p, in vec2 b ){  // 矩形的距离函数
    vec2 d = abs(p)-b;
    return length(max(d,0.0)) + min(max(d.x,d.y),0.0);
}

float opRound( in vec2 p, in float r )  // r  圆角
{
  return drawBox(p, vec2(0.4-2.0*r,0.3-2.0*r)) - r;
}

void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
  // Normalized pixel coordinates (from 0 to 1)
    vec2 uv = fragCoord/iResolution.xy;
    vec2 p = (2.0*fragCoord-iResolution.xy)/iResolution.y;
    // Time varying pixel color
    vec3 col = 0.5 + 0.5*cos(uv.xyx+vec3(0,2,4));

    float Edgewidth = 0.002;
    col = mix(col,vec3(0.0), linearstep(0.0 - Edgewidth, 0.0 + Edgewidth, opRound(p, 0.05)));
    // Output to screen
    fragColor = vec4(col,1.0);
}
```



## OpenGL裁剪

glScissor(x, y, width, height)

## 技巧：

用屏幕所有



# OpenGL坐标系统

## 参考：

[OpenGL之深入解析坐标系统_OpenGL ES-CSDN专栏](https://download.csdn.net/blog/column/10158151/107103061)

左下是原点？？？

## 0层 大纲 ------以weston为例

![weston_opengL](opengl.assets/weston_opengL.svg)



## 画布坐标系（站在画布上看）------gl_FragCoord

参考:    [Shadertoy的坐标转换](https://zhuanlan.zhihu.com/p/35973705)

结论：shader内变量 是基于画布坐标系的



原始画布坐标系：

> 原点：位于画布左下角
>
> 自然：
>
> > ~~方向： x正向向右，y正向向上~~       
> >
> > ~~坐标范围：[0, 0]  -----> iResolution.xy~~

画图：TODO

归一化后画布坐标系：

> 原点：位于画布中间
>
> 自然：
>
> > ~~方向： x正向向右，y正向向上~~       
> >
> > ~~坐标范围：[-1, -1]  -----> [1,  1]~~

画图：TODO

![image-20240618144154616](opengl.assets/image-20240618144154616.png)



例子：

```java
float drawBox( in vec2 p, in vec2 b ){  // 矩形的距离函数
    vec2 d = abs(p)-b;
    return length(max(d,0.0)) + min(max(d.x,d.y), 0.0);
}

float opRound( in vec2 p, in float weight, in float height, in float r )  // r  圆角; weight，归一化的 
{
  return drawBox(p, vec2(weight-1.0*r, height-1.0*r)) - r;  // 1.0*r：内矩形  到 目标矩形的距离 = 圆角半径 
}                                                     // 0.4、0.3 矩形大小

void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
    // 【1】归一化短边坐标为[-1, 1], 中央为原点（其中，iResolution.xy是画布大小）
    // 画布长边对应放缩，不是[-1, 1]
    vec2 uv = (2.0*fragCoord-iResolution.xy)/min(iResolution.y, iResolution.x); 
    
    
    // 待画矩形的尺寸
    float weight = 200.0/min(iResolution.y, iResolution.x);  // 200是真实尺寸,px
    float height = 200.0/min(iResolution.y, iResolution.x);
    
    // 待画矩形的中心(以画布左下角为原点)
    vec2 O1 = vec2(300.0, 300.0); // 真实
    O1 = (2.0*O1-iResolution.xy)/min(iResolution.y, iResolution.x);
    uv = uv - O1;
    //uv = uv - vec2(-1.0, -1.0); // 移动矩形位置（其中 -1.0，是向左移动一半的画布距离）

    vec3 col = vec3(0,2,4); 
    col = mix(col,vec3(0.0),step(0.0, opRound(uv, weight,height,0.05)));
    // Output to screen
    fragColor = vec4(col,1.0);
}
```





## 窗口坐标系（站在屏幕，看画布）

已经验证的结论：

> **Rect的计算**是屏幕坐标系：
>
> **即 以 左上角为原点**

## TODO 纹理坐标 -----v_texcoord 

https://blog.csdn.net/u014267091/article/details/140496467  [纹理坐标](https://blog.csdn.net/u014267091/article/details/140496467#1__3)

## void glViewport(GLint x, GLint y, GLsizei width, GLsizei height);

参考：  [OpenGL 学了那么久了，glViewport 你真的会用吗？](https://cloud.tencent.com/developer/article/2323370)

站在屏幕角度（**左下为原点**）：划出一个矩形，作为 渲染区域  

结论：

1、可见，与窗口无关！！！！！！只与屏幕有关





TODO:

glViewport<font color='red'>本质是映射</font>！！！！！！

>   （1）将纹理的（0,0,2,2）   映射到    屏幕的 (GLint x, GLint y, GLsizei width, GLsizei height)区域
>
>   （2）注意：<font color='red'>纹理永恒不变</font>，<font color='red'>始终一张完整</font>的图

[见](https://cloud.tencent.com/developer/article/2323370#:~:text=%E7%B4%A0%E7%9A%84%E5%AE%BD%EF%BC%8C-,x%E6%96%B9%E5%90%91%E8%B6%85%E5%87%BA%E9%83%A8%E5%88%86%E5%B0%86%E4%B8%8D%E6%98%BE%E7%A4%BA%E3%80%82,-%E5%8F%AA%E6%94%B9%E5%8F%98%20y)







左下为原点：

> 自然，~~向右，x正向~~
>
> ​           ~~向上，y正向~~



拉伸weston桌面，可以改变 glViewport的宽高

但是移动，为啥x, y不变？？？



# 安卓GLSurfaceView源码分析

## 抛开安卓，使用 EGL 绘图的基本步骤：

EGL 作用：关联   OpenGL ES  与  本地窗口系统(native platform window system)

使用EGL的绘图的一般步骤：

>   ```java
>   获取 EGL Display 对象：eglGetDisplay()
>   初始化与 EGLDisplay 之间的连接：eglInitialize()
>   获取 EGLConfig 对象：eglChooseConfig()
>   创建 EGLContext 实例：eglCreateContext()
>   创建 EGLSurface 实例：eglCreateWindowSurface()
>   连接 EGLContext 和 EGLSurface：eglMakeCurrent()
>   使用 OpenGL ES API 绘制图形：gl_*()     // 【7展开】 都是gl接口 
>   切换 front buffer 和 back buffer 送显：eglSwapBuffer()
>   断开并释放与 EGLSurface 关联的 EGLContext 对象：eglRelease()
>   删除 EGLSurface 对象
>   删除 EGLContext 对象
>   终止与 EGLDisplay 之间的连接
>   ```

结论：

>   1、安卓GLSurfaceView框架：除了7，对EGL其他都做了封装
>
>   2、即使7，也做了生命周期约束，在on........接口里

详细说明：

>   EGLHelper做的事情：创建环境、创建surface、创建gl 开发者接入点： on........: 即 【7展开】 ：
>
>   0、 glViewport  限定显示的大小
>
>   1、 创建g_programObject（用来承载 两个shader）
>
>   自然，使用glUseProgram(g_programObject)
>
>   2、glVertexAttribPointer   传顶点  (glEnableVertexAttribArray，顶点的属性)
>
>   3、绘制 glDrawArrays ( GL_TRIANGLES, 0, 3 );  （之前先clear掉之前画的， glClear(GL_COLOR_BUFFER_BIT)）
>
>   **可选：**  动态变化（比如，使用uniform变量  时间上改变颜色）

### 补充：TODO, 如果有纹理的话:

```java

// gl_fbo_texture_init

GLuint shadow_fbo;
GLuint shadow_tex;


glGenTextures(1, &shadow_tex);
glBindTexture(GL_TEXTURE_2D, shadow_tex);
glTexImage2D(GL_TEXTURE_2D, 0, internal_format, width, height, 0,
         format, type, NULL);
...........
glBindTexture(GL_TEXTURE_2D, 0);

glGenFramebuffers(1, &shadow_fbo);
glBindFramebuffer(GL_FRAMEBUFFER, shadow_fbo);
glFramebufferTexture2D(GL_FRAMEBUFFER, GL_COLOR_ATTACHMENT0,  // 颜色、深度等信息通过纹理来存放，所以，有个绑定
               GL_TEXTURE_2D, shadow_tex, 0);

fb_status = glCheckFramebufferStatus(GL_FRAMEBUFFER);

glBindFramebuffer(GL_FRAMEBUFFER, 0);
```

https://blog.csdn.net/hankern/article/details/88770954



## 0层流程框架

由 《EGL的绘图的一般步骤》，<font color='red'>0层流程框架必然是：</font>

>   ![img](opengl.assets/20160824154424255)
>



[图来源](https://blog.csdn.net/xiaozhude/article/details/78752608#:~:text=%E4%B9%8B%E9%97%B4%E7%9A%84%E8%BF%9E%E6%8E%A5%E3%80%82-,GLSurfaceView%E7%9A%84%E7%BB%98%E5%88%B6%E6%B5%81%E7%A8%8B,-%E7%94%B1%E4%B8%8A%E5%9B%BE)：







## 0层

demo：[GLSurfaceView基本使用与源码解析](https://blog.csdn.net/lixiong0713/article/details/108200126)   ------------>  只看demo，不看这里源码分析

[OpenGL升级打怪之 GLSurfaceView源码分析](https://www.jianshu.com/p/45bac151346e)

-------------> 整个 核心：

```java
 // GLSurfaceView.java
 
 
 guardedRun() throws InterruptedException { // -----------> 一个循环 while
     if (mEglHelper.createSurface()) { // 【】创建EGLSurface，本质：把后面所有的gl操作，绑定到 context里（） 见
         ..........
     }
 
 
     // 【】Egl交互内存，opengl使用的双内存缓冲，一个进行显示，另一个则后台进行绘制，绘制OK后，交互内存进行显示
     int swapError = mEglHelper.swap();
 }
```

创建的内存，怎么给Opengl的？

```java
 总结GLSurfaceView使用EGL的流程如下：
 1.生成一个EGL实例
 mEgl = (EGL10) EGLContext.getEGL();
 2.获取一个EGL Display
 mEglDisplay = mEgl.eglGetDisplay(EGL10.EGL_DEFAULT_DISPLAY);
 3.初始化EGL并返回版本号
 if(!mEgl.eglInitialize(mEglDisplay, version)) {}
 4.选取一个配置
 mEglConfig = view.mEGLConfigChooser.chooseConfig(mEgl, mEglDisplay);
 5.创建一个EGLContext
 mEglContext = view.mEGLContextFactory.createContext(mEgl, mEglDisplay, mEglConfig);
 6.创建EGLSurface
 egl.eglCreateWindowSurface(display, config, nativeWindow, null);
 7.通过swap将渲染内容显示到屏幕
 mEgl.eglSwapBuffers(mEglDisplay, mEglSurface)
 
 ————————————————

 原文链接：<https://blog.csdn.net/TuGeLe/article/details/79199161>
```

## eglMakeCurrent 绑定、创造环境（为后续gl操作）

参考： [eglMakeCurrent()详解-CSDN博客](https://blog.csdn.net/happy19850920/article/details/50673005)     中  eglMakeCurrent

mEgl.eglMakeCurrent(mEglDisplay, mEglSurface, mEglSurface, mEglContext)

作用，简言之，就是 为opengl es的所有api创造环境：

> 绑定后面gl（无论开发者使用哪种）操作 与 context（当前线程、当前display、当前draw surface、当前read surface） 即：后面所有操作，不再指定目的地（display、surface），限制线程   ---------> 创造环境的目的：就是为所有API调用化简

结论：

> mEgl（EGL10）是没有用的，开发者不一定会用（只是用来初始化环境，相当于静态（在EGL14.java里，就是静态方法））

源码分析：

```java
  eglMakeCurrent
     makeCurrent
       ogles_context_t* current = (ogles_context_t*)getGlThreadSpecific(); // 取得当前GlThread的context信息，进行校验
```

例子:

> 例1：后续操作不需要显式指定opengl画的surface（buffer）：
>
> [KentTJ/andriod_cpp_openGL-Demo: openGL NDK Demo (github.com)](https://github.com/KentTJ/andriod_cpp_openGL-Demo)
>
> 例2：onDrawFrame回调接口里，可以用 框架侧给定的gl，也可以不用。最终都是指定到绑定的surface上
>
> ```java
>  public void onDrawFrame(GL10 gl) {
>       //清除屏幕缓存和深度缓存
>       gl.glClear(GL10.GL_COLOR_BUFFER_BIT | GL10.GL_DEPTH_BUFFER_BIT);
>       //启用顶点坐标数据
>       gl.glEnableClientState(GL10.GL_VERTE
>  }
>  
>  public void onDrawFrame(GL10 gl) {
>   GLES20.glDrawArrays(GLES20.GL_TRIANGLE_FAN,0,vSize);
>   GLES20.glDisableVertexAttribArray(mPositionHandle);
>  }
>  
>  public void onDrawFrame(GL10 gl) {
>   glesRender();
>  }
>  
> ```
>
> 例3:
>  当glclear被调用的时候，首先通过getGlThreadSpecific()获取到当前GlThread的context信息。而这个context就是在eglMakeCurrent的时候和GLThread绑定的context。

eglMakeCurrent 的反向操作：

> glFlush

TODO: 0层结构图

> 见 eglMakeCurrent()详解-CSDN博客











## 与Skia渲染比较

最后剩下的就是onDrawFrame(GL10 gl)的主体绘制的实现，这也是最重要的一个部分，因为涉及的内容较多，就不在这里陈述了。这里使用的就是opengl的绘制引擎进行渲染操作，跟之前View的渲染是使用的Skia渲染引擎。 https://blog.csdn.net/xiaozhude/article/details/78752608

Glsurfaceview的 onDrawFrame(GL10 gl)  ------> opengl引擎渲染 View的绘制onDraw(Canvas canvas)      ------>  Skia引擎渲染

## 双缓冲机制

glsurfaceview的双缓冲机制： TODO:两块surface的交换： 一块渲染mEglSurface，一块显示mEglDisplay ------------> mEgl.eglSwapBuffers

双缓冲，应该是两个buffer，<font color='red'>不是两个surface！！</font>

## 其他demo

https://blog.csdn.net/zhangpengzp/article/details/88714034   另一个安卓cpp opengl框架 --------> 没有swap https://blog.csdn.net/zhangpengzp/article/details/89519416   glsurfaceview在native创建EGL环境并渲染
 ----------------->
 （1）initEgl(holder.getSurface());// GLsurfaceView的surface给了 （2）将上下文，和 surface 和 display 关联!!!!!!!!! 并且在当前线程中启动当前的渲染环境 if(EGL_TRUE != eglMakeCurrent(display, surface, surface,context))// 2、3 2个surface 一个读 一个写，双缓冲
 原文链接：https://blog.csdn.net/zhangpengzp/article/details/89519416 (3) 绘制完毕后，调用eglSwapBuffers(display,surface); 来将opengl绘制的纹理渲染到窗口

## 疑问：

opengl没看到使用buffer glsurfaceview的surface 与 opengl的使用，是如何绑定的？

创建surface： // GLSurfaceView.java public EGLSurface createWindowSurface(EGL10 egl, EGLDisplay display, EGLConfig config, Object nativeWindow) {

5，创建mEglSurface，这个代表了将要被渲染的那段内存。请注意到createWindowSurface()的四个参数，尤其是最后一个参数view.getHolder()。

createSurface()上面有一句注解：Create an egl surface for the current SurfaceHolder surface.这个只能意会，很难言传。我理解是被渲染后的mEglSurface也是为了给mSurface来呈现的。总之mEglSurface和mSurface之间一定有着很重要的关系的，在一定程度上你也可以理解他们代表着同一块用来渲染的内存。

6，连接EGLContext和EGLSurface：eglMakeCurrent()。 ------------------>  https://blog.csdn.net/xiaozhude/article/details/78752608  系列文章

问题： 1，GLSurfaceView继承了SurfaceView，它自己的mEglSurface和从父类继承的mSurface之间的关系？https://blog.csdn.net/xiaozhude/article/details/78752608 2，onDrawFrame是60FPS触发GPU对UI进行渲染-------> 如何触发GPU的？ 3.gpu的buffer数据，最后怎么返还给CPU的？

## TODO:

[OpenGL系列文章](https://blog.csdn.net/xiaozhude/article/details/78752608  ) 

[Android GLSurfaceView详解-CSDN博客](https://blog.csdn.net/TuGeLe/article/details/79199161?ops_request_misc={"request_id"%3A"171144045516800188515202"%2C"scm"%3A"20140713.130102334.."}&request_id=171144045516800188515202&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~blog~sobaiduend~default-2-79199161-null-null.nonecase&utm_term=GLSurfaceView绘制详解&spm=1018.2226.3001.4450)

[GLSurfaceView渲染过程详解_壁纸服务如何绘制glsurfaceview-CSDN博客](https://blog.csdn.net/xiaozhude/article/details/78752608)     

mainActivity的surface 与 GLSurfaceView 的surface 如何做混合，显示底下的surface内容？------------即透明背景

> https://juejin.cn/s/opengl设置背景透明  opengl设置背景透明

## 参考

## 背后的设计

安卓的设计，很多思想都是：

> 框架侧多做一些，让开发者少做（这里，框架侧封装了opengl创建surface、初始化环境部分）

--------------> 实现的策略：

开发者的开发的部分，强制放到回调里，比如onDraw（同理，Activity的设计，onCreate等）

# OpenGL状态机的理解

## -<font color='red'>1、OpenGL是状态机 </font>

所以，glBindTexture  ，所以 makeCurentt

所以，glReadPixels没有指定读取的buffer，因为就是当前缓冲区

```
glReadPixels(rect->x, rect->y, rect->width, rect->height,
		     fmt->gl_format, fmt->gl_type, out);
```

例1：

```java
// 使用glBindTexture绑定一张纹理后，如果不再绑定新的纹理，则OpenGL之后的操作都会对应此纹理，当一个纹理与目标绑定时，该目标之前的绑定关系将自动被打破。


mMixProgram.useProgram(); // 激活着色器程序（后续的绘制操作都会使用这个程序）
glUniform1f(mMMixLoc, mix);  // mMixProgram.getUniformLocation("uMix"); uMix赋值

glActiveTexture(GL_TEXTURE0); // 激活纹理单元0
glBindTexture(GL_TEXTURE_2D, mLastDrawTarget->getTextureName()); // 状态机选择了 mLastDrawTarget的texture作为 操作纹理
																//  绑到  纹理单元0 上
glUniform1i(mMTextureLoc, 0);// mMixProgram.getUniformLocation("uTexture"); // uTexture赋值

glActiveTexture(GL_TEXTURE1);
glBindTexture(GL_TEXTURE_2D, mCompositionFbo.getTextureName());
glUniform1i(mMCompositionTextureLoc, 1); // mMixProgram.getUniformLocation("uCompositionTexture"); uCompositionTexture赋值

drawMesh(mMUvLoc, mMPosLoc); // glDrawArrays
```

2、既然是状态机，**必然有唯一生效时机**： glDrawArrays



对于贴图而言，状态机需要的设置：





## **glGetError 也体现了opengl是状态机：**

> 只要没有其他gl操作，glGetError多次获取，仍然是一个error值！！



# shader编程实战

## -<font color='red'>本质理解</font>

shader
也就是说我们只采样所有像素的中心点，

本质上：

>   <font color='red'>shader是不连续的产物</font>（采样）--------因为屏幕本质就是不连续的点
>
>   而**painter从用户侧，是连续的**（比如画线）



从数学角度，<font color='red'>离散与连续的处理不同</font>----><font color='red'>最本质</font>

>   ​          离散-----------遍历方法  
>
>   ​          连续函数-------------函数



从软件硬件角度，硬件（离散） 软件（连续）的差异

从软件角度:opengl（shader）就是硬件处理，而painter就是软件处理



## 在线网站 （教程 & 运行）

https://www.shadertoy.com/      

https://iquilezles.org/live/  视频教程

## 距离函数

https://zhuanlan.zhihu.com/p/365440831      Shader中使用距离函数（Distance Function）绘制二维图形

**距离函数-------------空间中任何一个点到物体表面的最短距离**



SDF of box推导： 

>   ![image-20250712103514034](opengl.assets/image-20250712103514034.png)
>
>   来源： https://youtu.be/62-pRVZuS5c?list=PL0EpikNmjs2CYUMePMGh3IjjP4tQlYqji&t=331    视频教程：BOX的SDF

圆角：

>   ![image-20250712105926069](opengl.assets/image-20250712105926069.png)
>
>   以上是距离函数的值，可见：<font color='red'>圆角只是距离函数的特例: </font>
>
>   -   <font color='red'>公式：圆角的SDF = 图形的SDF - R</font>
>
>   视频教程： https://www.youtube.com/watch?v=s5NGeUV2EyU&list=PL0EpikNmjs2CYUMePMGh3IjjP4tQlYqji

## 基本素材---距离函数(圆、矩形、三角形........)



### 2d距离函数

大全：

>   [二维图形的距离函数](https://iquilezles.org/articles/distfunctions2d/ )
>
>   https://www.shadertoy.com/playlist/MXdSRf&from=0&num=12



-<font color='red'>推论，通用公式：</font>

>   2d 圆角............. : 圆角 = 内图形 + 圆角半径
>
>   **2d环状**............：<font color='red'>TODO</font>



### 自然，~~推论:2d圆角(矩形、三角形.............)~~

**圆角通用公式：**

>   <font color='red'>圆角矩形 = 内矩形（长-圆角半径，宽-圆角半径）  + 圆角（圆角半径）：</font>

```java
float drawBox( in vec2 p, in vec2 b ){  // 矩形的距离函数
    vec2 d = abs(p)-b;
    return length(max(d,0.0)) + min(max(d.x,d.y),0.0);
}

float opRound( in vec2 p, in float r )  // r  圆角
{
  return drawBox(p, vec2(0.4-1.0*r,0.3-1.0*r)) - r;
}

void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
  // Normalized pixel coordinates (from 0 to 1)
    vec2 uv = fragCoord/iResolution.xy;
    vec2 p = (2.0*fragCoord-iResolution.xy)/iResolution.y;
    // Time varying pixel color
    vec3 col = vec3(0,2,4);
    col = mix(col,vec3(0.0),step(0.0, opRound(p, 0.05)));
    // Output to screen
    fragColor = vec4(col,1.0);
}
```

效果：

>   <img src="opengl.assets/image-20240606020417513.png" alt="image-20240606020417513" style="zoom:67%;" />



其他例子：

>   ![image-20240630210142995](opengl.assets/image-20240630210142995.png)
>
>   [见](https://iquilezles.org/articles/distfunctions2d/#:~:text=rounded%20box%20and%20a%20rounded%20pentagon)

### 自然，~~推论：环----同心圆、同心圆角矩形~~

**环通用公式：** TODO:

同心圆-------**三段 if else 方式:**

>   ```java
>   // 【】 if else  等价于  数学中的step函数
>   void mainImage( out vec4 fragColor, in vec2 fragCoord )
>   {
>      vec2 uv = (2.0 * fragCoord.xy - iResolution.xy) / min(iResolution.y, iResolution.x);
>      float r = 0.5;
>      float len = length(uv);  // length(uv)是距离原点的距离   // r是圆半径
>   
>   
>      if (len <= r) {
>          fragColor = vec4(1.0, 0.0, 0.0, 1.0);
>      } else if(len > r && len < 0.6){
>          fragColor = vec4(0.0, 0.0, 0.0, 1.0);
>      } else {
>          fragColor = vec4(0.0, 1.0, 0.0, 1.0);
>      }
>   }
>   ```
>
>   <img src="opengl.assets/image-20240619012811574.png" alt="image-20240619012811574" style="zoom:50%;" />



其他例子：

>   ![image-20240630210111730](opengl.assets/image-20240630210111730.png)
>
>   [见](https://iquilezles.org/articles/distfunctions2d/#:~:text=These%20are%20a%20few%20examples%3A%20annular%20rounded%20line%2C%20an%20annular%20triangle%2C%20an%20annular%20box%20and%20a%20annular%20pentagon%3A)



### 3d距离函数

大全：

>   https://iquilezles.org/articles/distfunctions/
>
>   https://www.shadertoy.com/playlist/43cXRl
>
>   https://www.shadertoy.com/view/Xds3zN

~~球：~~

>   ```java
>   float sdSphere( vec3 p, float s )
>   {
>     return length(p)-s;
>   }
>   ```
>
>   ![img](opengl.assets/gfx00.png)

~~柱体：~~

>   ![img](opengl.assets/gfx01.png)

-<font color='red'>推论：</font>

>   3d 圆角............. : 圆角 = 3d内图形 + 圆角半径
>
>   **3d环状**............：<font color='red'>TODO</font>

### 自然：推论：







## TODO: 圆角矩形 二

```java
//------------------------------------------------
float sdCornerCircle( in vec2 p )
{
    return length(p-vec2(0.0,-1.0)) - sqrt(2.0);
}

float sdRoundBox( in vec2 p, in vec2 b, in vec4 r)
{
    // select corner radius
    r.xy = (p.x>0.0)?r.xy : r.zw;
    r.x  = (p.y>0.0)?r.x  : r.y;
    // box coordinates
    vec2 q = abs(p)-b+r.x;
    // distance to sides
    if( min(q.x,q.y)<0.0 ) return max(q.x,q.y)-r.x;
    // rotate 45 degrees, offset by r and scale by r*sqrt(0.5) to canonical corner coordinates
    vec2 uv = vec2( abs(q.x-q.y), q.x+q.y-r.x )/r.x;
    // compute distance to corner shape
    float d = sdCornerCircle( uv );
    // undo scale
    return d * r.x*sqrt(0.5);
}


void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
  // Normalized pixel coordinates (from 0 to 1)
    vec2 uv = fragCoord/iResolution.xy;
    vec2 p = (2.0*fragCoord-iResolution.xy)/iResolution.y;
    
    vec2 si = vec2(1.2,0.6);
    vec4 ra = vec4(0.42,0.42,0.42,0.42); // 四个圆角半径，可以不一样
    float d = sdRoundBox( p, si, ra);

    vec3 col = vec3(0,2,4);
	col = mix(col, vec3(1.0), 1.0-smoothstep(0.0,0.01,abs(d)));

    
    // Output to screen
    fragColor = vec4(col,1.0);
}
```



## 各种弧度的角

**四种不同的角形状函数：**

-   `sdCornerCircle`：使用圆弧生成角。
-   `sdCornerParabola`：使用抛物线生成角。
-   `sdCornerCosine`：使用余弦函数生成角。
-   `sdCornerCubic`：使用三次多项式生成角。

具体实现： https://www.shadertoy.com/view/4cG3R1



解释的文章：https://iquilezles.org/articles/roundedboxes/    -----> roundedboxes/



## 高斯模糊

效果：

>   ![image-20250611004240016](opengl.assets/image-20250611004240016.png)

实现：

>   https://www.shadertoy.com/view/ltScRG



```java
// 16x acceleration of https://www.shadertoy.com/view/4tSyzy
// by applying gaussian at intermediate MIPmap level.

const int samples = 35,
          LOD = 2,         // gaussian done on MIPmap at scale LOD
          sLOD = 1 << LOD; // tile size = 2^LOD
const float sigma = float(samples) * .25;

float gaussian(vec2 i) {
    return exp( -.5* dot(i/=sigma,i) ) / ( 6.28 * sigma*sigma );
}

vec4 blur(sampler2D sp, vec2 U, vec2 scale) {
    vec4 O = vec4(0);  
    int s = samples/sLOD;
    
    for ( int i = 0; i < s*s; i++ ) {
        vec2 d = vec2(i%s, i/s)*float(sLOD) - float(samples)/2.;
        O += gaussian(d) * textureLod( sp, U + scale * d , float(LOD) );
    }
    
    return O / O.a;
}

void mainImage(out vec4 O, vec2 U) {
    O = blur( iChannel0, U/iResolution.xy, 1./iChannelResolution[0].xy );
}
```



## 渐变高斯模糊

效果：

>   ![image-20250611003306151](opengl.assets/image-20250611003306151.png)

实现：

>   https://www.shadertoy.com/view/M33SWj



code：

```java
const int   c_samplesX    = 25;  // must be odd
const int   c_samplesY    = 25;  // must be odd
const float c_textureSize = 512.0;

const int   c_halfSamplesX = c_samplesX / 2;
const int   c_halfSamplesY = c_samplesY / 2;
const float c_pixelSize = (1.0 / c_textureSize);

float Gaussian (float sigma, float x)
{
    return exp(-(x*x) / (2.0 * sigma*sigma));
}

vec3 BlurredPixel (in vec2 uv)
{
    float c_sigmaX = uv.x*10.;
	float c_sigmaY = c_sigmaX;
    
    float total = 0.0;
    vec3 ret = vec3(0);
        
    for (int iy = 0; iy < c_samplesY; ++iy)
    {
        float fy = Gaussian (c_sigmaY, float(iy) - float(c_halfSamplesY));
        float offsety = float(iy-c_halfSamplesY) * c_pixelSize;
        for (int ix = 0; ix < c_samplesX; ++ix)
        {
            float fx = Gaussian (c_sigmaX, float(ix) - float(c_halfSamplesX));
            float offsetx = float(ix-c_halfSamplesX) * c_pixelSize;
            total += fx * fy;            
            ret += texture(iChannel0, uv + vec2(offsetx, offsety)).rgb * fx*fy;
        }
    }
    return ret / total;
}

void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
	vec2 uv = fragCoord.xy / iResolution.xy * vec2(1,-1);
	fragColor = vec4(BlurredPixel(uv), 1.0);
}
```



参考：

>   https://juejin.cn/post/7329724409429114889      实现线性渐变的高斯模糊效果
>
>   https://zhuanlan.zhihu.com/p/643756970  好文





## 高斯模糊 + 空间渐变高斯

效果：

>   ![image-20250611010136056](opengl.assets/image-20250611010136056.png)





```java
const int   c_samplesX    = 25;  // must be odd
const int   c_samplesY    = 25;  // must be odd
const float c_textureSize = 512.0;

const int   c_halfSamplesX = c_samplesX / 2;
const int   c_halfSamplesY = c_samplesY / 2;
const float c_pixelSize = (1.0 / c_textureSize);

// add by chen
#define SPLITSCREEN_X   0.10     // For user to compare; horizontal splitscreen percentage (0=verticals off, 0.5=left half, 1=full sim).
#define SPLITSCREEN_BORDER_PX 2  // Splitscreen border thickness in pixels

float Gaussian (float sigma, float x)
{
    return exp(-(x*x) / (2.0 * sigma*sigma));
}

vec3 BlurredPixel (in vec2 uv)
{
    //float c_sigmaX = uv.x*10.;
    // add by chen: 1、在0-SPLITSCREEN_X 之间重新归一化 c_sigmaX 2、大于 c_sigmaX，c_sigmaX取10
    float c_sigmaX;
    if (uv.x < (SPLITSCREEN_X + 2.0/c_textureSize)) {
        c_sigmaX = (uv.x/SPLITSCREEN_X)*10.;
    } else {
        c_sigmaX = 10.;
    }
    // add by chen end
    
	float c_sigmaY = c_sigmaX;
    
    float total = 0.0;
    vec3 ret = vec3(0);
        
    for (int iy = 0; iy < c_samplesY; ++iy)
    {
        float fy = Gaussian (c_sigmaY, float(iy) - float(c_halfSamplesY));
        float offsety = float(iy-c_halfSamplesY) * c_pixelSize;
        for (int ix = 0; ix < c_samplesX; ++ix)
        {
            float fx = Gaussian (c_sigmaX, float(ix) - float(c_halfSamplesX));
            float offsetx = float(ix-c_halfSamplesX) * c_pixelSize;
            total += fx * fy;            
            ret += texture(iChannel0, uv + vec2(offsetx, offsety)).rgb * fx*fy;
        }
    }
    return ret / total;
}

void mainImage( out vec4 fragColor, in vec2 fragCoord )
{
	vec2 uv = fragCoord.xy / iResolution.xy * vec2(1,-1);
    
    // add by chen
     bool inBorderY = (uv.x < (SPLITSCREEN_X + 2.0/c_textureSize)) && uv.x > SPLITSCREEN_X;
     if (inBorderY) {
        return;
    }
    
	fragColor = vec4(BlurredPixel(uv), 1.0);
}
```



## 时间渐变高斯模糊

效果：

>   ![image-20250611011423531](opengl.assets/image-20250611011423531.png)

实现：

>   https://www.shadertoy.com/view/MtlSWj



code：

>   ```java
>   const int   c_samplesX    = 15;  // must be odd
>   const int   c_samplesY    = 15;  // must be odd
>   const float c_textureSize = 512.0;
>   
>   const int   c_halfSamplesX = c_samplesX / 2;
>   const int   c_halfSamplesY = c_samplesY / 2;
>   const float c_pixelSize = (1.0 / c_textureSize);
>   
>   float Gaussian (float sigma, float x)
>   {
>       return exp(-(x*x) / (2.0 * sigma*sigma));
>   }
>   
>   vec3 BlurredPixel (in vec2 uv)
>   {
>       float c_sigmaX      = iMouse.z > 0.0 ? 5.0 * iMouse.x / iResolution.x : (sin(iTime*2.0)*0.5 + 0.5) * 5.0;
>   	float c_sigmaY      = iMouse.z > 0.0 ? 5.0 * iMouse.y / iResolution.y : c_sigmaX;
>       
>       float total = 0.0;
>       vec3 ret = vec3(0);
>           
>       for (int iy = 0; iy < c_samplesY; ++iy)
>       {
>           float fy = Gaussian (c_sigmaY, float(iy) - float(c_halfSamplesY));
>           float offsety = float(iy-c_halfSamplesY) * c_pixelSize;
>           for (int ix = 0; ix < c_samplesX; ++ix)
>           {
>               float fx = Gaussian (c_sigmaX, float(ix) - float(c_halfSamplesX));
>               float offsetx = float(ix-c_halfSamplesX) * c_pixelSize;
>               total += fx * fy;            
>               ret += texture(iChannel0, uv + vec2(offsetx, offsety)).rgb * fx*fy;
>           }
>       }
>       return ret / total;
>   }
>   
>   void mainImage( out vec4 fragColor, in vec2 fragCoord )
>   {
>   	vec2 uv = fragCoord.xy / iResolution.xy * vec2(1,-1);
>   	fragColor = vec4(BlurredPixel(uv), 1.0);
>   }
>   ```
>



## 饱和度-----TODO

作用：为了提亮

读取背景像素，然后乘以一个矩阵----------> 贴到透明窗口的背后



## 叠色





## 分割线



效果：

>   ![image-20250611004736672](opengl.assets/image-20250611004736672.png)

实现：

>   https://www.shadertoy.com/view/M33SWj



```
#define SPLITSCREEN_X   0.50     // For user to compare; horizontal splitscreen percentage (0=verticals off, 0.5=left half, 1=full sim).
#define SPLITSCREEN_BORDER_PX 2  // Splitscreen border thickness in pixels

bool inBorderY = borderYpx < float(SPLITSCREEN_BORDER_PX) && uv.x > SPLITSCREEN_X;
if (inBorderY) {
	return;
}
```



## 水滴 & 倒影

![image-20250616230538158](opengl.assets/image-20250616230538158.png)

https://www.shadertoy.com/view/Mtd3DB

```java
const float PI = 3.14159265359;

float scene(vec3 position) {
    float height = 0.3;
    return length(position)-height;
}

vec3 getNormal(vec3 pos, float smoothness) {	
	vec3 n;
	vec2 dn = vec2(smoothness, 0.0);
	n.x	= scene(pos + dn.xyy) - scene(pos - dn.xyy);
	n.y	= scene(pos + dn.yxy) - scene(pos - dn.yxy);
	n.z	= scene(pos + dn.yyx) - scene(pos - dn.yyx);
	return normalize(n);
}

float raymarch(vec3 position, vec3 direction) {
    float total_distance = 0.0;
    for(int i = 0 ; i < 32 ; ++i) {
        float result = scene(position + direction * total_distance);
        if(result < 0.005)
        {
            return total_distance;
        }
        total_distance += result;
    }
    return -1.0;
}

mat3 calcLookAtMatrix( in vec3 ro, in vec3 ta, in float roll )
{
    vec3 ww = normalize( ta - ro );
    vec3 uu = normalize( cross(ww,vec3(sin(roll),cos(roll),0.0) ) );
    vec3 vv = normalize( cross(uu,ww));
    return mat3( uu, vv, ww );
}

void mainImage( out vec4 fragColor, in vec2 fragCoord ) {
	vec2 uv = fragCoord.xy / iResolution.y;
    uv -= vec2(0.5*iResolution.x/iResolution.y, 0.5); 
    uv.y *= -1.0;
    vec3 origin = vec3(sin(iTime*0.1) * 2.5, 0.0, cos(iTime*0.1) * 2.5);
    
    mat3 camMat = calcLookAtMatrix( origin, vec3(0.0), 0.0 );
	vec3 direction = normalize( camMat * vec3(uv, 2.5));
    
    
    float dist = raymarch(origin, direction);
    if(dist < 0.0) {
		fragColor = texture(iChannel1, direction);
    } else{
        vec3 fragPosition = origin+direction*dist;
 		vec3 N = getNormal(fragPosition, 0.01);
        vec4 ballColor = vec4(1.0, 0.8, 0.0, 1.0) * 0.75;
        vec3 ref = reflect(direction, N);
        
        float P = PI/5.0;
        float starVal = (1.0/P) * (P - abs( mod(atan(uv.x, uv.y)+ PI,(2.0*P)) - P));
        vec4 starColor = (distance(uv, vec2(0.0,0.0)) < 0.06-(starVal * 0.03)) ? vec4(2.8, 1.0, 0.0, 1.0) : vec4(0.0);
        
        float rim = max(0.0, (0.7 + dot(N,direction)));
        
        vec3 refr = refract(direction, N, 0.7);
        fragColor =  
           
            texture(iChannel1, refr) * ballColor +
            (vec4(0.6, 0.2, 0.0, 1.0) * max(0.0, 1.0-distance(uv * 4.0, vec2(0.0,0.0)))) * 4.0  * (0.2 + abs(sin(iTime)) * 0.8) + 
           + starColor
            + texture(iChannel1, ref) * 0.3
        + vec4(rim, rim * 0.5, 0.0, 1.0);
    }
}
```



## opengl绘制 text 

https://www.shadertoy.com/view/4cG3R1

```java
    // draw text
    {
        const float text_scale = 0.15;
        vec2 q = (p-vec2(-0.5,-0.9))/text_scale;
        float text = 1e20;
              if( type==0 )  text = print(text,q,int[12](67,105,114, 99,108,101,  0,  0,  0,  0,  0,  0));
        else  if( type==1 )  text = print(text,q,int[12](80, 97,114, 97, 98,111,108, 97,  0,  0,  0,  0));
        else  if( type==2 )  text = print(text,q,int[12](67,111,115,105,110,101,  0,  0,  0,  0,  0,  0));
        else  if( type==3 )  text = print(text,q,int[12](67,117, 98,105, 99,  0,  0,  0,  0,  0,  0,  0));
        else/*if( type==4 )*/text = print(text,q,int[12](83,117,112,101,114,101,108,108,105,112,115,101));
        col = mix(col,vec3(0.0),1.0-smoothstep( 0.06,0.08,text-0.5));
        col = mix(col,vec3(1.0),1.0-smoothstep(-0.01,0.01,text-0.5));
    }

代码来源： https://www.shadertoy.com/view/4cG3R1
```



**已知一个文字，如何知道对应的opengl的代码:**

```java
if( type==0 )  text = print(text,q,int[12](99,104,101,110,  0,  0,  0,  0,  0,  0,  0,  0)); //----> chen
```

>   解释：
>
>   ```java
>   将 "chen" 转换为 ASCII 码数组
>   字符串 "chen" 的 ASCII 码分别是：
>   
>   字符	ASCII
>   'c'	99
>   'h'	104
>   'e'	101
>   'n'	110
>   所以对应的整数数组是：int[4](99, 104, 101, 110)  + 数组长度变为 4， 不再需要填充 0
>   ```



## 各种操作数学解释 & 大全

https://iquilezles.org/articles/



## 酷炫的shader

[大海](https://www.shadertoy.com/view/Ms2SD1)

平滑圆  [A Simple Circle (shadertoy.com)](https://www.shadertoy.com/view/XsjGDt)

```java
/**
 * @author jonobr1 / <http://jonobr1.com/3>
 */

/**
 * Convert r, g, b to normalized vec3
 */
vec3 rgb(float r, float g, float b) {
    return vec3(r / 255.0, g / 255.0, b / 255.0);
}

/**
 * Draw a circle at vec2 `pos` with radius `rad` and
 * color `color`.
 */
vec4 circle(vec2 uv, vec2 pos, float rad, vec3 color) {
    float d = length(pos - uv) - rad;
    float t = clamp(d, 0.0, 1.0);
    return vec4(color, 1.0 - t);
}
void mainImage( out vec4 fragColor, in vec2 fragCoord ) {
    vec2 uv = fragCoord.xy;25
    vec2 center = iResolution.xy * 0.5; // TODO: 中心，为啥是这个值？
    float radius = 0.25 * iResolution.y;
    // Background layer
    vec4 layer1 = vec4(rgb(210.0, 222.0, 228.0), 1.0);
    // Circle
    vec3 red = rgb(225.0, 95.0, 60.0);
    vec4 layer2 = circle(uv, center, radius, red);
    // Blend the two
    fragColor = mix(layer1, layer2, layer2.a);
}
```













## 关于weston中 shader

```java
void main()
{
	gl_Position = proj * vec4(position, 0.0, 1.0); // 同 安卓的 gl_Position....proj投影矩阵！！！！
	v_texcoord = texcoord;  // TODO: v_texcoord 相当于 安卓的 vUV
}
```

## 局部高斯模糊，texture边缘的黑边框

### 黑边一

无论是高斯模糊，还是局部高斯模糊，**必然存在 边缘问题：**

>   代码上：v_texcoord + vec2( uOffset.x, -uOffset.y)  ----------> 必然存在越界的情况

对于高斯，超出了texture，超出texture，有固定的采样设置  swap方式保证超出后，仍然能采样

对于局部高斯：

>   ![image-20250629001607509](opengl.assets/image-20250629001607509.png)
>
>   比如用 glScissor，就无法超出区域采样

原因在于：

```java
glScissor限制了texture的采样
```

办法：

>   <font color='red'>在shader中设置，采样超过范围时，采样值 = 边界值</font>
>
>   ```java
>   vec2 clampCoord(vec2 coordinate) {
>       return vec2(clamp(coordinate.x, 0.0, 0.41666), clamp(coordinate.y, 0.0, 1.0));
>   } 
>   //【】 0.41666 = 800/1920 是我们采样的边界
>   
>   
>   fragColor += texture2D(tex, clampCoord(v_texcoord + vec2( uOffset.x,  uOffset.y)));
>   		fragColor += texture2D(tex, clampCoord(v_texcoord + vec2( uOffset.x, -uOffset.y)));
>   		fragColor += texture2D(tex, clampCoord(v_texcoord + vec2(-uOffset.x,  uOffset.y)));
>   		fragColor += texture2D(tex, clampCoord(v_texcoord + vec2(-uOffset.x, -uOffset.y)));
>   ```
>
>   

## 黑边、黑块二

如果有透明图的叠加，但是没有设置 glEnable(GL_BLEND);

---------------> 忽略了alpha通道，会造成黑块和黑边





# OpenGL调试

## 开发环境技巧

**opengl开发技巧：**

1、首先把readpixel工具弄好

2、<font color='red'>基于 x86开发</font>。**好处：**

> （1）编译快，快速验证  ----->  **极大优势：glsl不好维测，靠大量编译来尝试**
>
> （2）snipate截图工具，可以直接量pixel的个数 ------> 非常方便
>
> ​         注：~~虚拟机设置全屏，output是标准的1920~~
>
> （3）TODO: rendeDoc

3、tail日志（如果有shader失败，会有报错）



写代码技巧：

> 先全部设置   glEnable(GL_BLEND)，保证功能（后面再优化性能，关闭）





## glgetError  封装函数，每次执行gl操作，执行一行

--------------> 检查基本的使用错误

```java
// .c 文件里添加
GLenum glCheckError_(const char *file, int line)
{
    GLenum errorCode;
    while ((errorCode = glGetError()) != GL_NO_ERROR)
    {
        char* error;
        switch (errorCode)
        {
            case GL_INVALID_ENUM:                  error = "INVALID_ENUM"; break;
            case GL_INVALID_VALUE:                 error = "INVALID_VALUE"; break;
            case GL_INVALID_OPERATION:             error = "INVALID_OPERATION"; break;
            // case GL_STACK_OVERFLOW:                error = "STACK_OVERFLOW"; break;
            // case GL_STACK_UNDERFLOW:               error = "STACK_UNDERFLOW"; break;
            case GL_OUT_OF_MEMORY:                 error = "OUT_OF_MEMORY"; break;
            case GL_INVALID_FRAMEBUFFER_OPERATION: error = "INVALID_FRAMEBUFFER_OPERATION"; break;
			default:                               error = "other"; break;
        }
        //std::cout << error << " | " << file << " (" << line << ")" << std::endl;
		weston_log("kent, glCheckError. file:%s line:%d  error:%s\n", file, line, error);
    }
    return errorCode;
}
#define myglCheckError() glCheckError_(__FILE__, __LINE__)
```

使用：

```java
glBindFramebuffer(GL_FRAMEBUFFER, go->blurFilter.mPingFbo.fbo);
myglCheckError();
glViewport(0, 0, go->area.width, go->area.height);
myglCheckError();
```





## 捞取实时图片：glReadpixels 从缓冲区里

大招：可以获取  <font color='red'>任意Tex（buffer）在任意时刻 的图片</font>

> https://blog.csdn.net/June_we/article/details/123420398
>
> https://blog.csdn.net/u013412391/article/details/120565095  
>
> https://download.csdn.net/blog/column/12324820/132423172   **OpenGL调试时输出显存帧到图片的一些方法**
>
> > 从帧缓存读取像素
> >
> > 从纹理读取
> >
> > GraphicBuffer或ANativeWindowBuffer保存
>
> python批量将RGBA8888裸数据保存到png



## 截图 嵌入log里（图像与log时间、log内容的超精确对齐）-------万能

log与截图绑定死  -----> 则 代码位置与 截图绑死：

> 截图上加 log （1）截图文件名 加log、log时间戳   （2）TODO: 截图内部图像加 log！

优点：理论上，<font color='red'>可以像log一样，一行代码 + 跟一个截图</font>

效果：

>   <font color='red'>**把截图精确地嵌入log里，无任何误差的对齐**</font>！！！！！
>
>   万能性：<font color='red'> **理论上，显示层面的任何问题都可以用这个解决**！！！！！</font>
>
>   唯一缺点：dump对性能有影响  --------- 即观察会影响试验本身





%accordion%weston patch%accordion%

```java
// ---------------------------配置参数 start--------------------------------------------

char * path = "/tmp/plane_dump"; // when: 控制何时输出图片, 手动创建目录时 ----> 主控
int read_format = GL_BGRA_EXT; // 【】BGRA 格式读取; RGBA 格式读取 ----GL_RGBA

// ---------------------------配置参数 end-------------------------------------------

// ---------------------------固定部分 start--------------------------------------------
static int times = 0; // how much: 控制输出的图片个数
/**
 * 将 RGBA 图像数据写入文件。
 *
 * @param width  图像宽度
 * @param height 图像高度
 * @param frame  指示图像所在的帧数 & 多个图像是否在一帧内（即一组）
 * @param data   原始 RGBA 数据（每个像素4字节）
 * @return       成功返回 true，失败返回 false
 */
bool savePicture(int width, int height, int frame, char* code_tag, const int32_t* data) {
    weston_log("savePicture. width:%d height:%d\n", width, height);
    if (!data || width <= 0 || height <= 0) {
        fprintf(stderr, "Invalid input parameters.\n");
        return false;
    }


    // Check if the directory exists
    struct stat st;
    if (stat(path, &st) == -1) {
	times = 0;
        if (errno == ENOENT) {
            // Directory does not exist
            fprintf(stderr, "Error: Directory '%s' does not exist.\n", path);
            return false;
        } else {
            // Other error (e.g., permission issues)
            fprintf(stderr, "Error checking directory '%s': %s\n", path, strerror(errno));
            return false;
        }
    }

    times++;
    if (times > 800) {
	weston_log("kent, times > 800\n");
        return true;
    }

    char path_name[256];
    snprintf(path_name, 256, "%s/%03d_%03d_w_%d_h_%d_%s.argb",
            path, frame, times, width, height, code_tag);

    weston_log("save frame to %s\n", path_name);

    FILE* file = fopen(path_name, "wb");
    if (!file) {
        weston_log("Failed to open file for writing");
        return false;
    }

    // size_t totalBytes = width * height * sizeof(int32_t);
    //size_t written = fwrite(data,  sizeof(int32_t),  width * height, file);
    fwrite(data,  sizeof(int32_t),  width * height, file);

    // if (written != totalBytes) {
    //     fprintf(stderr, "Failed to write all image data to file.\n");
    //     fclose(file);
    //     return false;
    // }

    fclose(file);
    return true;
}

// 1、辅助函数
int32_t * outputValues_debug;
// @param frame  指示图像所在的帧数 & 多个图像是否在一帧内（即一组） ----------> 一帧可以dump多个图像了！！！！
// @param code_tag  指示代码的位置。可以是""，也可以是函数名
bool GLUtils_saveRender(int w, int h, int frame, char* code_tag) {
    if (w == 0 || h == 0) {
        return false;
    }
    weston_log("kent, GLUtils_saveRender, %d: %d, frame:%d, %s\n", w, h, frame, code_tag);
    // 使用malloc动态分配内存来替代std::vector
    if (!outputValues_debug) {
        outputValues_debug = (int32_t *)zalloc(w * h * sizeof(int32_t));
    }
	if (!outputValues_debug) {
		weston_log("Failed to allocate memory for outputValues_debug\n");
    	return false;
	}
    memset(outputValues_debug, 0, w * h * sizeof(int32_t));
    if (outputValues_debug == NULL) {
        fprintf(stderr, "Failed to allocate memory for outputValues_debug\n");
        return false;
    }

    // // 从帧缓冲区读取像素数据
    glPixelStorei(GL_PACK_ALIGNMENT, 4);
    glPixelStorei(GL_PACK_REVERSE_ROW_ORDER_ANGLE, GL_TRUE);
    glReadPixels(0, 0, w, h, read_format, GL_UNSIGNED_BYTE, outputValues_debug);

    // 调用保存图像的函数
    bool result = savePicture(w, h, frame,code_tag,outputValues_debug);


	// // // Just for test
	// for (int y = 0; y < h; y++) {
	// 	for (int x = 0; x < w; x++) {
	// 		if (x % 15 != 0) {  // Pick one out of 5 pixels
	// 			continue;
	// 		}
	// 		int index = (y * w + x) * 4; // 4 components per pixel
	// 		weston_log("Pixel (%d, %d): B=%d, G=%d, R=%d, A=%d\n",
	// 														x, y,
	// 														((unsigned char * )outputValues_debug)[index],
	// 														((unsigned char * )outputValues_debug)[index + 1],
	// 														((unsigned char * )outputValues_debug)[index + 2],
	// 														((unsigned char * )outputValues_debug)[index + 3]);
	// 	}
	// }


    // 不释放分配的内存
    // free(outputValues_debug);

    return result;
}
// ---------------------------固定部分 end--------------------------------------------
```

%/accordion%





------------------>使用方法：

```java
// 切换要读取的buffer
glBindFramebuffer(GL_FRAMEBUFFER, go->damage_filter_debug.composition_fbo.fbo);
glViewport(0, 0, go->area.width, go->area.height);

// 任意一个想要获取 GPU缓冲区图像的位置 加入：
GLUtils_saveRender(w, h, 1, "repiant_views_100");
```









### 安卓如何dump：

安卓修改参数配置区，即可：

```java
// ---------------------------配置参数 start--------------------------------------------
#define weston_log ALOGE
#define zalloc malloc
#include <sys/stat.h> // 添加这一行
#include <errno.h>    // 如果没有包含，也建议加上


char * path = (char*)"/data/plane_dump"; // when: 控制何时输出图片, 手动创建目录时 ----> 主控
int read_format = GL_BGRA_EXT; // 【】BGRA 格式读取; RGBA 格式读取 ----GL_RGBA
                               // 【】注意：对于安卓模拟器，必须使用GL_RGBA；mtk平台，使用GL_BGRA_EXT


// ---------------------------配置参数 end-------------------------------------------
```

安卓使用:

```java
GLUtils_saveRender(1440, 2960, 1, (char*)"repiant_views_100");
```



注意：

>   需要setenforce 0

关于read_format的确定：

>   看源码里glReadPixels到底用的是什么



### 规定：超精确对齐------dump文件名默认必须加时间戳、log内容

TODO 



### 定位案例 ------ 闪屏问题的暴力解法

用上述方法，可以得到：

>   <font color='red'>每一个layer图像 +  画layer的时间（ms级） +  画layer对应的log内容（layer的名字）</font>
>
>   ![image-20250914113107058](opengl.assets/image-20250914113107058.png)





## glReadPixels方法------github里的实现



```java
# include "stb_image_write.h"    ------> github

// Read pixels
std::vector<unsigned char> pixels( TEXTURE_WIDTH* TEXTURE_HEIGHT * 4);
glReadPixels(0, 0, TEXTURE_WIDTH, TEXTURE_HEIGHT, GL_RGBA, GL_UNSIGNED_BYTE, pixels.data());

// 保存为png
stbi_write_png("output.png", TEXTURE_WIDTH, TEXTURE_HEIGHT, 4, pixels.data(), 0);
```





规定：

> 新增的代码，如果调用了gl接口，必须加 myglCheckError2()去检查
>
> **<------------ 有时候，显示OK了，但是仍然存在 myglCheckError2可以获取到error的情况**！！！！！



## TODO  其他回捞函数



一些基础的获取接口：

glGetBufferParameteriv



## 向后输出-----颜色输出（shader级别）

向后输出，即上屏观察

### 例1，判断颜色：

```java
if ((color.r > 0.0) || (color.g > 0.0) || (color.b > 0.0)) { // 黑屏时，判断color的值是不是0
    gl_FragColor = color*0.01 + vec4(0.0, 0.4, 0.0, 0.8);
} else {
    gl_FragColor = color;
}
```



### 例2：判断alpha值：

```java
if (Alpha > 0.1 && Alpha < 0.3) {
	输出绿色
}
```



### 例3：判断一个位置变量的值：

```java
// 判断 uTexture_x_max
if (v_texcoord.x > (uTexture_x_max - 0.005) && v_texcoord.x < (uTexture_x_max + 0.005) && v_texcoord.y < 0.07) {
		gl_FragColor = vec4(1.0, 0.0, 0.0, 1.0);
		return;
	}
```

对应图像：

>   ![image-20250629220008117](opengl.assets/image-20250629220008117.png)





## 向后输出-----颜色输出（CPU级别）

画一个debugLine -------------------  机器

既然有了截图嵌入log里，为什么还需要debugLine？

>   截图确实可以精确嵌入log里 ----------> **计算机自己的精确自闭环**
>
>   但是 <font color='red'>截图还是无法与人眼完全对其，比如：**存在多帧的截图是一样的**</font>，到底上屏的那一帧，对应哪个dump？？



效果：

>   小范围内的精确对齐
>
>   <font color='red'>**相同截图在时间上做区别**</font>



## 向后输出-----时间戳输出_log时间ms级对齐（CPU级别）

屏幕上显示当前CPU时间 ----------> <font color='red'> **log时间  与 显示  在时间上ms级别对齐**</font>

SF:

>   <img src="opengl.assets/image-20250914235023691.png" alt="image-20250914235023691" style="zoom: 80%;" />
>
>   前提： 设置egl的引擎渲染 && GPU合成

weston：

>   <img src="opengl.assets/image-20250914235322481.png" alt="image-20250914235322481" style="zoom: 67%;" />



### weston 和 surfaceflinger

%accordion%固定功能代码（weston&SF都能使用）%accordion%

```java

//===========================start==========================
// 需要修改的参数
static float scale = 0.3; // 缩放因子,根据屏幕分辨率调整
static int offset_y = 500; // 数字整体向上偏移量,根据屏幕分辨率调整


//----------------一下参数固定不变
static int digit_space_pixel = 50; // 数字之间的间隔
static int tmp_offset_x = 0;
static int tmp_offset_y = 0;
const int digits[10][7] = { // 定义每个数字对应的七段状态: 1为亮，0为灭
    // a, b, c, d, e, f, g
    {1,1,1,1,1,1,0}, // 0
    {0,1,1,0,0,0,0}, // 1
    {1,1,0,1,1,0,1}, // 2
    {1,1,1,1,0,0,1}, // 3
    {0,1,1,0,0,1,1}, // 4
    {1,0,1,1,0,1,1}, // 5
    {1,0,1,1,1,1,1}, // 6
    {1,1,1,0,0,0,0}, // 7
    {1,1,1,1,1,1,1}, // 8
    {1,1,1,1,0,1,1}  // 9
};

struct Segment { // 每段的位置和大小
    int x, y, width, height;
};

int digit_width = 100; // 每个数字的宽度（根据 segments 设置）
int digit_height = 100;
struct Segment segments[7] = {
	// a: 顶部横段 (x, y, width, height)
	{10, 90, 50, 10},
	// b: 右上竖段
	{60, 50, 10, 40},
	// c: 右下竖段
	{60, 10, 10, 40},
	// d: 底部横段
	{10, 0, 50, 10},
	// e: 左下竖段
	{0, 10, 10, 40},
	// f: 左上竖段
	{0, 50, 10, 40},
	// g: 中间横段
	{10, 45, 50, 10}
};

//  数字有可能是上下颠倒的 -------> 这里做颠倒
//struct Segment segments[7] = {
//	// a: 顶部横段 (x, y, width, height)
//	{10, 90, 50, 10},
//	// b: 右上竖段
//	{60, 50, 10, 40},
//	// c: 右下竖段
//	{60, 10, 10, 40},
//	// d: 底部横段
//	{10, 0, 50, 10},
//	// e: 左下竖段
//	{0, 10, 10, 40},
//	// f: 左上竖段
//	{0, 50, 10, 40},
//	// g: 中间横段
//	{10, 45, 50, 10}
//};

bool has_segments_scaled = false;
void scale_segments(struct Segment *segments, int count) {
    for (int i = 0; i < count; ++i) {
        segments[i].x *= scale;
        segments[i].y *= scale;
        segments[i].width *= scale;
        segments[i].height *= scale;
    }
}

void draw_digit(int digit, int tmp_offset_x) {
	if (!has_segments_scaled) {
		scale_segments(segments, 7);
		has_segments_scaled = true;
	}

	if (digit < 0 || digit > 9) return; // 无效数字
	glEnable(GL_SCISSOR_TEST); // 启用裁剪测试
    for (int i = 0; i < 7; ++i) {
        if (digits[digit][i]) {
            glScissor(segments[i].x + tmp_offset_x, segments[i].y + tmp_offset_y, segments[i].width, segments[i].height);
            glClearColor(1.0, 0.0, 0.0, 1.0); // 红色
            glClear(GL_COLOR_BUFFER_BIT);
        }
    }
	glDisable(GL_SCISSOR_TEST);
}

void draw_number(int number) {
	tmp_offset_x +=digit_space_pixel*scale; 	// 时与分  之间的空格

	int digits_arr[10];
	int num_digits = 0;
	if (number == 0) {
		digits_arr[0] = 0;
		num_digits = 1;
	} else {
		int n = number;
		while (n > 0 && num_digits < 10) {
			digits_arr[num_digits++] = n % 10;
			n /= 10;
		}
	}

	// 数组逆序输出
	for (int i = num_digits - 1; i >= 0; --i) {
		draw_digit(digits_arr[i], tmp_offset_x);
		tmp_offset_x += (digit_width + 3)*scale; // 下一个数字的偏移，10为间隔
	}
}

#include <sys/time.h>
#include <time.h>

void get_time(int *h, int *m, int *s, int *ms) {
    struct timeval tv;
    struct tm *tm_info;

    gettimeofday(&tv, NULL);
    tm_info = localtime(&tv.tv_sec);

    *h = tm_info->tm_hour;
    *m = tm_info->tm_min;
    *s = tm_info->tm_sec;
    *ms = tv.tv_usec / 1000;
}

//===========================end==========================
```

%/accordion%



%accordion%具体使用（weston&SF都能使用）：%accordion%

```java
	int h, m, s, ms;
	get_time(&h, &m, &s, &ms);

	//===========================start 绘制数字==========================
	tmp_offset_x = 0; // 一轮操作，重置偏移
	tmp_offset_y = offset_y*scale;
	// 清理数字的背景
	glEnable(GL_SCISSOR_TEST);
	glScissor(0, tmp_offset_y, (digit_width + digit_space_pixel) * 10 * scale, digit_height * scale);
	glClearColor(1.0, 1.0, 1.0, 1.0); // 白色背景
	glClear(GL_COLOR_BUFFER_BIT);
	glDisable(GL_SCISSOR_TEST);

	draw_number(h);

	draw_number(m);

	draw_number(s);

	draw_number(ms);
	//===========================end 绘制数字==========================
```

%/accordion%



### 安卓命令录屏 带时间戳

注：**时间戳是精确的 ----------- 合成完的时间**

TODO:

```java
screenrecord  --bugreport 
```



## TODO 向后输出---------能做到log内容超精确对齐嘛？

思路1：如何画字母呢？

思路2： 时间戳（ms级模糊对齐） +    count数字_转颜色debugLine（精确对齐）





## TODO: 以上各种方法组合使用





## 思想：

像素数据对应的fd（像素数据一直在内存里）

>   ----> client  ----> weston ----> GPU（opengl调用）----> 处理后weston ----> drm  ----> 上屏

结论: <font color='red'>各个阶段，理论上都可以观察像素数据：</font>

方式：

>   <font color='red'> 向后输出：</font>shader 输出颜色观察     ------>  上屏
>
>   直接输出某个buffer或者Tex  ------>  上屏
>
>   <font color='red'>中间捞出来：</font>glReadpixels 缓冲区 回读像素  ------>  **反馈型！！！！王炸！！！**

-<font color='red'> 向后输出前提：</font>  上屏流程没有问题



## TODO: 思想------log时间对齐、log内容对齐

补充技巧：

>   TODO: dump截图的文件名上，加时间戳
>
>   TODO: 向后输出 + 时间戳







## 像素级操作：TODO

> 查： 像素级 判断
>
> 改：



对比两张图片

## shader编译错误信息的获取

参考：[官方代码](https://learnopengl.com/code_viewer_gh.php?code=includes/learnopengl/shader_s.h#:~:text=errors)：  

 COMPILE错误 与 LINK 错误

```java
   // utility function for checking shader compilation/linking errors.
    // ------------------------------------------------------------------------
    void checkCompileErrors(unsigned int shader, std::string type)
    {
        int success;
        char infoLog[1024];
        if (type != "PROGRAM")
        {
            glGetShaderiv(shader, GL_COMPILE_STATUS, &success);
            if (!success)
            {
                glGetShaderInfoLog(shader, 1024, NULL, infoLog);
                std::cout << "ERROR::SHADER_COMPILATION_ERROR of type: " << type << "\n" << infoLog << "\n -- --------------------------------------------------- -- " << std::endl;
            }
        }
        else
        {
            glGetProgramiv(shader, GL_LINK_STATUS, &success);
            if (!success)
            {
                glGetProgramInfoLog(shader, 1024, NULL, infoLog);
                std::cout << "ERROR::PROGRAM_LINKING_ERROR of type: " << type << "\n" << infoLog << "\n -- --------------------------------------------------- -- " << std::endl;
            }
        }
    }
```





## shade调试技巧

1、shader中数值判断：

```java
if ( 待判断数值 >  250.0) {
	// 改变颜色
	 color = ................
}
```

逼出来待判断数值：  ~~调整 250.0这个数值~~

2、用固定值 替代 非固定值：

对比两者

```java
//vec2 iResolution = vec2(1024.0, 600.0);                        
vec2 iResolution = univiewPortSize;                                   
```

3、多个窗口，选择一个观看即可





解构的万能方法：

> 多个变量中，取一个为固定值





## printf' in GLSL

https://stackoverflow.com/questions/3420558/printf-in-glsl

[调试输出， OpenGL4.3版本](https://blog.csdn.net/zjz520yy/article/details/83047042  )

[官网---   调试输出](https://learnopengl-cn.github.io/06 In Practice/01 Debugging/#:~:text=有效的工具。-,调试输出,-虽然没有glGetError  )





#   显存 

TODO:  <font color='red'>具体哪些会存在显存里？  </font>

​            用户使用的接口是什么？



结论：

> 1、arm上，显存用的就是内存（切割了内存的一部分作为显存）
>
> 2、**只有用到gpu的进程**（调用opengl、OpenCV）才会用到显存
>
> 3、每个进程显存的用量 是区分开的（虽然共用一个GPU）
>
> ​          对于双系统而言，~~linux侧角度： gpu_server进程显存的用量，就是Android总用量~~
>
> ​                                       Android内部角度：这个进程之间，怎么分布的？可以维测嘛？TODO





维测：

```java
sh-3.2# cat /proc/mtk_mali/gpu_memory
mali0                 793428   //使用量   //进程号
  kctx-0x0000000085e231c1       1876      17823   
  kctx-0x00000000ab5448d4      49405       5073    // 仪表app
  kctx-0x00000000b7ce29b1     658684       3777    // gpu_server
  kctx-0x00000000f1eb58e5      34073       3724    // egl
  kctx-0x0000000017b194f9      49381       3428    // weston
```





双系统：

> 1、3727这个进程统计的，就是全体Andorid占用的显存（即gpu_server使用的）
>
> 2、剩下的几个，都是yocot上的进程







补充：

> 1、**glReadPixel 读**的区域是**gpu的显存**（**模糊说法是 gpu缓冲区**）
>
> 2、不会绘制的buffer里！！！！！！！





## glBlitFramebuffer ------- opengl直接 copy Framebuffer 到另一个buffer上

即 copy一个图片到另一个buffer上

注意：**是硬件copy，不是软件copy（cpu copy）-----------> 速度非常快，us级别！！！！**



```
// copy texture Framebuffer without color 2 damage_filter_debug->composition_fbo
static struct gl_fbo_texture*
prepare_texture_without_color(struct weston_output *output, struct weston_blurFilter* damage_filter_debug)
{
		struct gl_output_state *go = get_output_state(output);
		// 先清理
		glBindFramebuffer(GL_FRAMEBUFFER, go->damage_filter_debug->composition_fbo.fbo);
		glClearColor(0.0, 0.0, 0.0, 0.0);
		glClear(GL_COLOR_BUFFER_BIT);
		glBlendFunc(GL_ONE, GL_ONE_MINUS_SRC_ALPHA);
		glViewport(0, 0, go->area.width, go->area.height);

		

		glBindFramebuffer(GL_READ_FRAMEBUFFER, 0);
		glBindFramebuffer(GL_DRAW_FRAMEBUFFER, go->damage_filter_debug->composition_fbo.fbo);

		// 拷贝颜色缓冲区
		glBlitFramebuffer(0, 0, go->area.width, go->area.height, 0, 0, go->area.width, go->area.height, GL_COLOR_BUFFER_BIT, GL_NEAREST);

		return &damage_filter_debug->composition_fbo;
}

```



## glBlitFramebuffer 复制/复制 + 翻转/颜色转换

前置设置：

```java
        glBindFramebuffer(GL_READ_FRAMEBUFFER, 0);
        glBindFramebuffer(GL_DRAW_FRAMEBUFFER, cp->cap_fbo_texture.fbo);
```

复制：

```java
    glBlitFramebuffer(0, 0, go->area.width, go->area.height,
	 		 0, 0, go->area.width, go->area.height,
	 		  GL_COLOR_BUFFER_BIT, GL_NEAREST);
```



复制 + 上下翻转：

```java
	glBlitFramebuffer(0, 0, go->area.width, go->area.height,
                  0, cp->cap_fbo_texture.height, cp->cap_fbo_texture.width, 0,
                  GL_COLOR_BUFFER_BIT, GL_NEAREST);
```







```java
			GBM_FORMAT_ARGB8888  与  GBM_FORMAT_BGRA8888 似乎反了
			安卓的bitmap只能吃argb的数据
```



特别注意：

> glBlitFramebuffer 可以做 GBM_FORMAT_ARGB8888 与 GBM_FORMAT_BGRA8888  转换 
>
> 跟申请的buffer format有关！







**完整操作：**

> ```java
> glBindFramebuffer(GL_READ_FRAMEBUFFER, 0);
> glBindFramebuffer(GL_DRAW_FRAMEBUFFER, cp->cap_fbo_texture.fbo);
> glBlitFramebuffer(0, 0, go->area.width, go->area.height,
>                0, cp->cap_fbo_texture.height, cp->cap_fbo_texture.width, 0,
>                GL_COLOR_BUFFER_BIT, GL_NEAREST);
> glBindFramebuffer(GL_FRAMEBUFFER, 0);
> ```
>
> 
>
> **具体含义：**
>
> ```java
> glBindFramebuffer(GL_READ_FRAMEBUFFER, 0);
> 
> 将读取源设置为默认的帧缓冲区（屏幕缓冲区）
> 0 表示默认帧缓冲区，即屏幕
> 
> glBindFramebuffer(GL_DRAW_FRAMEBUFFER, cp->cap_fbo_texture.fbo);
> 将绘制目标设置为自定义的 FBO（帧缓冲对象）
> cp->cap_fbo_texture.fbo 是一个离屏渲染缓冲区
> 
> glBlitFramebuffer(...)
> 执行帧缓冲区之间的像素块传输（blit 操作）
> 源区域：从 (0,0) 到 (go->area.width, go->area.height)
> 目标区域：从 (0, cp->cap_fbo_texture.height) 到 (cp->cap_fbo_texture.width, 0)
> 注意目标区域的 Y 坐标是颠倒的，这实现了垂直翻转效果
> GL_COLOR_BUFFER_BIT 表示复制颜色数据
> GL_NEAREST 表示使用最近邻插值进行缩放
> 
> glBindFramebuffer(GL_FRAMEBUFFER, 0);
> 恢复默认帧缓冲区绑定
> ```







# opengl实现截图（Android/weston）

必然：client给buffer

## 方式一：往给定buffer上绘制------GPU操作

参考：dma-egl

即：

> （1）weston侧创建fbo，
>
> （2）绑定buffer
>
> （2）填充buffer

截图：create_fbo_for_buffer

实现接口 TODO：

> request: pid + wl_buffer + callback(done的接口)





GPU截图好处：

> 1、快速-----us级别
>
> 2、<font color='red'>可以画到任意大小的目标buffer上 ----------> 即可以实现任意的放缩</font>



方式三：glblitFramebuffer， 见对应章节

注：<font color='red'> 像素的复制 -------->  没有 makeContext、栅格化、后处理等操作，效率非常高！！！！</font>







## 方式二：绘制完后，readpixel到给定 buffer上------CPU操作

即：

> （1）weston侧在原有的fbo上叠图（合成）
>
> （2）readpixel到 buffer上



## 方式三：glblit ------GPU操作





# 网站

正规的学习网站

> https://learnopengl.com/         学习网站
>
> https://learnopengl-cn.github.io/  对应的中文翻译网站



https://www.youtube.com/watch?v=1TVFHIQKCR0&list=PL0luF_aDUOooIB56NOFVTS4ahMzBHS_6z    视频教程

https://www.youtube.com/watch?v=W3gAzLwfIP0&list=PLlrATfBNZ98foTJPJ_Ev03o2oq3-GGOS2    英文视频教程

 API网站：

> https://docs.gl/             API网站  es2  es3 gl2 gl3 gl4
>
> https://blog.csdn.net/linjf520/article/details/106434989   中文



[湖广午王  OpenGLES系列文章（21篇）](https://blog.csdn.net/junzia/category_6462864.html)     

[OpenGL  基础](https://blog.csdn.net/u010281924/category_7841161.html   )

 [我的openGL demo](https://blog.csdn.net/a360940265a/article/details/88600962)

 [Android C++ OpenGL视频课程](https://edu.csdn.net/course/detail/19367?spm=1001.2101.3001.6650.14&utm_medium=distribute.pc_relevant.none-task-course-2%7Edefault%7EBlogCommendFromBaidu%7ERate-14-19367-blog-88880831.235%5Ev43%5Econtrol&depth_1-utm_source=distribute.pc_relevant.none-task-course-2%7Edefault%7EBlogCommendFromBaidu%7ERate-14-19367-blog-88880831.235%5Ev43%5Econtrol&utm_relevant_index=21   )      

[Android OpenGL ES教学视频](https://www.bilibili.com/video/BV1yx41187GN/?spm_id_from=333.337.search-card.all.click&vd_source=3eebd10b94a8a76eaf4b78bee8f23884  )------------->  TODO: 这里有教蒙板

[OpenGL.Shader：1-重新认识Android上OpenGL（纯Cpp）](https://blog.csdn.net/a360940265a/article/details/88600962)  



[中文视频教程，shader的画法](https://www.bilibili.com/video/BV1LV411b7uE?p=1&spm_id_from=pageDriver&vd_source=3eebd10b94a8a76eaf4b78bee8f23884   )

 [西川善司的3D图形技术概念和渲染管线的处理](https://blog.csdn.net/qq_43331089/article/details/124200849   )



[opengl 渲染管线](https://blog.csdn.net/pizi0475/article/details/103143328)

https://www.shaderfans.com/  全量网站

>   [S h a d e r  F a n s](https://www.shaderfans.com/)
>
>   [目录](javascript:;) [工具册](javascript:;)
>
>   ### 查询手册
>
>   -   [WebGL 官方主页](https://www.khronos.org/api/webgl)
>   -   [OpenGL ES3 官方文档](https://www.khronos.org/registry/OpenGL-Refpages/es3.0/)
>   -   [可视化查询表(部分)](https://thebookofshaders.com/glossary/)
>   -   [docs.GL](https://docs.gl/)
>
>   ### 在线教程
>
>   -   [The Book Of Shaders](https://thebookofshaders.com/?lan=ch)
>   -   [WebGL Fundamentals](https://webglfundamentals.org/)
>   -   [WebGL2 Fundamentals](https://webgl2fundamentals.org/)
>   -   [Three.js Manual](https://threejs.org/manual/)
>   -   [Learn OpenGL](https://learnopengl-cn.github.io/)
>
>   ### 视频教程
>
>   -   [线性代数的本质](https://www.bilibili.com/video/BV1ys411472E/?vd_source=f7b7c2a087524f180bc8916c6d5ab8b8)
>   -   [GAMES101-现代计算机图形学入门](https://www.bilibili.com/video/BV1X7411F744)
>   -   [GAMES202-高质量实时渲染](https://www.bilibili.com/video/BV1YK4y1T7yY)
>   -   [技术美术百人计划](https://space.bilibili.com/7398208/channel/seriesdetail?sid=1067039)
>
>   ### 在线可视化
>
>   -   [ShaderToy](https://www.shadertoy.com/browse)
>   -   [GlslSandbox](http://glslsandbox.com/)
>   -   [VertexShaderArt](https://www.vertexshaderart.com/)
>   -   [ShaderFrog](https://shaderfrog.com/app/)
>   -   [Sketch-Threejs](https://ykob.github.io/sketch-threejs/)
>
>   ### 图形大拿
>
>   -   [Inigo Quilez](http://www.iquilezles.org/index.html) (ShaderToy 创始人)
>   -   [Steven Wittens](http://acko.net/) (MathBox 作者)
>   -   [Mr.doob](https://github.com/mrdoob) (Three.js 作者)
>   -   [Patricio Gonzalez Vivo](http://patriciogonzalezvivo.com/) (TheBookOfShader 作者)
>   -   [Mike Bostock](https://bost.ocks.org/mike/) (D3.js 作者)
>   -   [Tyler Hobbs](https://tylerxhobbs.com/) (图形艺术家)
>   -   
>
>   ### 辅助工具
>
>   -   [Graphtoy](http://www.iquilezles.org/apps/graphtoy/) (公式可视化)
>   -   [Calculator](https://www.desmos.com/calculator) (同左)
>   -   [Photomosh](https://photomosh.com/) (滤镜效果编辑)
>   -   [GL-Transition](https://gl-transitions.com/) (转场效果编辑)
>   -   [ShaderToy](https://www.shadertoy.com/new) (Shader 在线编辑)
>   -   [Creators 3D](https://www.creators3d.com/online-viewer) (3D模型在线查看器)



# TODO：

opengl 与surface的关系，尤其是opengl  与 **GLSurfaceView** 的关系





# 书籍

 [OPENGL ES 3.0编程指南.pdf](opengl.assets\OPENGL ES 3.0编程指南.pdf) 



# opengl 与skia的联系与区别（个人理解）

 1、联系：

>   skia 底层是   cpu绘制（硬件加速时，底层OpenGL ,GPU绘制）

 2、区别：

|      | skia                                                         | OpenGL                                                       |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 优点 | -<font color='red'> skia标准化做的很好</font>(画圆，画点  画线接口很好用) | <font color='red'>能力非常强，3d酷炫能力</font>              |
| 缺点 |                                                              | EGL接口很难用  & 画圆画线没有现成的接口                      |
|      | ~~自然，所以client 用skia 画标准控件~~                       | 自然，(1) <font color='red'>主要用来合成，</font>用到了贴图Texture<br />           (2) client渲染酷炫的东西（标准化skia没法完成的，比如3d） |

​       

 ~~详见[Skia引擎API整理介绍](https://www.cnblogs.com/ququer/archive/2012/05/03/2480345.html))：~~

[使用参考]: 







# Mesa(OpenGL的最优实现)

## 环境 & 编译

### 与weston12的匹配关系：

>   weston12  -----------------    OpenGL ES 3.1 Mesa 23.0.4           **完美匹配**
>
>   ​										     OpenGL ES 2.0  Mesa 21     也可以匹配
>
>   weston12 ----------------- OpenGL ES 3.2     Mesa 23.2.1  也能匹配



~~版本查看：~~

>   ```java
>   环境中查看opengl ES 版本：
>   
>       $ glxinfo | grep "OpenGL ES"
>       OpenGL ES profile version string: OpenGL ES 3.2 Mesa 23.2.1 (git-49a47f187e)
>       OpenGL ES profile shading language version string: OpenGL ES GLSL ES 3.20
>   ```



### 编译

代码下载：

```java
参考： https://blog.csdn.net/vviccc/article/details/126104486   Linux aarch64交叉编译之mesa图形库  ----> 与weston的交叉编译一样

源码： https://gitlab.freedesktop.org/mesa/mesa/
```

依赖安装：

```java
sudo apt install clang llvm libclang-dev
sudo apt install libclc-dev   pkg-config
sudo apt install libdrm-intel1 libdrm-dev libxcb-glx0-dev libxcb-dri2-0-dev   libxshmfence-dev   
sudo apt install libxcb-dri3-dev  libxcb-present-dev   llvm-dev  libxxf86vm-dev
cargo install bindgen-cli  -----> 似乎不重要！！！？？？
    
 sudo apt install glslang-tools rustc
```

切换到

>   remotes/origin/23.0



想要weston调用mesa的EGL库：

>   1、自然，就要把mesa编译结果安装到weston_install下
>
>   2、自然，先编译mesa，再编译weston（基于mesa的结果）







## 代码结构

```java
├── bin # 一些python和shell脚本类工具
│   └── pick # git cherry-pick相关的python脚本
├── build-support
├── docs # 文档
│   ├── relnotes # release notes
│   └── specs # Mesa相关的OpenGL扩展规范
│       └── OLD
├── doxygen
├── include # 公用的OpenGL头文件
│   ├── c11
│   ├── CL
│   ├── D3D9
│   ├── d3dadapter
│   ├── drm-uapi
│   ├── EGL
│   ├── GL
│   │   └── internal
│   ├── GLES
│   ├── GLES2
│   ├── GLES3
│   ├── HaikuGL
│   ├── KHR
│   ├── pci_ids
│   └── vulkan
├── src
│   ├── amd # AMD相关的源代码
│   │   ├── addrlib # common sources for creating images, (calculate texture addresses ??)
│   │   │   ├── inc
│   │   │   └── src
│   │   │       ├── chip
│   │   │       │   ├── gfx10
│   │   │       │   ├── gfx9
│   │   │       │   └── r800
│   │   │       ├── core
│   │   │       ├── gfx10
│   │   │       ├── gfx9
│   │   │       └── r800
│   │   ├── common # common code between RADV, randeonsi and ACO
│   │   ├── compiler # ACO shader compiler
│   │   ├── llvm # common code between RADV and radeonsi for compiling shaders using LLVM
│   │   ├── registers # register definitions
│   │   └── vulkan # RADV Vulkan implementation for AMD Southern Island and newer
│   │       └── winsys
│   │           ├── amdgpu
│   │           └── null
│   ├── broadcom
│   │   ├── cle
│   │   ├── clif
│   │   ├── common
│   │   ├── compiler
│   │   ├── drm-shim
│   │   └── qpu
│   ├── compiler # Common utility sources for different compilers
│   │   ├── glsl # the GLSL IR and compiler
│   │   │   └── glcpp
│   │   ├── nir # the NIR IR and compiler
│   │   └── spirv # the SPIR-V compiler
│   ├── drm-shim
│   ├── egl # EGL library sources
│   │   ├── drivers # EGL drivers
│   │   │   ├── dri2
│   │   │   └── haiku
│   │   ├── generate
│   │   ├── main # main EGL library implementation. This is where all the EGL API functions are implemented, like eglCreateContext().
│   │   └── wayland
│   │       └── wayland-drm
│   ├── etnaviv
│   │   ├── drm
│   │   └── drm-shim
│   ├── freedreno # Qualcomm Adreno-specific sources(高通)
│   │   ├── drm
│   │   ├── drm-shim
│   │   ├── fdl # mipmap layout manager
│   │   ├── ir3
│   │   ├── perfcntrs
│   │   ├── registers
│   │   └── vulkan # Turnip is a Vulkan implementation for Qualcomm Adreno
│   ├── gallium # Galllium3D source code
│   │   ├── auxiliary # Gallium suport code
│   │   │   ├── cso_cache # Constant State Objects Cache. Used to filter out redundant state
│   │   │   │             # changes between frontends and drivers.
│   │   │   ├── draw # Software vertex processing and primitive assembly module.
│   │   │   │        # This include vertex program execution, clipping, culling and optional
│   │   │   │        # stages for drawing wide lines, stippled lines, polygon stippling, two-sided
│   │   │   │        # lighting, etc. Intended for use by drivers for hardware that does not have
│   │   │   │        # vertex shaders. Geometry shaders will also be implemented in this module. 
│   │   │   │ 
│   │   │   ├── driver_ddebug
│   │   │   ├── driver_noop
│   │   │   ├── driver_rbug # Gallium remote debug utility ???
│   │   │   ├── driver_trace
│   │   │   ├── gallivm # LLVM module for Gallium. For LLVM-based compilation, optimization and 
│   │   │   │           # code generation for TGSI shaders. Incomplete.??
│   │   │   │           
│   │   │   ├── hud # Heads-Up Display, an overlay showing GPU statistics
│   │   │   ├── indices
│   │   │   ├── nir
│   │   │   ├── os
│   │   │   ├── pipebuffer # utility module for managing buffers
│   │   │   ├── pipe-loader
│   │   │   ├── postprocess
│   │   │   ├── rbug
│   │   │   ├── renderonly
│   │   │   ├── rtasm # run-time assembly/machine code generation. Currently there's run-time code
│   │   │   │         # generation for x86/SSE, PowerPC and Cell SPU.
│   │   │   ├── target-helpers
│   │   │   ├── tgsi # TG Shader Infrastructure. Code for encoding, manipulating and 
│   │   │   │        # interpreting GPU programs.
│   │   │   ├── translate # module for translating vertex data from one format to another
│   │   │   ├── util # assorted utilities for arithmetic, hashing, surface creation, 
│   │   │   │        # memory management, 2D blitting, simple rendering, etc.
│   │   │   └── vl # utility code for video decode/encode
│   │   ├── docs # 里面有个pipeline.txt需要仔细读一下
│   │   │   └── source
│   │   │       ├── cso
│   │   │       ├── drivers
│   │   │       │   ├── freedreno
│   │   │       │   └── openswr
│   │   │       └── exts
│   │   ├── drivers # Gallium3D device drivers
│   │   │   ├── etnaviv # Driver for Vivante.
│   │   │   │   └── hw
│   │   │   ├── freedreno # Driver for Qualcomm Adreno
│   │   │   │   ├── a2xx
│   │   │   │   ├── a3xx
│   │   │   │   ├── a4xx
│   │   │   │   ├── a5xx
│   │   │   │   ├── a6xx
│   │   │   │   └── ir3
│   │   │   ├── i915 # Driver for Intel i915/i945.
│   │   │   ├── iris # Driver for Intel gen 8 (Broadwell) and newer.
│   │   │   ├── kmsro #
│   │   │   ├── lima # Driver for ARM Mali-400 (Utgard) series.
│   │   │   │   ├── ir
│   │   │   │   │   ├── gp
│   │   │   │   │   └── pp
│   │   │   │   └── standalone
│   │   │   ├── llvmpipe # Software driver using LLVM for runtime code generation.
│   │   │   ├── nouveau # Driver for NVIDIA GPUs.
│   │   │   │   ├── codegen
│   │   │   │   │   └── lib
│   │   │   │   ├── nv30
│   │   │   │   ├── nv50
│   │   │   │   └── nvc0
│   │   │   │       └── mme
│   │   │   ├── panfrost # Driver for ARM Mali Txxx (Midgard) and Gxx (Bifrost) GPUs.
│   │   │   │   └── nir
│   │   │   ├── r300 # Driver for ATI R300 - R500.
│   │   │   │   └── compiler
│   │   │   ├── r600 # Driver for ATI/AMD R600 - Northern Island (Terascale).
│   │   │   │   └── sb
│   │   │   ├── radeon # Shared module for the r600 and radeonsi drivers.
│   │   │   ├── radeonsi # Driver for AMD Southern Island and newer (GCN, RDNA).
│   │   │   ├── softpipe # Software reference driver.
│   │   │   ├── svga #  Driver for VMware’s SVGA virtual GPU.
│   │   │   │   ├── include
│   │   │   │   └── svgadump
│   │   │   ├── swr # Software driver with massively parellel vertex processing.
│   │   │   │   └── rasterizer
│   │   │   │       ├── archrast
│   │   │   │       ├── codegen
│   │   │   │       │   └── templates
│   │   │   │       ├── common
│   │   │   │       ├── core
│   │   │   │       │   └── backends
│   │   │   │       ├── jitter
│   │   │   │       │   ├── functionpasses
│   │   │   │       │   └── shader_lib
│   │   │   │       └── memory
│   │   │   ├── tegra # Driver for NVIDIA Tegra GPUs.
│   │   │   ├── v3d # Driver for Broadcom VideoCore 5 and newer.
│   │   │   ├── vc4 # Driver for Broadcom VideoCore 4.
│   │   │   │   └── kernel
│   │   │   ├── virgl # Driver for Virtio virtual GPU of QEMU.
│   │   │   └── zink # Driver that uses Vulkan for rendering.
│   │   │       └── nir_to_spirv
│   │   ├── include # Gallium3D header files which define the Gallium3D interfaces
│   │   │   ├── pipe
│   │   │   └── state_tracker
│   │   ├── state_trackers # fontends?  These implement various libraries using the device drivers
│   │   │   ├── clover # OpenCL frontend
│   │   │   │   ├── api
│   │   │   │   ├── core
│   │   │   │   ├── llvm
│   │   │   │   │   └── codegen
│   │   │   │   ├── nir
│   │   │   │   ├── spirv
│   │   │   │   └── util
│   │   │   ├── dri # Meta frontend for DRI drivers, see mesa/state_tracker
│   │   │   ├── glx # Meta frontend for GLX
│   │   │   │   └── xlib
│   │   │   ├── hgl # Haiku OpenGL
│   │   │   ├── nine # D3D9 frontend, see targets/d3dadapter9
│   │   │   ├── omx # OpenMAX Bellagio frontend
│   │   │   │   ├── bellagio
│   │   │   │   └── tizonia
│   │   │   ├── osmesa # Off-screen OpenGL rendering library
│   │   │   ├── va # VA-API frontend
│   │   │   ├── vdpau # VDPAU frontend
│   │   │   ├── wgl # Windows WGL frontend
│   │   │   ├── xa # XA frontend
│   │   │   └── xvmc # XvMC frontend
│   │   ├── targets # These control how the Gallium code is compiled into different libraries.
│   │   │   │       # Each of these roughly corresponds to one frontend.  
│   │   │   ├── d3dadapter9 # d3dadapter9.so for Wine
│   │   │   ├── dri # libgallium_dri.so loaded by libGL.so
│   │   │   ├── graw-gdi # 'graw' means ' raw Gallium interface without a frontend'
│   │   │   ├── graw-null
│   │   │   ├── graw-xlib
│   │   │   ├── haiku-softpipe
│   │   │   ├── libgl-gdi
│   │   │   ├── libgl-xlib
│   │   │   ├── omx
│   │   │   ├── opencl
│   │   │   ├── osmesa
│   │   │   ├── pipe-loader
│   │   │   ├── va
│   │   │   ├── vdpau
│   │   │   ├── xa
│   │   │   └── xvmc
│   │   ├── tools
│   │   │   └── trace
│   │   └── winsys # The device drivers are platform-independent, the winsys connects them to 
│   │       │      # various platforms. There is usually one winsys per device family, and within
│   │       │      # the winsys directory there can be multiple flavors connecting to different
│   │       │      # platforms
│   │       ├── amdgpu
│   │       │   └── drm
│   │       ├── etnaviv
│   │       │   └── drm
│   │       ├── freedreno
│   │       │   └── drm
│   │       ├── i915
│   │       │   └── drm
│   │       ├── iris
│   │       │   └── drm
│   │       ├── kmsro
│   │       │   └── drm
│   │       ├── lima
│   │       │   └── drm
│   │       ├── nouveau
│   │       │   └── drm
│   │       ├── panfrost
│   │       │   └── drm
│   │       ├── radeon
│   │       │   └── drm
│   │       ├── svga
│   │       │   └── drm
│   │       ├── sw
│   │       │   ├── dri
│   │       │   ├── gdi # Windows
│   │       │   ├── hgl
│   │       │   ├── kms-dri
│   │       │   ├── null
│   │       │   ├── wrapper
│   │       │   └── xlib # indirect rendering on X Window System
│   │       ├── tegra
│   │       │   └── drm
│   │       ├── v3d
│   │       │   └── drm
│   │       ├── vc4
│   │       │   └── drm
│   │       └── virgl
│   │           ├── common
│   │           └── drm
│   ├── gbm # Generic Buffer Manager is memory allocator for device
│   │   ├── backends
│   │   │   └── dri
│   │   └── main
│   ├── getopt
│   ├── glx # The GLX library code for building libGL.so using DRI drivers.
│   │   ├── apple
│   │   └── windows
│   ├── hgl
│   ├── imgui
│   ├── intel # Intel-specific source
│   │   ├── blorp # BLit Or Resolve Pass is blit and HiZ resolve framework
│   │   ├── common
│   │   ├── compiler
│   │   ├── dev
│   │   ├── genxml
│   │   ├── isl
│   │   ├── perf
│   │   ├── tools
│   │   │   └── imgui
│   │   └── vulkan # Anvil is a Vulkan implementation for Intel gen 7(Ivy Bridge) and newer
│   ├── loader # Used by libGL.so to find and load the appropriate DRI driver.
│   ├── mapi # Mesa APIs
│   │   ├── es1api
│   │   ├── es2api
│   │   ├── glapi # OpenGL API dispatch layer. This is where all the GL entrypoints like glClear,
│   │   │   │     # glBegin, etc. are generated, as well as the GL dispatch table. All GL function
│   │   │   │     # calls jump through the dispatch table to functions found in main/.
│   │   │   │ 
│   │   │   ├── gen
│   │   │   └──registry
│   │   ├── new
│   │   └── shared-glapi
│   ├── mesa # Main Mesa sources
│   │   ├── drivers # Mesa drivers(not used with Gallium)
│   │   │   ├── common # code which may be shared by all drivers
│   │   │   ├── dri # Direct Rendering Infrastructure drivers
│   │   │   │   ├── common # code shared by all DRI drivers
│   │   │   │   ├── i915 # driver for Intel i915/i945
│   │   │   │   ├── i965 # driver for Intel i965
│   │   │   │   ├── nouveau # driver for nVidia nv04/nv10/nv20
│   │   │   │   ├── r200 # driver for ATI R100
│   │   │   │   │   └── server
│   │   │   │   ├── radeon # driver for ATI R200
│   │   │   │   │   └── server
│   │   │   │   └── swrast # software rasterizer driver the uses the swrast module
│   │   │   ├── osmesa # off-screen software driver
│   │   │   └── x11 # Xlib-based software driver
│   │   ├── main # The core Mesa code(mainly state management)
│   │   ├── math # vertex array translation and transformation code(not used with Gallium)
│   │   ├── program # Vertex/fragment shader and GLSL compiler code
│   │   ├── sparc # Assembly code/optimizations for SPARC systems(not used with Gallium)
│   │   ├── state_tracker # Translator from Mesa to Gallium. This is basically a Mesa device
│   │   │   			  # driver the speaks to Gallium. This directory may be moved to 	
│   │   │                 # src/mesa/drivers/gallium at some point.
│   │   ├── swrast # Software rasterization module. For drawing points, lines, triangles,
│   │   │          # bitmaps, images, etc. in software. (not used with Gallium)
│   │   ├── swrast_setup # Software primitive setup. Does things like polygon culling, 
│   │   │                # glPolygonMode, polygon offset, etc. (not used with Gallium)
│   │   ├── tnl # Software vertex Transformation and Lighting. (not used with Gallium)
│   │   ├── tnl_dd # TNL code for device drivers. (not used with Gallium)
│   │   ├── vbo # Vertex Buffer Object code. All drawing with glBegin/glEnd, glDrawArrays,
│   │   │       # display lists, etc. goes through this module. The results is a well-defined
│   │   │       # set of vertext arrays which are passed to the device driver (or tnl module)
│   │   │       # for rendering.
│   │   ├── x86 # Assembly code/optimizations for 32-bit x86 systems(not used with Gallium)
│   │   │   └── rtasm
│   │   └── x86-64 # Assembly code/optimizations for 64-bit x86 systems(not used with Gallium)
│   ├── panfrost # Panfrost-specific sources(for ARM Mali Midgard and Bifrost GPUs).
│   │   ├── bifrost # shader compiler for the Bifrost generation GPUs
│   │   ├── encoder
│   │   ├── include
│   │   ├── midgard # shader compiler for the Midgard generations GPUs
│   │   ├── pandecode
│   │   └── shared # shared Mali code between Lima and Panfrost
│   ├── util # Various utility codes
│   │   ├── format
│   │   ├── sha1
│   │   └── xmlpool
│   └── vulkan # Common code for Vulkan drivers
│       ├── overlay-layer
│       ├── registry
│       ├── util
│       └── wsi
└── subprojects

```



参考

>  https://blog.csdn.net/fengningning/article/details/111412243 Mesa代码结构分析
>
>  >   local   https://kenttj.github.io/markdownbook/0_%E5%9B%BE%E5%BD%A2%E7%B3%BB%E7%BB%9F/1_Render%E7%B3%BB%E7%BB%9F/opengl.assets/ef76f7488e7c9a588c2a916446f55993.html
>
>  https://docs.mesa3d.org/sourcetree.html#source-code-tree           官网给出的代码结构

 











## 参考

https://docs.mesa3d.org/sourcetree.html#source-code-tree      官网的[Documentation](https://docs.mesa3d.org/index.html)

https://www.mesa3d.org/



https://winddoing.github.io/post/39ae47e2.html    mesa 框架与目录结构

https://blog.csdn.net/u012839187/article/details/120844766     Linux GPU系列-05-MESA架构 [转载]

https://blog.csdn.net/HaoBBNuanMM/article/details/109054106   【架构分析】MESA （EGL/GLES）架构分析  ------> 好文！！！

https://crab2313.github.io/      [MESA源码分析：EGL](https://crab2313.github.io/post/mesa-egl/)        [MESA源码分析：GBM](https://crab2313.github.io/post/mesa-gbm/)

 https://blog.csdn.net/tkwxty/category_12685596.html      Mesa框架学习 -----> 系列文章

>   [Android环境下Mesa初始化流程重学习之eglCreateContext](https://blog.csdn.net/tkwxty/article/details/139273226)
>
>   [Mesa GL Dispatch分发分析与理解](https://blog.csdn.net/tkwxty/article/details/139272231)
>
>   

https://gitlab.freedesktop.org/mesa   官网

https://blog.csdn.net/leionway/article/details/102349382   mesa 源码分析



https://blog.csdn.net/fengningning/category_10663771.html    mesa系列





# 面试问题

## 高斯模糊的优化

1、高斯核的正交性拆解：N*N -------> 2N

2、降采样 & 升采样：

宽高 -------> 1/2 宽高(<font color='red'>在1/4区域内做高斯模糊，gpu算力降为1/4</font>)   ------------> 升采样：拉回 宽高

