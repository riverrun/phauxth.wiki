This page looks at some of the issues you might face when upgrading Phauxth in existing apps.
It only applies to version 1 and above.

## Version 1.2

The session implementation was changed to use session ids instead of just user ids.

After updating to 1.2, the session cookies will no longer be valid. This will mean that users
will need to log in again.

**If you are using session authentication**, you need to make the following changes to your app:

In the `accounts/user.ex` file, add this line to the schema:

```elixir
field :sessions, {:map, :integer}, default: %{}
```

In the `create_users` migration file, add:

```elixir
add :sessions, {:map, :integer}, default: "{}"
```

After making the above changes, run:

```elixir
mix ecto.reset
MIX_ENV=test mix ecto.drop
```

In the `accounts/accounts.ex` file, add the following functions:

```elixir
def list_sessions(user_id) do
  with user when is_map(user) <- Repo.get(User, user_id), do: user.sessions
end

def add_session(%User{sessions: sessions} = user, session_id, timestamp) do
  change(user, sessions: put_in(sessions, [session_id], timestamp))
  |> Repo.update
end

def delete_session(%User{sessions: sessions} = user, session_id) do
  change(user, sessions: Map.delete(sessions, session_id))
  |> Repo.update
end

def remove_old_sessions(session_age) do
  now = System.system_time(:second)
  Enum.map(list_users(), &change(&1, sessions: :maps.filter(fn _, time ->
    time + session_age > now end, &1.sessions)) |> Repo.update)
end
```

In the `session_controller.ex` file, in the create function, replace
`put_session(conn, :user_id, user.id)` with (Login refers to Phauxth.Login or Phauxth.Confirm.Login):

```elixir
session_id = Login.gen_session_id("F")
Accounts.add_session(user, session_id, System.system_time(:second))
Login.add_session(conn, session_id, user.id)
```

and in the delete function, replace `delete_session(conn, :user_id, user.id)` with:

```elixir
<<session_id::binary-size(17), _::binary>> = get_session(conn, :phauxth_session_id)
Accounts.delete_session(user, session_id)
delete_session(conn, :phauxth_session_id)
```

In the `user_controller.ex` and `password_reset_controller.ex` files, replace
`delete_session(conn, :user_id)` with `delete_session(conn, :phauxth_session_id)`.

In the `session_controller.ex` file in the installer, we have also added a `guest_check`
plug, which is defined in the Authorize module.

See the [example app](https://github.com/riverrun/phauxth-example), which has been updated to version 1.2.

## Version 1.1.1

In version 1.1.1, the token implementation was changed. It now uses JSON instead of the Erlang's term_to_binary / binary_to_term.

As a result, when upgrading Phauxth in your app from 1.1 (or earlier) to a version greater than
1.1, the tokens that were created before the upgrade will no longer be valid.
This means that users will have to login again to create new tokens.