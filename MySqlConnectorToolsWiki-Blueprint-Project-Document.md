**Introducing plugins to add dependencies**  
In Project Add the required module to ProjectBuild.cs:  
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
**Add code to uprojrct**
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
**Init MysqlConnectorTools Connection**
![Init Connection](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/Init.png)

**Insert,Update,Delete Sql Arrays Blueprint Method**
![Execute Sql Arrays](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/ExecuteSqlArrays.png)

**Insert,Update,Delete Sql Blueprint Method**
![Execute Sql](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/ExecuteSql.png)

**Query and Query Callback Blueprint Method**
![Query Sql](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/QuerySql.png)

**Close MysqlConnectorTools when Destroyed**
![Close Connection](https://raw.githubusercontent.com/664235822/MySqlConnectorExamples/main/Wiki/Close.png)