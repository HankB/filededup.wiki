# Benefit of the MD5 hash.
## Rationale
Calculating the MD5 hash seems to keep a processor core at or near 100% utilization during execution of the program. It is possible that the usage of the hash does not benefit execution time. Points to consider include
* Hash calculation requires reading the entire file.
* Byte by byte comparison may require reading only a few bytes of the file.
* Hash need only be calculated once
* Hash calculation requires CPU.
* Byte by byte comparison will require reading entirety of both files (and is always required when hashes match.)

## Test
Testing was performed on a range of systems using two data sets. One data set is a directory tree where camera images are stored. My normal processing regime is to import pictures by date ( e.g .../2018/05/09/) and then copy the images to a project directory (e.g. .../2018-05-09_Project_Name/.) This results in at least two copies of each picture file. Further sorting and manipulation may result in additional copies. A second data set is from my backups. My backup strategy is to copy to .../user/machine/date where user is my (or my wife's) user name and the machine is the host that is being backed up. date is the format of either "nn" where "nn" is the day of the month except the first day of the month which will be "yyyy-mm-dd". In other words, the first day of the month is preserved forever (or until manually deleted) and other days of the month are overwritten. Backup is performed using `rsync` and except for the first day of the month, is incremental relative to the first day of the month by using the `--link-dest` option. This results in many hard links in the backup data set. However if the backup dataset is copied to another location using `rsync`, the hard links will be replaced with duplicated files.

Under that directory user directories such as ~/Documents and ~/bin are copied
