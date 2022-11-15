1. lav en Postgress database med kommando: createdb "navn"

//Windows husk "$" før connectionstring, ikke på MAC
2. lav en connection string med kommando: $CONNECTION_STRING="Host=localhost;Database=<navnAfDatabase>;Username=<bruger>;Password=<kode>"
3. gå ind i NEWGIT mappe
4. dotnet user-secrets init
5. dotnet user-secrets set "ConnectionStrings:Newgit" "$CONNECTION_STRING"

//database setup
6. dotnet ef database update --startup-project NEWgIT --project NEWgIT.Infrastructure
7. dotnet tool update --global dotnet-ef --version 6.0.10

//BONUS
Se relations kør kommando: psql newgitdb  


