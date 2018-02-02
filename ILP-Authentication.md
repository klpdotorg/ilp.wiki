ILP uses a [token](https://www.w3.org/2001/sw/Europe/events/foaf-galway/papers/fp/token_based_authentication/) based authentication for identifying users in API calls.

The user need to first signup through the signup endpoint and verify her email address. Once the verification is done, user can obtain a token from the login endpoint which she can use for further requests that need authentication.

## User flow
- To register, an user must have a mobile number.
- User enters her mobile number, name, password and optional email on ILP website or ILP Konnect app.
- ILP server send an OTP to user's phone number.
- User has to enter the OTP she receives on the mobile screen/web page shown to her after signup step.
- After OTP is validated, user is redirected to login mobile screen/web page where she can login with the credentials she has entered during the signup process.
- If a user forgets her password or if she has been registered via our backend systems, she can always reset her password by entering her mobile number on a password reset screen/web page.
- To reset the password, user has to enter the OTP she receives from the password reset screen/web page along with the new password on the password reset screen/web page.

## Signup

To signup, you have to issue a POST call to `http://ilp.org.in/api/v1/users/register/` with `mobile_no` and `password` fields being mandatory

```
curl -X POST \
  http://ilp.org.in/api/v1/users/register/ \
  -H 'cache-control: no-cache' \
  -F email=dev@klp.org.in \
  -F mobile_no=1234567890 \
  -F first_name=John \
  -F last_name=Smith \
  -F password=password 
```

Once the above step is completed, an OTP will be generated and sent to users mobile number. This OTP and the mobile number has to be submitted to the following API endpoint for activating the user account. Users wont be able to login into ILP if the below step is not completed.

```
curl -X POST \
  http://ilp.org.in/api/v1/users/otp-update/ \
  -H 'cache-control: no-cache' \
  -F email=dev@klp.org.in \
  -F mobile_no=1234567890 \
  -F first_name=John \
  -F last_name=Smith \
  -F password=password 
```


## Login
To login, you have to issue a POST call to `http://ilp.org.in/api/v1/users/login/` with `username` and `password` fields. Username can be either user's `mobile_no` or her `email`.

```
curl -X POST \
  http://ilp.org.in/api/v1/users/login/ \
  -H 'cache-control: no-cache' \
  -F username=dev@klp.org.in \
  -F password=password 
```

The above curl call will give a response similar to -

```
{
    "firstName": "John",
    "lastName": "Smith",
    "token": "59a71761ab97c1a64bcc5bbee7053a78dae5eac7",
    "email": "dev@klp.org.in",
    "id": 1
}
```

## Request a new OTP for resetting user password

```
curl -X POST \
  http://test.ilp.org.in/api/v1/users/otp-generate/ \
  -H 'cache-control: no-cache' \
  -F mobile_no=123456789
```

This will set a new OTP for the user's account and sent it to her mobile number.

## Reset user password with an OTP

```
curl -X POST \
  http://test.ilp.org.in/api/v1/users/otp-password-reset/ \
  -H 'cache-control: no-cache' \
  -F mobile_no=1234567890 \
  -F otp=12345 \
  -F password=password
```
If OTP and mobile number are matched, the user's new password will be set to the value of the `password` from the POST data.