This page looks at some of the issues you might face when upgrading Phauxth in existing apps.
It only applies to version 1 and above.

## Tokens

In version 1.1.1, the token implementation was changed -- see
[this issue](https://github.com/riverrun/phauxth/issues/37).

As a result, when upgrading Phauxth in your app from 1.1 (or earlier) to a version greater than
1.1, the tokens that were created before the upgrade will no longer be valid.
This means that users will have to login again to create new tokens.