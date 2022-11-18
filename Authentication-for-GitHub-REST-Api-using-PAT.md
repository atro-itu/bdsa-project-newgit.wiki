# Create PAT
From GitHub go to:

Settings > Developer Settings > Personal Access Token > Generate new token (Classic) 

and generate a new classic token, with the `public_repo` scope

# Setting user-secret
1) Initialize user-secrets in the NEWgIT.Core project
```bash
cd NEWgIT.Core && dotnet user-secrets init
```

2) Set your PAT as the value of the PAT:Newgit user-secret
```bash
dotnet user-secrets set PAT:Newgit <PAT>
```
where `<PAT>` is replaced by your newly generated Personal Access Token