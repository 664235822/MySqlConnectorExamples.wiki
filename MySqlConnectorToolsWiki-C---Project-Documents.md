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
**Import header file**
 ```
 #include "ConnectionPoolManager.h"
  ```
**Add Database Connection Manager**
 ```
UPROPERTY(BlueprintReadWrite)
UMySqlConnectionSubSystem* MysqlConnectManager; //mysql connect manager
 ```
**Connect to database**
```
MySqlConnectorGameMode.h

UFUNCTION(BlueprintCallable)
void InitMysqlConnectManager(bool CreateInstance);

UPROPERTY()
FString Msg;
```

```
MySqlConnectorGameMode.cpp

void AMySqlConnectorGameMode::InitMysqlConnectManager(bool CreateInstance)
{
	if (CreateInstance)
	{
                MysqlConnectManager = GetGameInstance()->GetSubsystem<UMySqlConnectionSubSystem>();
		MysqlConnectManager->Init("127.0.0.1", 3306,
								  "root", "123456",
								  "dbname", 1024,
								  5, 60,
								  1500);
	}
	if (MysqlConnectManager->Connect(Msg))
	{
		UE_LOG(LogTemp, Warning, TEXT("Connection successful"));
	}
	else
	{
		UE_LOG(LogTemp, Warning, TEXT("connection failed"));
	}
}
```
**MysqlConnectManager->Init Implementation of Method Parameters**
```
void Init(const FString& InHost, int InPort, const FString& InUserName, const FString& InPassword,const FString& InDbName, int InMaxConnection, int InInitSize, int InMaxIdleTime, int InConnectionTimeOut); 
```

