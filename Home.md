### 背景
大多数公司拥有自己的核心框架，并且希望使用框架的人能便捷的使用，不需要花过多的时间再项目搭建上面，所以很多公司会有自己框架的`cli`, 比如`vue`或者`react`等的对应`cli`
### 核心步骤说明
1. 初始化项目
2. 编写命令行指令
3. 通过终端获取用户配置
4. 根据配置实现模板获取
5. 发布`cli`
### 核心npm包
1. `inquirer` 用户交互，获取参数工具
2. `commander` 自定义命令行指令工具
3. `chalk` 命令行美化工具
4. `ora` 命令行 `loading` 动效
5. `cross-spawn` 跨平台 `shell` 工具  
> 注： 以上工具非必要，根据需求选择

### 操作步骤
* 明确`cli`需求
  1. 希望通过`common-frontend-builder create [option] <projectName>`指令生成模板
  2. 根据用户选择的模板类型，下载对应的模板到指定的文件夹内
* 新建文件夹并且使用`npm init`初始化
```shell
$ mkdir common-frontend-builder && cd common-frontend-builder
$ npm init
```  
* 修改`package.json`，确定指令入口文件
```json
  {
    "name": "common-frontend-builder",
    "version": "1.0.0",
    "description": "common cli test",
    "bin": "./bin/cli.js", // 确定命令执行入口文件
    "scripts": {
      "test": "echo \"Error: no test specified\" && exit 1"
    },
    "repository": {
      "type": "git",
      "url": "git+https://github.com/ChanphyChin/cli.git"
    },
    "author": "Chanphy",
    "license": "MIT",
    "bugs": {
      "url": "https://github.com/ChanphyChin/cli/issues"
    },
    "homepage": "https://github.com/ChanphyChin/cli#readme",
    "engines": {
      "node": ">=14"
    },
    "dependencies": {
      "chalk": "^5.0.1",
      "commander": "^9.2.0",
      "cross-spawn": "^7.0.3",
      "inquirer": "^8.2.2",
      "spinnies": "^0.5.1"
    }
  }
```
* 根据命令执行入口文件创建对应文件
* 使用`commander`编写指令 
```shell
$ yarn add commander # or npm install commander
```  
`bin/cli.js`
```javascript
#! /usr/bin/env node
// #! /usr/bin/env node  为shell脚本的sha-bang解释，告诉shell使用环境变量中的node去执行
const { program } = require('commander');
program
  .command('create <projectName>')
  .description('create a new project')
  .option('-f, --force', 'overwrite target directory if it exist')
  .action(async(projectName, options) => {
    // 获取到用户
    console.log(projectName, options)
  })

  program.parse();
```
![图片](https://raw.githubusercontent.com/ChanphyChin/static/master/Snipaste_2022-04-20_16-21-00.png)
* 使用`inquirer`让用户选择模板类型
```shell
$ yarn add inquirer # or npm install inquirer
```  
`bin/cli.js`
```javascript
#! /usr/bin/env node
// #! /usr/bin/env node  为shell脚本的sha-bang解释，告诉shell使用环境变量中的node去执行
const { program } = require('commander');
const inquirer = require('inquirer');
program
  .command('create <projectName>')
  .description('create a new project')
  .option('-f, --force', 'overwrite target directory if it exist')
  .action(async(projectName, options) => {
    // 获取到用户
    console.log(projectName, options)
    
    let { templateName } = await  await inquirer.prompt([
      {
        name: 'templateName',
        type: 'list',
        message: 'select type of template you want:',
        choices: [
          { 
            name: 'vue',
            value: 'vue'
          },
          { 
            name: 'react',
            value: 'react'
          },
        ]
      }
    ]);
    console.log(templateName)
  })
```  

![图片](https://raw.githubusercontent.com/ChanphyChin/static/master/Snipaste_2022-04-20_16-36-42.png)  

![图片](https://raw.githubusercontent.com/ChanphyChin/static/master/Snipaste_2022-04-20_16-36-57.png)

* 拿到配置信息，那么就可以通过配置把模板下载到用户指定的文件夹中
1. 模板来源可以是来自你`cli`里面的某个文件夹，或者是其他远程仓库的地址，如果是远程地址那么得用`download-git-repo`发起请求，或者`shelljs`进行命令行克隆操作
2. 通过配置，需要在用户本地新建文件夹，删除文件夹等操作，需要查询`nodejs`对应的`api`
3. [移步相对完整示例源码](https://github.com/ChanphyChin/cli)
* 本地调试
在cli文件夹执行
```shell
$ npm link
```
那么在全局就可以使用`common-frontend-builder`命令了
最后调试完再
```shell
$ npm unlink
```
* 发布包到`npm`
