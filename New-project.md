### Create new phoenix project

Run the following commands (replace alibaba with the name of your project):

    mix phx.new alibaba
    cd alibaba

To create an api, change the `mix phx.new` command to:

    mix phx.new alibaba --no-html --no-brunch

### Run the Phauxth installer

N.B. if you are not using Erlang 20, you might have to build the installer yourself. You can find the instructions in the README in the installer/new directory.

Download and install the [phauxth_new installer](https://github.com/riverrun/phauxth/raw/master/installer/archives/phauxth_new.ez).

    mix archive.install https://github.com/riverrun/phauxth/raw/master/installer/archives/phauxth_new.ez

For a basic setup, run the following command:

    mix phauxth.new

If you want to add email / phone confirmation and password resetting, add the `--confirm` option:

    mix phauxth.new --confirm

If you want to create authentication files for an api, use the `--api` option:

    mix phauxth.new --api

### Add phauxth to deps

Make sure you are using Elixir 1.4 or above.

1. Add phauxth to your `mix.exs` dependencies

    ```elixir
    defp deps do
      [{:phauxth, "~> 0.12-rc"}]
    end
    ```

2. Run `mix deps.get`

### Change the user-identifier, if necessary

The user-identifier, which is used to identify (and index) the user in the database, is `:email`. If you want to change it, to `:username` or something else, you will need to edit the following files (`:username` is used as an example):

* web/models/user.ex
    * change the `unique_constraint` value
* priv/repo/migrations/*_create_user.exs
    * change the `user_index` value
* web/controllers/session_controller.ex
    * change `plug Phauxth.Login when action in [:create]` to
`plug Phauxth.Login, [identifier: :username] when action in [:create]`
* test/controllers/session_controller.exs
    * edit the `valid_attrs` and `invalid_attrs`
* web/templates/session/new.html.eex
    * change the `email` form-group to a `username` form-group

### Create the database and run the migration

    mix ecto.setup

### Customize the Phoenix app

If you ran the `mix phauxth.new` command with the `--confirm` option,
you will need to create a module, using an email / phone library of your choice,
which sends the emails / messages to the user. See the
[user confirmation](https://github.com/riverrun/phauxth/wiki/User-confirmation) page for more details.

To see which routes are available, you can run `mix phx.routes`,
and to start the server, run `mix phx.server`. For tests, run
`mix test`.
