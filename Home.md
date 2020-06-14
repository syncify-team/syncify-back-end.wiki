Welcome to the syncify-back-end wiki!

## API
Instead of a restful API we have GraphQL - To see the endpoints look at the API section


## Database
Updated db diagram Beta - https://dbdiagram.io/d/5ee4c8d29ea313663b3a7d95

The database is PSQL and can be run locally in your own SQL install or using docker.


## Data
To get data into your table and play around with it you need to use a posting service such as 'Postman'

See the mutations section for information on how to make mutations (changes to data in the database).

## New tables
When you first build a new table you need to migrate it

`knex migrate:make _MIGRATION_NAME_HERE_`