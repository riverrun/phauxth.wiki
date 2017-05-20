Welcome to the Phauxth wiki!

Phauxth is an authentication library for Phoenix applications.

Phauxth offers two types of functions: Plugs, which are called with
`plug`, and `verify/2` functions, which are called inside the function
bodies.

One example of a Plug is Phauxth.Authenticate, which checks to see if
there is a valid cookie or token for the user and sets the current_user
value accordingly.

This is usually added to the pipeline you want to authenticate in
the `router.ex` file, as in the following example.

    pipeline :browser do
      plug Phauxth.Authenticate
    end

An example of the `verify/2` function is the Phauxth.Login.verify, which
verifies the user's password and then returns {:ok, user} if the login
is successful or {:error, message} if there is an error.

In the example below, Phauxth.Login.verify is called within the `create`
function in the session controller.

    def create(conn, %{"session" => params}) do
      case Phauxth.Login.verify(params, opts) do
        {:ok, user} -> handle_successful_login
        {:error, message} -> handle_error
      end
    end

## Plugs

### Authenticate

    plug Phauxth.Authenticate

### Remember

    plug Phauxth.Remember

This needs to be called after `plug Phauxth.Authenticate`

## verify/2

### Login and One-time passwords

Phauxth.Login.verify is used to login a user.

Phauxth.Otp.verify is used for logging in with one-time passwords,
which are often used with two-factor authentication.

## User confirmation

Phauxth.Confirm.verify is used for user confirmation, using email
or phone.

Phauxth.Confirm.PassReset.verify is used for password resetting.

## Starting a new project

To get started, go to the
[New project](https://github.com/riverrun/phauxth/wiki/New-project) page.
