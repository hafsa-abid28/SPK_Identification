# SPK_Identification

## Database password

Set `PGPASSWORD` in the environment before running the database setup or speaker registration scripts. For example, in PowerShell:

```powershell
$env:PGPASSWORD = "<your PostgreSQL password>"
```

Do not commit passwords or `.env` files. The previously committed database password should be considered exposed and rotated.
