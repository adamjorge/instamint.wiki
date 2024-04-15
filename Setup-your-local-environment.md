_Be sure to not have your local postgres server running or the container will run on different port_

Run these commands : 

`docker compose up` to run the database server

`npx prisma db push && npx prisma db seed` the run the database synchronization and the seed

If you changed the seed and wants to rerun it, best idea would be to run `npx prisma migrate reset`