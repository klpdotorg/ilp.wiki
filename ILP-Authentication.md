ILP uses a [token](https://www.w3.org/2001/sw/Europe/events/foaf-galway/papers/fp/token_based_authentication/) based authentication for identifying users in API calls.

The user need to first signup through the signup endpoint and verify her email address. Once the verification is done, user can obtain a token from the login endpoint which she can use for further requests that need authentication.

## Signup

To signup, you have to issue a POST call to `http://ilp.org.in/api/v1/users/register/` with `email`, `mobile_no` and `password` fields being mandatory

```
curl -X POST \
  http://ilp.org.in/api/v1/users/register/ \
  -H 'cache-control: no-cache' \
  -H 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
  -F email=dev@klp.org.in \
  -F mobile_no=1234567890 \
  -F first_name=John \
  -F last_name=Smith \
  -F password=password 
```

## Login
To signup, you have to issue a POST call to `http://ilp.org.in/api/v1/users/register/` with `email` and `password` fields.

```
curl -X POST \
  http://ilp.org.in/api/v1/users/register/ \
  -H 'cache-control: no-cache' \
  -H 'content-type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW' \
  -F email=dev@klp.org.in \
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