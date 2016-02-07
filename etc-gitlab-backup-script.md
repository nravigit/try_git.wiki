`date=$(date +"%F")

mkdir /backupmount/etc_gitlabs/git_etc_backup_$date

cp -R /etc/gitlab /backupmount/etc_gitlabs/git_etc_backup_$date/`