**All dump and log files in /u01/expbackup/ confirm that EXPDP logical backups were completed successfully. These files can be used later for restoration using IMPDP.**

<img width="813" height="412" alt="image" src="https://github.com/user-attachments/assets/bc8d924b-50a8-42a6-8811-60ffdb790794" />

<img width="813" height="298" alt="image" src="https://github.com/user-attachments/assets/c636c9f6-e3df-4aae-b1af-8abf7a0d0fcb" />

***
**The /u01/impbackup/ directory has been successfully created and verified. It is currently empty and ready to store dump and log files for future import operations using the IMPDP utility.**

<img width="833" height="25" alt="image" src="https://github.com/user-attachments/assets/88f4691c-cf5f-4535-adad-d04874e56bde" />

<img width="828" height="40" alt="image" src="https://github.com/user-attachments/assets/f03abfb5-a701-477e-bca2-50f56f7a6bc4" />

***
**The schema dump file was successfully copied from /u01/expbackup/ to /u01/impbackup/, confirming correct data transfer for IMPDP import use.**

<img width="799" height="94" alt="image" src="https://github.com/user-attachments/assets/34515978-4442-4dbd-a545-3aaa626a960e" />

***
**The Logical directory IMP_BACKUP was created successfully and read/write permissions were granted to the system user.**

<img width="796" height="171" alt="image" src="https://github.com/user-attachments/assets/54ed3d3c-57dd-44d7-8baf-a6d6c657d72c" />

***
**The user HR was successfully dropped from the database using the CASCADE option, and the verification query helps confirm the current list of active database users.**

<img width="800" height="523" alt="image" src="https://github.com/user-attachments/assets/2e0bb1fe-4988-47b0-9eb4-cde946e620d7" />
<img width="797" height="524" alt="image" src="https://github.com/user-attachments/assets/4b6c5c84-9b6d-4941-bb9e-93c7403c9987" />
<img width="799" height="60" alt="image" src="https://github.com/user-attachments/assets/3f6b5411-3bf2-42aa-a106-2f4054793393" />

***
**The IMPDP operation for schema HR was executed successfully. All objects including tables, data, and related database components were imported from the dump file exp_schema.dmp into the database.**

<img width="797" height="516" alt="image" src="https://github.com/user-attachments/assets/91f16aba-72a6-4131-a4b2-2ab2b98bcfe1" />
<img width="798" height="237" alt="image" src="https://github.com/user-attachments/assets/28e2d7f3-c9cd-4fb2-bc24-7393a773b94d" />

***
****To check the HR user****

<img width="801" height="525" alt="image" src="https://github.com/user-attachments/assets/d987fc0d-bc41-4107-9062-8dae4d2a9d0e" />

***
**I used Data Pump import with REMAP_SCHEMA option. I imported the HR schema into a new schema HR_NEW using the command impdp system/oracle directory=imp_backup dumpfile=exp_schema.dmp logfile=expschema2.log remap_schema=hr:hr_new. All tables, views, and other objects were successfully imported.**

<img width="861" height="513" alt="image" src="https://github.com/user-attachments/assets/bac06efe-4a68-44fb-804b-d5ca97c6096a" />
<img width="862" height="245" alt="image" src="https://github.com/user-attachments/assets/58545744-24b0-437e-bc58-65cc14d63e5f" />

***
**To check the HR_NEW user**

<img width="870" height="517" alt="image" src="https://github.com/user-attachments/assets/355e1604-04c1-43c4-be43-31d118664a67" />

***
**I checked the HR_NEW user using dba_users. It shows that HR_NEW is created successfully and its default tablespace is SYSAUX. This confirms that the HR_NEW schema exists in the database and is correctly assigned to the SYSAUX tablespace**

<img width="864" height="525" alt="image" src="https://github.com/user-attachments/assets/84670bd1-327f-42a5-afc9-8b74c3362919" />

***
