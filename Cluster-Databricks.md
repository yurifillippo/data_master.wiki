Configurações do Cluster Databricks:

Nome: Cluster

Versão do Databricks Runtime: 15.4 LTS (includes Apache Spark 3.5.0, Scala 2.12)

Tipo de worker: Standard_F4 (8 GB de memória, 4 núcleos)
Mín. workers: 1
Máx. workers: 1

Tipo de driver: Standard_F4 (8 GB de memória, 4 núcleos)

Opções avançadas:
spark.hadoop.fs.azure.account.keyprovider.datalake1datamaster.dfs.core.windows.net org.apache.hadoop.fs.azurebfs.extensions.AzureKeyVaultProvider
spark.databricks.secret.scope storage_datamaster
spark.databricks.secret.key data_master_account_key
fs.azure.account.key.datalakedtm.dfs.core.windows.net {{secrets/storage_datamaster/data_master_account_key}}


Bibliotecas:
- azure-storage-blob


