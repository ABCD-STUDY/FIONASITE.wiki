Console access to a FIONA system allows users to probe the data structures used to receive, anonymize and forward image data. Here are some one-line linux commands that are useful if you want to more closely observe your system.

### How much space is used to store data already transferred to the DAIC?

The FIONA system has about 20TB of internal storage (ZFS with SSD read/write caches, intent log). The system will always keep DICOM data on its drives (/data/site/archive/) but packages that have been forwarded to the DAIC will be purged if the system drives become full (cleanDrive.sh). This purge happens nightly and is applied to data that is sufficiently old (days since forwarded to the DAIC). Use the following to see the amount of data that could be deleted if you change the number of days (-mtime):

`find /data/DAIC -name "*.tgz" -type f -mtime +1 -size +0M -print0 | while read -d $'\0' file; do  ls -l $file | cut -d' ' -f5; done | awk '{s+=$1} END {print (s/1024/1024/1024/1024)"TB" }'`
