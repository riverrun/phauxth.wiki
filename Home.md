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

    def create(conn, params) do
      case Phauxth.Login.verify(params, opts) do
        {:ok, user} -> handle_successful_login
        {:error, message} -> handle_error
      end
    end

## Authentication

    plug Phauxth.Authenticate

### Remember me

    plug Phauxth.Remember

This needs to be called after `plug Phauxth.Authenticate`

## Login and One-time passwords

To login, add the following verify/2 function to the `login` function:

    case Phauxth.Login.verify(params, opts) do
      {:ok, user} -> handle_successful_login
      {:error, message} -> handle_error
    end

For logging in with one-time passwords, which are often used with
two-factor authentication, use Phauxth.Otp.verify/2. This function
is called the same way as the Phauxth.Login.verify/2 function above.

## User confirmation

    Phauxth.Confirm.verify(params, opts)

    Phauxth.Confirm.PassReset.verify(params, opts)

## Starting a new project

To get started, go to the
[New project](https://github.com/riverrun/phauxth/wiki/New-project) page.