# 需要的工具

1. GDB

   ```cmd
   sudo apt install gdb
   ```

   - Linux下调试C++ 的核心工具

2. 强烈推荐：Valgrind 和 Ctags

   ```cmd
   sudo apt install valgrind 
   sudo apt install exuberant-ctags
   ```

3. 基础编译依赖

   ```cmd
   sudo apt install build-essential cmake make bison flex pkg-config
   ```



# 编译指令

```cmd
make BUILD_TYPE=debug -j$(nproc)
```





# 编译

## 1. 找到可执行文件

```
find . -name vpr -type f -executable
```



## 2. 准备一次能跑通的命令









# 可视化页面调试

1. ubuntu安装 vscode

   ```bash
   udo snap install code --classic
   ```

2. 创建 launch.json 文件

   ```json
   {
       "version": "0.2.0",
       "configurations": [
           {
               "name": "Debug VPR (Power)",
               "type": "cppdbg",
               "request": "launch",
               "program": "${workspaceFolder}/BUILD_debug/vpr/vpr",
               "args": [
                   // 这里替换成你实际运行 vpr 时的参数
                   // 例如：
                   // "arch.xml",
                   // "circuit.blif",
                   // "--power",
                   // "--activity_file", "act.act",
                   // "--tech_properties", "tech.xml"
               ],
               "stopAtEntry": false,
               "cwd": "${workspaceFolder}",
               "environment": [],
               "externalConsole": false,
               "MIMode": "gdb",
               "setupCommands": [
                   {
                       "description": "为 gdb 启用整齐打印",
                       "text": "-enable-pretty-printing",
                       "ignoreFailures": true
                   }
               ],
               "preLaunchTask": "" // 如果不需要在调试前自动编译，就留空
           }
       ]
   }
   ```

   