### Postgres

* url: jdbc:postgresql://0.0.0.0:5432/request_manager_product
* port: 5432
* host: localhost
* database: request_manager_product
* user: postgres
* password: 11930143605

Consultas demo:

`--Tabela produtos_bancarios`

> SELECT * FROM produtos_bancarios ;

![image](https://github.com/user-attachments/assets/636334b2-fca8-475c-b7ab-7980ecfc9130)

`--Tabela clientes_produtos`

> select * from clientes_produtos ;

![image](https://github.com/user-attachments/assets/64c822b2-52b4-4bd1-9cd5-b8945541a7bb)


`--Tabela clientes`

> select * from clientes ;

![image](https://github.com/user-attachments/assets/04070f9e-cbb0-414f-a6ba-148cf603d0e8)


`--Triggers`

> SELECT tg.tgname AS trigger_name, c.relname AS table_name, p.proname AS function_name FROM pg_trigger tg JOIN pg_class c ON g.tgrelid = c.oid JOIN pg_proc p ON tg.tgfoid = p.oid WHERE NOT tg.tgisinternal;

![image](https://github.com/user-attachments/assets/3a43dc87-beaa-4cc1-b0da-c92d767b2fc2)


`--Conteudo das funções`

> SELECT proname AS function_name, pg_get_functiondef(p.oid) AS definition FROM pg_proc p WHERE proname IN ('export_csv_clientes',    'export_csv_produtos_bancarios', 'export_csv_clientes_produtos');

![image](https://github.com/user-attachments/assets/7b8c51fe-246f-4f02-acef-0d217724df86)


***


### Server Linux

Path de exportação dos dados: - shared-volume:/var/lib/postgresql/exports

![image](https://github.com/user-attachments/assets/1cc52c1d-972a-4517-8139-b4bf6c896619)


***


### Airflow

* port: 8080
* host: localhost
* user: admin
* password: admin


DAG: schedule

![image](https://github.com/user-attachments/assets/b7fa6c4e-a864-424c-b3d7-4da8b5571ff8)

DAG: create_table

![image](https://github.com/user-attachments/assets/df960a86-eb65-4046-bf21-b6cdc0eed16f)


***


### Prometheus

* port: 9090
* host: localhost

![image](https://github.com/user-attachments/assets/ad1c6fbc-2d96-494f-831b-061dc25f9802)



***


### Grafana

* port: 3000
* host: localhost


Dashboard monitoring_ingestion


Dashboard resource_data


***


### Blob Storage

**Blob Storage stagedatamaster**
* Grupo de recurso: data_master
* Localização: brazilsouth
* Tipo de Conta: StorageV2 (uso geral v2)
* Replicação: RA-GRS (armazenamento com redundância geográfica com acesso de leitura)


Containers: 

filedataimport
* path: table_ingestion_files

![image](https://github.com/user-attachments/assets/e7692350-0398-440e-9df1-2230db9053c3)


**Blob Storage datalakedtm**

* Grupo de recurso: data_master
* Localização: brazilsouth
* Tipo de Conta: StorageV2 (uso geral v2)
* Replicação: RA-GRS (armazenamento com redundância geográfica com acesso de leitura)


Containers: 

* bronze

![image](https://github.com/user-attachments/assets/1649f0f7-e1db-4479-8add-d710bc8ff97f)

* silver

![image](https://github.com/user-attachments/assets/a33fa201-39ab-4fae-8826-4b2c7934b5e3)

* gold

![image](https://github.com/user-attachments/assets/d7e061a5-9881-4ddd-b988-5950b134449d)


***


### Databricks

* url: https://adb-2740266284098548.8.azuredatabricks.net/
* local: Brazil South
* Grupo de Recursos: databricks-rg-Workspace_Data_Master-gaftits7y4ecs
* Tipo de preço: Standard (Apache Spark, Seguro com o Azure AD)


Informações de computação:

![image](https://github.com/user-attachments/assets/60357eae-329b-45c9-a062-6001f3959ac5)


Configurações do spark:

> spark.databricks.secret.key data_master_account_key spark.databricks.cluster.concurrentJobRunLimit 4 spark.hadoop.fs.azure.account.keyprovider.datalake1datamaster.dfs.core.windows.net org.apache.hadoop.fs.azurebfs.extensions.AzureKeyVaultProvider spark.databricks.secret.scope storage_datamaster fs.azure.account.key.datalakedtm.dfs.core.windows.net {{secrets/storage_datamaster/data_master_account_key}}
