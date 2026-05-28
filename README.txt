AWS_BUCKET_NAME = "leon-aws-dp-1"

AWS_BUCKET_ROLE = "perm-aws-dp-1"
get access key for the role
add aws connection in airflow

create athena function, attach perm to role
upload lamnda functions zip to lambda
change its execution time and add additional perm to the role

create crawler with a new role and database, and data
run crawler (costs)

upload script and give it a name
paste glue job name from aws to pipeline