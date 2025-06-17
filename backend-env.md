## 一、前期准备

### 预先安装软件列表

|   |           |版本 | 必须 | 说明                                          |
| - | ----------|--- | ---- | --------------------------------------------- |
| 1 | Postgresql| >=14 | 是   | 安装扩展（可选）：pgvector、Apache AGE
| 2 | neo4j| >=5.26.4 | 否   | 支持向量及图谱，可分别用来代替pgvector及Apache AGE，如果不安装pg的扩展，则必须安装neo4j
| 3 | JDK |>=17     | 是   |                                               |
| 4 | Redis| >3   | 是   |                                               |
| 5 | Maven| >=3.8   | 是   |                                               |

### 大模型Api所需要的key

`以下平台的API信息至少选择1个`

+ deepseek

获取Api key：[https://platform.deepseek.com/api_keys](https://platform.deepseek.com/api_keys)

+ Openai

注册后可以在这里生成secret_key：[https://platform.openai.com/settings/profile?tab=api-keys](https://platform.openai.com/settings/profile?tab=api-keys)

+ 灵积

获取api_key：[https://dashscope.aliyun.com/](https://dashscope.aliyun.com/)

+ 硅基流动

获取Api密钥：[https://cloud.siliconflow.cn/account/ak](https://cloud.siliconflow.cn/account/ak)

+ 千帆

获取api_key、secret_key：[https://qianfan.cloud.baidu.com/](https://qianfan.cloud.baidu.com/)

+ Ollama

只需要启动ollama，无需key

### 代理工具

如国内访问openai和google搜索，则需要使用代理

## 二、开发

### 拉取代码

地址：[https://github.com/moyangzhan/langchain4j-aideepin](https://github.com/moyangzhan/langchain4j-aideepin)

### 初始化

**a. 初始化数据库**

+ 创建数据库aideepin
+ 执行docs/create.sql
+ 配置模型(至少设置一个) 或者 使用[管理端](https://github.com/moyangzhan/langchain4j-aideepin-admin)在界面上配置
      
    使用SQL直接更新表数据
    +  配置AI平台
        ```plain
        -- DeepSeek的secretKey
        update adi_sys_config set value = '{"base_url":"https://api.deepseek.com","secret_key":"my_deepseek_secret_key"}' where name = 'deepseek_setting';

        -- openai的secretKey
        update adi_sys_config set value = '{"secret_key":"my_openai_secret_key"}' where name = 'openai_setting';

        -- 灵积大模型平台的apiKey
        update adi_sys_config set value = '{"api_key":"my_dashcope_api_key"}' where name = 'dashscope_setting';

        -- 硅基流动的配置
        update adi_sys_config set value = '{"base_url":"https://api.siliconflow.cn","secret_key":"my_siliconflow_api_key"}' where name = 'siliconflow_setting';

        -- 千帆大模型平台的配置
        update adi_sys_config set value = '{"api_key":"my_qianfan_api_key","secret_key":"my_qianfan_secret_key"}' where name = 'qianfan_setting';

        -- ollama的配置
        update adi_sys_config set value = '{"base_url":"my_ollama_base_url"}' where name = 'ollama_setting';
        ```

  + 启用AI平台下的模型或新增模型

      ```plain
      -- Enable model
      update adi_ai_model set is_enable = true where name = 'deepseek-chat';
      update adi_ai_model set is_enable = true where name = 'gpt-3.5-turbo';
      update adi_ai_model set is_enable = true where name = 'dall-e-2';
      update adi_ai_model set is_enable = true where name = 'qwen-turbo';
      update adi_ai_model set is_enable = true where name = 'THUDM/GLM-Z1-9B-0414';
      update adi_ai_model set is_enable = true where name = 'ernie_speed';
      update adi_ai_model set is_enable = true where name = 'tinydolphin';

      -- Add new model
      INSERT INTO adi_ai_model (name, type, platform, is_enable) VALUES ('vicuna', 'text', 'ollama', true);
      ```

+ 填充搜索引擎的配置
    - Google的配置

      ```plain
      update adi_sys_config set value = '{"url":"https://www.googleapis.com/customsearch/v1","key":"my key from cloud.google.com","cx":"my cx from programmablesearchengine.google.com"}' where name = 'google_setting';
      ```

**b. 修改配置文件**

+ postgresql: application-[dev|prod].xml中的spring.datasource
+ redis: application-[dev|prod].xml中的spring.data.redis
+ 邮箱: application.xml中的spring.mail
+ 向量数据库，默认为 pgvector
  * application-[dev|prod].xml 中的 adi.vector-database=[pgvector|neo4j]
+ 图数据库，默认为 Apache age
  * application-[dev|prod].xml 中的 adi.graph-database=[apache-age|neo4j]

## 三、Idea运行项目

+ 导入项目
+ 启动配置可参考下图

![image](https://github.com/user-attachments/assets/12e3c477-cdd6-40fa-97fd-1e94d3aa2cf2)
