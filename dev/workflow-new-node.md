以新增一个名为promptSelector的节点为例子

ps: 本教程来自群友 Emotional tutor 的总结，有少量修改

改动点如下：

## 数据库
在adi_workflow_component表中新增一条数据，也可以使用 管理后台的【工作流管理】功能进行增加：

```sql
insert into adi_workflow_component(uuid, name, title, remark, display_order, is_enable)
values (replace(gen_random_uuid()::text, '-', ''), 'PromptSelector', 'prompt选择器',
        '可以选择提示词', 10, true);
```

## 后端代码

主要改动点在adi-common模块中的com.moyz.adi.common.workflow目录中

1. 在com.moyz.adi.common.workflow.node目录中新建节点目录promptSelector，并在该目录下新建两个类: 
  * PromptSelectorNode.java: 节点处理类
  * PromptSelectorNodeConfig.java: 节点配置类。

![image](../image/wf_node1.png)

![image](../image/wf_node2.png)

2. WfComponentNameEnum中新增枚举项PromptSelector

> 注意：名称一定要对应跟数据库中的定义的名称，要不然找不到

![image](../image/wf_node3.png)

3. 工厂类WfNodeFactory.java中增加该类的实例化代码

![image](../image/wf_node4.png)

## 前端代码

1. workflow.d.ts中定义组件配置所需要的数据结构，方便解析，该结构需要跟后端定义的 PromptSelectorNodeConfig 对应起来

![image](../image/wf_web_node5.png)

2. 在 src/workflow/components/nodes 目录中增加节点组件

    * PromptSelector.vue: 流程图画板中的节点
    * PromptSelectroProperty.vue 节点属性，即在流程图中显示该节点时右侧的属性面板

![image](../image/wf_web_node1.png)

![image](../image/wf_web_node2.png)

3. 工作流定义面板(WorkflowDefine.vue)引入组件，即工作流左侧的节点列表

![image](../image/wf_web_node3.png)

4. 工作流画布(WfDefineRightPanel.vue)中引入该组件，即流程图的界面

![image](../image/wf_web_node4.png)

5. 添加节点图标及样式

在 src/utils/workflow-utils.ts 中

```
增加图标: getIconByComponentName 方法
增加图标对应的样式类名: getIconClassByComponentName 方法
```