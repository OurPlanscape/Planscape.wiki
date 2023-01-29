# Git

### Clone the official repository
```
git remote add origin git@github.com:OurPlanscape/Planscape.git
git clone git@github.com:OurPlanscape/Planscape.git
```

### Create a new branch called 'shapes'
```
git branch shapes
```

### Switch to that branch
```
git switch shapes
```

### Make your changes to the branch and commit locally
```
git commit
```

### Pull latest changes from main branch of the official repo
```
git pull origin main
```

### Push changes to the 'shapes' branch to GitHub
```
git push origin shapes
```

### Revert changes on the 'main' branch in GitHub
```
git revert \<commit_id\>
git push origin main
```

# Django
These should be run from the ```src/planscape``` directory.

### Run all unit tests
```
python manage.py test -p "*test*.py"
```

### Make new database schema for upload from the "explore" app
```
python manage.py makemigrations explore
```

### Update the database with the new schema for all apps
```
python manage.py migrate
```

### Update the database with the new schema for the "explore" app
```
python manage.py migrate explore
```

### Remove tables associated with the "explore" app
```
python manage.py migrate explore zero
```

### Show the Python model classes associated with the database tables
```
python manage.py inspectdb
```

### Starts the server on localhost:8000
```
python manage.py runserver
```

### Resets the PostGIS database to empty (DANGEROUS!)
```
python manage.py flush
```

# Angular

### Add the Material Design components
```
ng add @angular/material
```

### Start the server on localhost:4200
```
ng serve --open
```

### Create new services
```
npx @angular/cli generate service marker --skip-tests
npx @angular/cli generate service popup --skip-tests
```