**Insert,update,delete Implementation of Method**
```
MySqlConnectorGameMode.h

bool UpdateMySQLWorkerbool = false;

UPROPERTY(BlueprintReadWrite)
UConnectionPoolManager* MysqlConnectManager;

UPROPERTY()
FString Msg;

UFUNCTION(BlueprintCallable)
void MySQL_Insert(const FString& SqlQuery);

UFUNCTION(BlueprintCallable)
void MySQL_Update(const FString& SqlQuery);

UFUNCTION(BlueprintCallable)
void MySQL_Delete(const FString& SqlQuery);

UFUNCTION(BlueprintCallable)
void MySQL_UpdateArray(const TArray<FString>& SqlArray);

UFUNCTION(BlueprintCallable)
void MySql_InsertArray(const TArray<FString>& SqlArray);

UFUNCTION(BlueprintCallable)
void MySql_DeleteArray(const TArray<FString>& SqlArray);
```
```
MySqlConnectorGameMode.cpp

void AMySqlConnectorGameMode::MySQL_Insert(const FString& SqlQuery)
{
	UpdateMySQLWorkerbool = true;
	bool IsSuccess = false;
	FString SqlCopy = SqlQuery;
	int Index = 0;
	const FLatentActionInfo LatentInfo(0, FMath::Rand(), TEXT("MySQL_Callback"), this);
	MysqlConnectManager->AInsert(SqlCopy, false, IsSuccess, Msg, Index, GetWorld(), LatentInfo);
}

void AMySqlConnectorGameMode::MySQL_Update(const FString& SqlQuery)
{
	UpdateMySQLWorkerbool = true;
	bool IsSuccess = false;
	FString SqlCopy = SqlQuery;
	const FLatentActionInfo LatentInfo(0, FMath::Rand(), TEXT("MySQL_Callback"), this);
	MysqlConnectManager->AUpdate(SqlCopy, IsSuccess, Msg, GetWorld(), LatentInfo);
}

void AMySqlConnectorGameMode::MySQL_Delete(const FString& SqlQuery)
{
	UpdateMySQLWorkerbool = true;
	bool IsSuccess = false;
	FString SqlCopy = SqlQuery;
	const FLatentActionInfo LatentInfo(0, FMath::Rand(), TEXT("MySQL_Callback"), this);
	MysqlConnectManager->ADelete(SqlCopy, IsSuccess, Msg, GetWorld(), LatentInfo);
}

void AMySqlConnectorGameMode::MySql_InsertArray(const TArray<FString>& SqlArray)
{
	UpdateMySQLWorkerbool = true;
	bool IsSuccess = false;
	TArray<FString> SqlArrayCopy = SqlArray;
	const FLatentActionInfo LatentInfo(0, FMath::Rand(), TEXT("MySQL_Callback"), this);
	MysqlConnectManager->AExecute(SqlArrayCopy, IsSuccess, Msg, GetWorld(), LatentInfo);
}

void AMySqlConnectorGameMode::MySQL_UpdateArray(const TArray<FString>& SqlArray)
{
	UpdateMySQLWorkerbool = true;
	bool IsSuccess = false;
	TArray<FString> SqlArrayCopy = SqlArray;
	const FLatentActionInfo LatentInfo(0, FMath::Rand(), TEXT("MySQL_Callback"), this);
	MysqlConnectManager->AExecuteUpdate(SqlArrayCopy, IsSuccess, Msg, GetWorld(),LatentInfo);
}

void AMySqlConnectorGameMode::MySql_DeleteArray(const TArray<FString>& SqlArray)
{
	UpdateMySQLWorkerbool = true;
	bool IsSuccess = false;
	TArray<FString> SqlArrayCopy = SqlArray;
	const FLatentActionInfo LatentInfo(0, FMath::Rand(), TEXT("MySQL_Callback"), this);
	MysqlConnectManager->AExecute(SqlArrayCopy, IsSuccess, Msg, GetWorld(), LatentInfo);
}
```
**Callback Implementation of Method**
```
MySqlConnectorGameMode.h

UFUNCTION(BlueprintCallable)
void MySQL_Callback(bool IsSuccess);
```
```
MySqlCOnnectorGameMode.cpp

void AMySqlConnectorGameMode::MySQL_Callback(bool IsSuccess)
{
	if (!IsSuccess)
	{
		UE_LOG(LogTemp, Warning, TEXT("Database execute successful"));
	}
	else
	{
		UE_LOG(LogTemp, Warning, TEXT("Database execute failed"));
	}
}
```
**Query Implementation of Method**
```
MySqlConnectorGameMode.h

bool UpdateMySQLWorkerbool = false;

UPROPERTY()
TArray<FRowData> Results;//Query result

UPROPERTY(BlueprintReadWrite)
UConnectionPoolManager* MysqlConnectManager;

UPROPERTY()
FString Msg;

UFUNCTION(BlueprintCallable)
void MySql_Query(const FString& SqlQuery);

UFUNCTION(BlueprintCallable)
void MySQL_Query_Callback(bool IsSuccess);
```
```
MySqlConnectorGameMode.cpp

void AMySqlConnectorGameMode::MySql_Query_Server(const FString& SqlQuery)
{
	UpdateMySQLWorkerbool = true;
	bool IsSuccess = false;
	FString SqlCopy = SqlQuery;
	const FLatentActionInfo LatentInfo(0, FMath::Rand(), TEXT("MySQL_Query_Callback"), this);
	MysqlConnectManager->AQuery(SqlCopy, IsSuccess, Msg, Results, this,
	                            LatentInfo);
}

void AMySqlConnectorGameMode::MySQL_Query_Callback(const bool IsSuccess)
{
	if (!IsSuccess && !Results.IsEmpty())
	{
		for (const FRowData& Row : Results)
		{
			const int IDValue = FCString::Atoi(**Row.Value.Find(TEXT("ID")));

			const FString* NameValue = Row.Value.Find(TEXT("Name"));

			const float LocationX = FCString::Atof(**Row.Value.Find(TEXT("LocationX")));

			const float LocationY = FCString::Atof(**Row.Value.Find(TEXT("LocationY")));

			const float LocationZ = FCString::Atof(**Row.Value.Find(TEXT("LocationZ")));
		}
	}
	else
	{
		UE_LOG(LogTemp, Warning, TEXT("Query Failed"));
	}
}
```

**Close Connection when Destroyed**
```
virtual void Destroyed() override;
```

```
void AMySqlConnectorGameMode::Destroyed()
{
	MysqlConnectManager->Close();
	
	Super::Destroyed();
}
```