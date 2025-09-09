Archiving and Recovery with IBM Spectrum Protect (TSM)
-----------------------------------------------------

This document describes how to archive and retrieve files using  (dsmc) in RAMSES.
RAMSES also has small help page regarding the TSM archiving.

Archiving a File
----------------
Use the `dsmc archive` command to archive a file:

    dsmc archive /path/to/ag-demeaux/projects/data.txt -des=trial -optfile=/path/to/dsm.opt

Options explained:
- -des=trial  → adds a description (“trial”) to the archive entry
- -optfile=/path/to/dsm.opt  → points to the configuration file

Restoring (Retrieve) a File
---------------------------
To restore a file from the archive:

    dsmc retrieve /projects/ag-demeaux/labraha3/trial.txt /projects/ag-demeaux/labraha3/trial_restored.txt -optfile=/home/labraha3/dsm.opt

- The first path is the archived file
- The second path is the restore location

Login Credentials
-----------------
- Username: JDEMEAUX.AG-DEMEAUX_PROJECTS
- Password: ath10var

Example dsm.opt File
--------------------
    servername   adsm4n
    virtualnode  jdemeaux.ag-demeaux_projects
    subdir       yes
    compression  yes

Notes
-----
- subdir yes → archives directories recursively
- compression yes → compresses files during transfer
- Store credentials securely and do not share outside authorized users

I was using the IBM Spectrum Protect client to see the archived files(not for archiving itself). It provides a graphical interface to browse archived data, which is useful, but in practice, the software was rather difficult to use.

If you would prefer a more convenient GUI-based solution to view the files, it might be worth checking with the RAMSES help team to see if they can recommend an alternative.
