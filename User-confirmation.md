This page gives an overview of how to use Phauxth.Confirm to provide user confirmation,
using an email address or phone number.

If you have setup your app using `mix phauxth.new --confirm`, the basic user confirmation
functionality will be ready. However, you will still need to do the following:

* add an email / phone messaging module
* add the `confirm_request` function to the `create` function in the user_controller.ex file

## An outline of the user confirmation process

The processes of confirming the user's email address / phone number and of resetting the password
are mostly the same as each other and are shown below (in this guide, the user_controller.ex and password_reset_controller.ex are files created by the `mix phauxth.new --confirm` command):

1. A key is created and a link containing the key is sent to the user
    * with user confirmation, this is done when creating the user in the user_controller
    * when resetting the password, this is done in the create function in the password_reset_controller
2. The user clicks on the link to confirm his / her email / phone number
    * this will send the user to the `update` function in the confirm_controller or the
`edit` function in the password_reset_controller
3. The key is checked by the Phauxth.Confirm or Phauxth.Confirm.PassReset plug
    * if the key is correct and still valid, a `phauxth_user` struct is added to the `conn`
    * if the key is invalid, a `phauxth_error` message is added to the `conn`
4. The user is redirected to the login page, or an info / error message is sent to the user
