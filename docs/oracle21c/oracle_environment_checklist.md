# Oracle Database 21c — Environment Verification Checklist

This is a checklist, not a setup script. Run checks first and record the actual output. Do not assume the PDB name, listener port, service name or open mode.

## Before project PDB creation

1. Open Command Prompt.
2. Run `sqlplus / as sysdba`.
3. Run:

```sql
SELECT instance_name, status FROM v$instance;
SHOW PDBS;
SELECT name, open_mode FROM v$pdbs;
```

4. Check the listener in a separate Command Prompt:

```bat
lsnrctl status
```

5. Record the actual listener port and registered services.
6. Confirm you are connected as SYSDBA to the correct CDB before running any CDB-level command.
7. Do not create the project PDB until the required naming convention has been calculated and checked against the 30-character limit.

## Important cautions

- Do not work in CDB$ROOT for ordinary project tables.
- Confirm the target PDB is open READ WRITE before creating project objects.
- A successful SQL Developer Test does not mean you have clicked Connect; verify the active username and container.
- Do not enable ARCHIVELOG until the current CDB mode is checked. ARCHIVELOG is a CDB-level setting and requires a controlled CDB restart.
- Do not use a real or reused password in scripts, screenshots or GitHub.
- EM Express availability and HTTPS port must be verified on the installed Oracle 21c configuration. If unavailable, use the lecturer-approved SQL Developer DBA evidence alternative.

## Evidence to capture yourself

- [ ] Instance name and OPEN status.
- [ ] Project PDB name and READ WRITE status.
- [ ] Admin user connected to the project PDB.
- [ ] Data, index and temporary tablespaces and their sizes/autoextend settings.
- [ ] Archive log mode.
- [ ] Screenshot showing the relevant SQL Developer connection and query output.
