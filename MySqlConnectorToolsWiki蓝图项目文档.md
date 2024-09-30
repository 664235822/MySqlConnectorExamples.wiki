**引入插件并添加依赖项**  
在“项目”中将所需模块添加到 ProjectBuild.cs:
```  
using UnrealBuildTool;
public class MySqlConnector : ModuleRules
{
	public MySqlConnector(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

		PrivateDependencyModuleNames.AddRange(new string[] { "MySQLConnectorTools" });
		PublicDependencyModuleNames.AddRange(new string[]
			{ "Core", "CoreUObject", "Engine", "InputCore", "EnhancedInput", "MySQLConnectorTools" });
	}
}
```  
**向项目中添加代码**
``` 
{
	"FileVersion": 3,
	"EngineAssociation": "5.4",
	"Category": "",
	"Description": "",
	"Modules": [
		{
			"Name": "MySqlConnector",
			"Type": "Runtime",
			"LoadingPhase": "Default"
		}
	],
	"Plugins": [
		{
			"Name": "ModelingToolsEditorMode",
			"Enabled": true,
			"TargetAllowList": [
				"Editor"
			]
		},
		{
			"Name": "MySQLConnectorTools",
			"Enabled": true
		}
	]
}
```
**初始化MysqlConnectorTools连接**
![Init Connection](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/Init.png)

**插入、更新、删除Sql列表蓝图方法的实现**
![Execute Sql Arrays](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/ExecuteSqlArrays.png)

**插入、更新、删除Sql列表蓝图方法的实现**
![Execute Sql](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/ExecuteSql.png)

**查询和查询回调函数方法的实现**
![Query Sql](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/QuerySql.png)

**游戏结束时关闭连接**
![Close Connection](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/Close.png)