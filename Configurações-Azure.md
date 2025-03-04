Id da assinatura: 91436e17-b4ee-47a3-b2b3-097d4a28b75b

### # Storage account 

# datalakedtm:

Contêineres:
    - bronze

          Write

          Blob SAS token: sp=w&st=2024-10-20T01:12:46Z&se=2026-10-20T09:12:46Z&spr=https&sv=2022-11-02&sr=c&sig=YRAa99w63iWPA63Jkdif3Ds6ydtknOn2dCxh800MgOo%3D
          Blob SAS URL: 
https://datalake1datamaster.blob.core.windows.net/bronze?sp=w&st=2024-10-20T01:12:46Z&se=2026-10-20T09:12:46Z&spr=https&sv=2022-11-02&sr=c&sig=YRAa99w63iWPA63Jkdif3Ds6ydtknOn2dCxh800MgOo%3D


          Read

          Blob SAS token: sp=r&st=2024-10-20T01:12:46Z&se=2026-10-20T09:12:46Z&spr=https&sv=2022-11-02&sr=c&sig=sdKzpGizXU2cdeNDj9yagYeJWUisoSqfLUo3gjz7o98%3D
          Blob SAS URL: 
https://datalake1datamaster.blob.core.windows.net/bronze?sp=r&st=2024-10-20T01:12:46Z&se=2026-10-20T09:12:46Z&spr=https&sv=2022-11-02&sr=c&sig=sdKzpGizXU2cdeNDj9yagYeJWUisoSqfLUo3gjz7o98%3D

    - silver
          Write

          Blob SAS token: sp=w&st=2024-10-20T01:16:37Z&se=2026-10-20T09:16:37Z&spr=https&sv=2022-11-02&sr=c&sig=H1ZtgCjisOnrJBBhcGmBOC4syiyRBH2Am%2B0JwrKut8I%3D
          Blob SAS URL: 
https://datalake1datamaster.blob.core.windows.net/silver?sp=w&st=2024-10-20T01:16:37Z&se=2026-10-20T09:16:37Z&spr=https&sv=2022-11-02&sr=c&sig=H1ZtgCjisOnrJBBhcGmBOC4syiyRBH2Am%2B0JwrKut8I%3D


          Read

          Blob SAS token: 
sp=r&st=2024-10-20T01:16:37Z&se=2026-10-20T09:16:37Z&spr=https&sv=2022-11-02&sr=c&sig=aKDkrmf%2BsK7AWJHKm2PGrxLA%2BocgR549%2Byt1KgAd2XI%3D
          Blob SAS URL: 
https://datalake1datamaster.blob.core.windows.net/silver?sp=r&st=2024-10-20T01:16:37Z&se=2026-10-20T09:16:37Z&spr=https&sv=2022-11-02&sr=c&sig=aKDkrmf%2BsK7AWJHKm2PGrxLA%2BocgR549%2Byt1KgAd2XI%3D

    - gold

          Write

          Blob SAS token: sp=w&st=2024-10-20T01:17:33Z&se=2026-10-20T09:17:33Z&spr=https&sv=2022-11-02&sr=c&sig=NIhMm3Rtal%2BdLncppcF2q9qPXv8TTtDZE%2FfPLcGPo%2FQ%3D
          Blob SAS URL: 
https://datalake1datamaster.blob.core.windows.net/gold?sp=w&st=2024-10-20T01:17:33Z&se=2026-10-20T09:17:33Z&spr=https&sv=2022-11-02&sr=c&sig=NIhMm3Rtal%2BdLncppcF2q9qPXv8TTtDZE%2FfPLcGPo%2FQ%3D


          Read

          Blob SAS token: sp=r&st=2024-10-20T01:17:33Z&se=2026-10-20T09:17:33Z&spr=https&sv=2022-11-02&sr=c&sig=vYHzrW%2Fs0soibMhF9mAO1Z0CXQgqRTGC8J4JmnpWgXE%3D
          Blob SAS URL: 
https://datalake1datamaster.blob.core.windows.net/gold?sp=r&st=2024-10-20T01:17:33Z&se=2026-10-20T09:17:33Z&spr=https&sv=2022-11-02&sr=c&sig=vYHzrW%2Fs0soibMhF9mAO1Z0CXQgqRTGC8J4JmnpWgXE%3D


# stagedatamaster:

Contêineres:
    - filedataimport

stagedatamaster_1729385543847
Subscription ID: 91436e17-b4ee-47a3-b2b3-097d4a28b75b

Token SAS 

Write: 
Blob SAS token: 
sp=cw&st=2024-10-20T02:42:12Z&se=2026-10-20T10:42:12Z&spr=https&sv=2022-11-02&sr=c&sig=MaoRwZWwtKEx5vDafwkbeHkx1Rir6bWRYy0FB3OOs58%3D
Blob SAS URL: 
https://stagedatamaster.blob.core.windows.net/filedataimport?sp=cw&st=2024-10-20T02:42:12Z&se=2026-10-20T10:42:12Z&spr=https&sv=2022-11-02&sr=c&sig=MaoRwZWwtKEx5vDafwkbeHkx1Rir6bWRYy0FB3OOs58%3D


Read and delete:

Blob SAS token: sp=rd&st=2024-10-20T01:18:58Z&se=2026-10-20T09:18:58Z&spr=https&sv=2022-11-02&sr=c&sig=JLZVcA6LQ8Js4jizKZVZVAPIbw9%2B%2BJ2rA3VMIZ8IVTw%3D
Blob SAS URL: 
https://stagedatamaster.blob.core.windows.net/filedataimport?sp=rd&st=2024-10-20T01:18:58Z&se=2026-10-20T09:18:58Z&spr=https&sv=2022-11-02&sr=c&sig=JLZVcA6LQ8Js4jizKZVZVAPIbw9%2B%2BJ2rA3VMIZ8IVTw%3D


## Scope:

**storage_datamaster**

databricks secrets create-scope --scope storage_datamaster  --initial-manage-principal "users"
databricks secrets put --scope storage_datamaster --key data_master
dapi90b89e7c6c0fa6acfd7501512fe3fdd0

**Storage account key**

databricks secrets create-scope --scope storage_account --initial-manage-principal "users"
databricks secrets put --scope storage_datamaster --key data_master_account_key
kXsfrtaf9l1J5+n69aZyMaWGoiKBgU3/cAkjOL0n5z1NtVUoAO14OHUT/xqN9teL7LMELVNQIDJY+AStSR6JXg==

**Stage container**

databricks secrets create-scope --scope stage_datamaster --initial-manage-principal "users"
databricks secrets put --scope stage_datamaster --key stage_datamaster_key
V+uO1XVCJu/bnpatE/itlnnHzojjs1q/YyQDUd5iNnRv+EkuQ34tsn3HNobJrfkcdg80XfPnbMQY+AStBJgEhQ==

**Logs**

databricks secrets create-scope --scope logsdatamaster --initial-manage-principal "users"
databricks secrets put --scope logsdatamaster --key WORKSPACE_ID
a8bc98d1-5b61-4b3e-8996-740099d58ea3

databricks secrets create-scope --scope logsdatamaster --initial-manage-principal "users"
databricks secrets put --scope logsdatamaster --key SHARED_KEY
A0it7ajMLfCuh+2p1lUIPfOIldldl/0rCHjmr8YGxILa/x+BqSGqMjBDqEK4y6MOjRMBkZeR2SPL0JXRT8iljg==


