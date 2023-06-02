# Summary
This is documentation of Wallet App API. Our API has been fully developed by Małgorzata Marczyńska - our big brain who's been working on it with blood and sweat (probbably some tears but can't image it). Backend logic take care of user account handling, authorization and transactions management. Our backend is hosted on Render and database lies on mongoDB.
## Authorization
 Authorization is done by JWT token which must be in request header `Autorization`. It can be found in user object in data base. It can be gotten from `/users/auth/log-in` respond.
when authorization fails, you will get this respond:
```
      {
        status: 'error',
        code: 401,
        message: 'Unauthorized',
        data: 'Unauthorized',
      }
```
## Models
### Users
```
  {
    password: {
      type: String,
      minlength: 6,
      maxlength: 100,
      required: [true, 'Password is required'],
    },
    email: {
      type: String,
      minlength: 3,
      maxlength: 50,
      required: [true, 'Email is required'],
      unique: true,
    },
    username: {
      type: String,
      minlength: 1,
      maxlength: 12,
    },
    token: {
      type: String,
      default: null,
    },
    verify: {
      type: Boolean,
      default: false,
    },
    verificationToken: {
      type: String,
      required: [validationOfVerificationToken, 'Verify token is required'],
      default: null,
    },
    balance: {
      type: Number,
      default: 0,
    },
    owner: {
      type: Schema.Types.ObjectId,
      ref: 'user',
    },
  }
```
### Transactions 
```


  {
    transactionDate: {
      type: String,
      default: dateNow,
    },
    typeOfTransaction: {
      type: String,
      enum: ['Income', 'Expense'],
      default: 'Expense',
    },
    categoryId: {
      type: String,
    },
    comment: {
      type: String,
      default: '',
    },
    amountOfTransaction: {
      type: Number,
      default: 0,
    },
  }
```
### Categories: 
```
  {
    name: {
      type: String,
    },
  }
```
# Endpoints
## Users
Users

### **POST** /users/auth/sign-up
* Used to create new user account
* Does not need authorization
* Does not accept Parameters
#### Body:
```
email: String required | ex. "example@mail.com",
password: String required | ex. "SamplePass123",
doubledPassword: String required | ex"SamplePass123"
username: String required | ex. "Josh",
```
#### Responses
* On success
```
{
 status: 'Success',
 code: 201,
 message: 'Registration successful! Verification e-mail has just been sent, please verify your e-mail',
 data: { newUser: { id: String, email: String, username: String, balance: Number, verificationToken: string } }
}
```
* When field is missing 
```
{ status: 'error', message: 'missing field' }
```
* Incorrect credentials 
```
{
 status: 'Unauthorized',
 code: 401,
 message: "Incorrect login or password or you are not verified your email yet. If you have not verified yet, please check your e-mail box or go to 
          'api/users/verify' to get second verify email",
 data: 'Bad credentials',
}
```

### **POST** /users/auth/log-in
* Used to log in user account.
* Does not need authorization
* Does not accept Parameters
#### Body:
```
email: String required | ex. "example@mail.com",
password: String required | ex. "SamplePass123",
```
#### Responses
* On success
```
{
 status: 'Success',
 code: 200,
 data: { token: String, user: { id: String, username: String , email: String,         balance: Number} },
}
```
* When field is missing 
```
{ status: 'error', message: 'missing field' }
```
* Incorrect credentials 
```
{
 status: 'Unauthorized',
 code: 401,
 message: "Incorrect login or password or you are not verified your email yet. If you have not verified yet, please check your e-mail box or go to 
          'api/users/verify' to get second verify email",
 data: 'Bad credentials',
}
```

### **GET** /users/verify/:verificationToken
* Used to verify user's mail
* Does not need authorization
* Does not accept Body
#### Parameters:
```
 verificationToken: String required | ex. "ad8eu2j89daj892JDW82j"
```
#### Responses
* On success
```
{ status: 'Verification successful, please log-in', code: 200, }
```
* When already verified or simply token doesn't exists
```
{ status: 'error', message: 'User not found' }
```

### **POST** /users/verify
* Used to send verification email again
* Does not need authorization
* Does not accept parameters
#### Body:
```
 email: String required | ex. "example@mail.com
```
#### Responses
* On success
```
{ code: 200, message: 'Verification email sent' }
```
* Email has not been provifed
```
{ status: 'error', message: 'missing required field email' }
```
* When user already verified
```
{ message: 'Verification has already been passed, please log-in' }
```

### **GET** /users/current
* Used to get current user data
* Needs Authorization
* Does not accept parameters nor body
#### Responses
* On success
```
{
 status: 'Success',
 code: 200,
 data: { id: String, email: String, username: String, balance: Number},
}
```

### **POST** /users/auth/log-out
* Used to log out from user account
* Needs Authorization
* Does not accept parameters nor body
#### Responses
* On success
```
{
 status: 'No content',
 code: 204,
 data: 'Not found',
}
```

### **DELETE** /users/auth/sign-out
* Used to delete user accont
* Needs autorization
* Does not accept parameters nor body
#### Responses
* On success
```
{
 status: 'No content',
 code: 204,
 data: 'Not found',
}
```