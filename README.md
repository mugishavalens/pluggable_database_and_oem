# Assignment II: Database Creation, Deletion & OEM

**Student Name:** Valens Mugisha
**Student ID:** 27801
**Date:** October 5, 2025
**Course:** PL/SQL

---

## Task 1: Create a New Pluggable Database (PDB)

**Objective:** Create a permanent PDB named `mugisha_pdb_27801` with admin user `valens_plsqlauca_27801`.

**Implementation Steps:**

1. **Connect as SYSDBA:**

   ```bash
   sqlplus sys/mugisha@//localhost:1521/CDB$ROOT AS SYSDBA
   ```

2. **Create the PDB:**

   ```sql
   CREATE PLUGGABLE DATABASE mugisha_pdb_27801
   ADMIN USER valens_plsqlauca_27801 IDENTIFIED BY mugisha
   FILE_NAME_CONVERT = (
       'C:\app\mugisha\product\23ai\oradata\FREE\pdbseed\',
       'C:\app\mugisha\product\23ai\oradata\FREE\mugisha_pdb_27801\'
   );
   ```

3. **Open the PDB:**

   ```sql
   ALTER PLUGGABLE DATABASE mugisha_pdb_27801 OPEN;
   ```

4. **Verify Creation:**

   ```sql
   SHOW PDBS;
   ```

5. **Set Session and Verify Admin User:**

   ```sql
   ALTER SESSION SET CONTAINER = MUGISHA_PDB_27801;
   SELECT username, account_status, default_tablespace, temporary_tablespace
   FROM dba_users
   WHERE username = 'VALENS_PLSQLAUCA_27801';
   ```

**Issues & Solutions:**

* **File Path Configuration:** Ensured correct FILE_NAME_CONVERT paths for Windows.
* **PDB Status:** Changed from MOUNTED to READ WRITE using `ALTER PLUGGABLE DATABASE ... OPEN;`.

---

## Task 2: Create and Delete a Temporary PDB

**Objective:** Create a temporary PDB named `mu_to_delete_pdb_27801` and then delete it.

**Implementation Steps:**

1. **Create Temporary PDB:**

   ```sql
   CREATE PLUGGABLE DATABASE mu_to_delete_pdb_27801
   ADMIN USER pdbadmin IDENTIFIED BY "Admin123"
   FILE_NAME_CONVERT = (
       'C:\APP\MUGISHA\PRODUCT\23AI\ORADATA\FREE\PDBSEED\',
       'C:\APP\MUGISHA\PRODUCT\23AI\ORADATA\FREE\mu_to_delete_pdb_27801\'
   );
   ```

2. **Open Temporary PDB:**

   ```sql
   ALTER PLUGGABLE DATABASE mu_to_delete_pdb_27801 OPEN;
   ```

3. **Verify Creation:**

   ```sql
   SHOW PDBS;
   ```

4. **Close Before Deletion:**

   ```sql
   ALTER PLUGGABLE DATABASE mu_to_delete_pdb_27801 CLOSE IMMEDIATE;
   ```

5. **Drop PDB Including Datafiles:**

   ```sql
   DROP PLUGGABLE DATABASE mu_to_delete_pdb_27801 INCLUDING DATAFILES;
   ```

6. **Verify Deletion:**

   ```sql
   SHOW PDBS;
   ```

**Issues & Solutions:**

* PDB must be closed before deletion.
* Use `INCLUDING DATAFILES` to remove all datafiles.

---

## Task 3: Oracle Enterprise Manager (OEM) Configuration

**Objective:** Configure OEM and provide dashboard access.

**Implementation Steps:**

1. **Set HTTP/HTTPS Ports:**

   ```sql
   BEGIN
       DBMS_XDB_CONFIG.SETHTTPPORT(8080);
       DBMS_XDB_CONFIG.SETHTTPSPORT(8443);
   END;
   /
   ```

2. **Verify Ports:**

   ```sql
   SELECT DBMS_XDB_CONFIG.GETHTTPPORT() AS HTTP_PORT,
          DBMS_XDB_CONFIG.GETHTTPSPORT() AS HTTPS_PORT
   FROM dual;
   ```

3. **Access OEM in Browser:**

   * URL: `https://localhost:8443/em`
   * Log in using SYSDBA credentials.

**Issues & Solutions:**

* **Port Conflicts:** Checked active ports using `netstat` and resolved conflicts.
* **Self-Signed Certificate Warning:** Accepted certificate for development use.

---

## Verification

**Task 1 & 2:**

* `SHOW PDBS` confirmed creation and deletion of PDBs.
* `SELECT * FROM dba_users` verified admin user.

**Task 3:**

* OEM dashboard accessed at `https://localhost:8443/em`.

---

## System Environment

* **Database Version:** Oracle Database 23ai Free Release 23.0.0.0.0
* **Version Number:** 23.9.0.25.07
* **OS:** Windows
* **Connections:** SQL*Plus as SYSDBA and PDB Admin
* **PDBs:**

  * Permanent: mugisha_pdb_27801
  * Temporary (deleted): mu_to_delete_pdb_27801

---

**Prepared By:** Valens Mugisha
**Date:** October 5, 2025
