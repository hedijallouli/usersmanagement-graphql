# User manager (NodeJs graphQL)

A user management backend based on NodeJs with Apollo server (for graphQL handling) using expressJS. the system uses mysql as the DB engine.

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes. See deployment for notes on how to deploy the project on a live system.

### Prerequisites

install Nodejs then install the packages in package.json using the command bellow

```
npm install
```

### Developement environement

For development, the code is using Babel for code compiling and nodemon for continuous execution 

### Configuration

The app reads its settings from environment variables (see `.env.example`):

| Variable | Description |
| --- | --- |
| `DATABASE_URL` | MySQL connection string, e.g. `mysql://user:password@localhost:3306/usersmanagement` |
| `JWT_SECRET` | Secret used to sign and verify JWTs |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` | SMTP server used to send password-recovery emails (e.g. a Mailtrap inbox) |

## Built With

* [NodeJS](https://nodejs.org/en/) - the web server used
* [Apollo server](https://www.apollographql.com/docs/apollo-server/) - graphQL handling
* [Sequelize](sequelize.org/) - DB ORM handling 

## Authors

* **Hedi Jallouli** - *Initial work* - [Github profil](https://github.com/hedijallouli)


## License

This project is licensed under the MIT License
