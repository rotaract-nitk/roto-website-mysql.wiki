### Install dependencies
```
npm i
```

### Environment Configuration

- make a new file for development environment
```
touch development.env
```

- Add the following to the file ```development.env``` replacing necessary values.
```
DB_NAME = rotaract_dev
DB_HOST = localhost
DB_USER = <YOUR_MYSQL_USERNAME>
DB_PASSWORD = <YOUR_MYSQL_PASSWORD>
PORT = <YOUR_DESIRED_PORT>
```

### Running the Application

Running the application in development mode
```
npm run dev
```


### If everything went fine, you would see output as
```
Server listening on port <YOUR_PORT_NUMBER>
Connected to MYSQL service
```