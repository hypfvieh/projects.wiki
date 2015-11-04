# mysql/mysqltool.pl

This script will help you with mysqldumps.
If you have done a backup using mysqldump you might want to restore only a particular table or database. Maybe even with another name.
You also might have the problem that your dump is very big (some gigabytes) and you cannot edit it yourself that easy...
This is where this tool will help.
It allows you to extract certain databases from a full dump and also allows renaming of tables and/or databases.

The syntax is pretty simple:

        mysqltool.pl -i [inputfile] -d [database] [-r newdatabasename] [[-t table1] [-n newtablename]|[-T table1,table2] [-N table1=newname1,table2=newname2]] [-o outputfile] [-l] [-b]

Here are some examples (also found in the perlpod-doc in the script):

**Extract 'mydatabase' from full backup**

        mysqltool.pl -i backup.sql -d mydatabase -o mydatabase.sql
        
**Extract 'mydatabase' and rename it to 'otherdatabase'**

        mysqltool.pl -i backup.sql -d mydatabase -r otherdatabase -o mydatabase.sql

**Extract 'mydatabase' and only one table**

        mysqltool.pl -i backup.sql -d mydatabase -t mytable -o mydatabase.sql

**Extract 'mydatabase' and a few tables (mytable1,mytable2) which are renamed to othertable1,othertable2**

        mysqltool.pl -i backup.sql -d mydatabase -N mytable1=othertable1,mytable2=othertable2

**Extract 'mydatabase' and a few tables were only some were renamed (mytable1 -> othertable1, mytable2 stays untouched)**

        mysqltool.pl -i backup.sql -d mydatabase -N mytable1=othertable1 -T mytable2

**Read Dump using STDIN and extract 'mydatabase' writing to STDOUT**

        cat backup.sql | mysqltool.pl -d mydatabase

**List all Databases in MySQLDump**

        mysqltool.pl -i backup.sql -b

**List all Tables in selected Database**

        mysqltool.pl -i backup.sql -d mydatabase -l
