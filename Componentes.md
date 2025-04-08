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

![image](https://github.com/user-attachments/assets/2ff6d6b3-8c08-46a0-bd83-891cd034a445)

`--Tabela clientes_produtos`

> select * from clientes_produtos ;

![image](https://github.com/user-attachments/assets/49ad8cc7-ebad-4d07-a918-5ad28159eaed)


`--Tabela clientes`

> select * from clientes ;

![image](https://github.com/user-attachments/assets/1fab0546-2ae6-41ba-86f8-6d4a0e68b31c)


`--Triggers`

> SELECT tg.tgname AS trigger_name, c.relname AS table_name, p.proname AS function_name FROM pg_trigger tg JOIN pg_class c ON g.tgrelid = c.oid JOIN pg_proc p ON tg.tgfoid = p.oid WHERE NOT tg.tgisinternal;

![image](https://github.com/user-attachments/assets/3a43dc87-beaa-4cc1-b0da-c92d767b2fc2)


`--Conteudo das funções`

> SELECT proname AS function_name, pg_get_functiondef(p.oid) AS definition FROM pg_proc p WHERE proname IN ('export_csv_clientes',    'export_csv_produtos_bancarios', 'export_csv_clientes_produtos');

![image](https://github.com/user-attachments/assets/7b8c51fe-246f-4f02-acef-0d217724df86)


***


### Server Linux

Path de exportação dos dados: - shared-volume:/var/lib/postgresql/exports

![image](https://github.com/user-attachments/assets/9824e9e3-538d-45e0-a434-952020149483)


***


### Airflow

* port: 8080
* host: localhost
* user: admin
* password: admin


DAG: schedule

![image](https://github.com/user-attachments/assets/cb08ab34-1c25-4768-b294-16867f16b340)

DAG: create_table

![image](https://github.com/user-attachments/assets/9be049b8-baf3-450a-9784-8b6841e08323)


***


### Prometheus

* port: 9090
* host: localhost

![image](https://github.com/user-attachments/assets/bf21708c-128d-4106-a040-992efe9ff1c3)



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

![image](https://github.com/user-attachments/assets/8e58217e-48fe-4531-9eba-7bece4d74481)


**Blob Storage datalakedtm**

* Grupo de recurso: data_master
* Localização: brazilsouth
* Tipo de Conta: StorageV2 (uso geral v2)
* Replicação: RA-GRS (armazenamento com redundância geográfica com acesso de leitura)


Containers: 

* bronze

![image](https://github.com/user-attachments/assets/68be9729-277f-4837-92f7-446327d05c33)

* silver

![image](https://github.com/user-attachments/assets/1576b24e-aff7-41b5-b694-9f0e0ed9d520)

* gold

![image](https://github.com/user-attachments/assets/069b588c-f97a-4460-a5de-90ce85b2f4b1)


***


### Databricks

* url: https://adb-2740266284098548.8.azuredatabricks.net/
* local: Brazil South
* Grupo de Recursos: databricks-rg-Workspace_Data_Master-gaftits7y4ecs
* Tipo de preço: Standard (Apache Spark, Seguro com o Azure AD)


Informações de computação:

![image](https://github.com/user-attachments/assets/cbb372b4-f45f-44a3-aeb7-b97729edfa86)


Configurações do spark:

> spark.databricks.secret.key data_master_account_key spark.databricks.cluster.concurrentJobRunLimit 4 spark.hadoop.fs.azure.account.keyprovider.datalake1datamaster.dfs.core.windows.net org.apache.hadoop.fs.azurebfs.extensions.AzureKeyVaultProvider spark.databricks.secret.scope storage_datamaster fs.azure.account.key.datalakedtm.dfs.core.windows.net {{secrets/storage_datamaster/data_master_account_key}}


![image](https://github.com/user-attachments/assets/ae5cf297-9340-4a86-a361-655a505889d7)


Bibliotecas:
* azure-storage-blob – Tipo: PyPI



***

### Azure Monitor

* Log Analytics: Workspace logsdatamaster

![image](https://github.com/user-attachments/assets/2cdb02d1-2152-4a86-ae6a-6f0f92f5a92c)

![image](https://github.com/user-attachments/assets/4468899b-7383-4bb8-ab54-c54640170a75)

