## Create new phoenix project

Run the following commands (replace alibaba with the name of your project):

    mix phx.new alibaba
    cd alibaba

To create an api, change the `mix phx.new` command to:

    mix phx.new alibaba --no-html --no-brunch

## Run the Phauxth installer

N.B. if you are not using Erlang 20, you might have to build the installer yourself. You can find the instructions in the README in the installer/new directory.

Download and install the [phauxth_new installer](https://github.com/riverrun/phauxth/raw/master/installer/archives/phauxth_new.ez).

    mix archive.install https://github.com/riverrun/phauxth/raw/master/installer/archives/phauxth_new.ez

For a basic setup, run the following command:

    mix phauxth.new

If you want to add email / phone confirmation and password resetting, add the `--confirm` option:

    mix phauxth.new --confirm

If you want to create authentication files for an api, use the `--api` option:

    mix phauxth.new --api

And for an api with user confirmation:

    mix phauxth.new --api --confirm

## Add phauxth to the app's dependencies

Make sure you are using Elixir 1.4 or above.

Add phauxth and one of the following password hashing libraries (argon2_elixir, bcrypt_elixir
or pbkdf2_elixir) to your `mix.exs` dependencies and then run `mix deps.get`

```elixir
defp deps do
  [
    {:phauxth, "~> 0.15"},
    {:bcrypt_elixir, "~> 0.12"},
  ]
end
```

## Create the database, run the migration and seed data

    mix ecto.setup

### Create user(s)

If you want to create a user, or users, at this stage, add the required data to the `priv/repo/seeds.exs`
file before running `mix ecto.setup`. The example below shows you how it should be formatted. If you are using email / phone confirmation, you need to add `confirmed_at: DateTime.utc_now()` to each user map.

```elixir
users = [
  %{email: "ted@mail.com", password: "password"},
  %{email: "franny@mail.com", password: "password"},
  %{email: "eddybaby@mail.com", password: "password"}
]

for user <- users do
  {:ok, user} = MyApp.Accounts.create_user(user)
end
```

## Customize the Phoenix app

If you ran the `mix phauxth.new` command with the `--confirm` option,
you will need to create a module, using an email / phone library of your choice,
which sends the emails / messages to the user. See the
[user confirmation](https://github.com/riverrun/phauxth/wiki/User-confirmation) page for more details.

### Useful Phoenix commands

* mix phx.routes - see what routes are defined
* mix phx.server - run the server
* mix test - run the tests
* mix ecto.setup - create the database, run migrations and seed data
* mix ecto.reset - drop the database and then run ecto.setup

