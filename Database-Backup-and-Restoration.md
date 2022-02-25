# Introduction
MongoDB provides us with the convenient `mongodump` command. While this does not create a literal backup of the database instance, it backs up the data in a way that can be restored with `mongorestore`. I have setup scripts that run via `cron` to backup the current state of the database everyday at 3:00 AM. 

# Backup 
Backup script on staging:

```
#!/bin/bash

backup_src=/srv/cress/mongo_backup/
backup_dir=$(date +'%m_%d_%Y')
backup_complete=${backup_src}/${backup_dir}
curr_dir=`pwd`

mongodump -o=$backup_complete

echo "Mongodump successful at ${backup_complete}"

cd $backup_src

tar cvzf ${backup_dir}.tar.gz ${backup_dir}

rm -rf ${backup_dir}

cd $curr_dir

echo "Backup zipped."
```

On production:

The same script works but simply change `backup_src=/srv/cress/mongo_backup/` to `backup_src=/var/backups/mongo_backup/` to reflect 
the change in backup directory. 

This gets the `mongodump` output and creates a simple `tar.gz` archive folder. I chose to go with manual commands as they're more predictable than changes that may happen on MongoDB's end. Simply change the directory or name structure to change the outcome. By default, `cron` will create an archive with that day's date (MM/DD/YY). That folder will be overwritten if the script is ran manually. If you wish to get a backup of the current database state without disturbing the automated backups, simply run `mongodump` in your directory of choice and you will find the data in the newly created `dump/` folder.

# Restore

`mongorestore` is quite flexible and will only restore files that do not already exist in the database. If you wish you completely replace the existing data with the backup one, you may need to wipe the database. 

If you are restoring from a `tar.gz` archive, run `tar xvf [path_to_folder]` to decompress it.

Once you have a decompressed folder with the same structure that is the output of `mongodump`, run `mongorestore --dir=[path_to_folder]`
to restore the database. You can also run `mongorestore --dir=[path_to_folder] --dryRun` to test how the database would react to the command without actually attempting to replace or add any data.

# Cron

The cron job list can be accessed with `crontab -l` and edited with `crontab -e`. [This](https://ostechnix.com/a-beginners-guide-to-cron-jobs/) is a useful guide to the meaning of the numbers at the start of each line.