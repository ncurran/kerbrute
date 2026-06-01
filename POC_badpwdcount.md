# PoC: kerbrute increments badPwdCount by 2 per guess (issue #58)

This branch wires kerbrute to an instrumented build of gokrb5 to make the
double AS-REQ visible. The root cause is in the gokrb5 dependency, not in
kerbrute's own code.

## Why it happens

kerbrute builds its client with `AssumePreAuthentication(true)`
(`session/session.go`), so the **first** AS-REQ already carries a
`PA-ENC-TIMESTAMP`. A wrong password fails decryption at the DC, which
increments `badPwdCount` once and returns `KDC_ERR_PREAUTH_FAILED`.

gokrb5's `ASExchange` (`v8/client/ASExchange.go`) then treats
`KDC_ERR_PREAUTH_FAILED` the same as `KDC_ERR_PREAUTH_REQUIRED` and sends a
**second** AS-REQ with another timestamp. The password is still wrong, so the
DC increments `badPwdCount` a second time — **+2 per guess**. A correct
password succeeds on the first AS-REQ (no retry), so only failed guesses
double-count, which is the worst case for lockout safety.

The fork used here:
`replace github.com/ropnop/gokrb5/v8 => github.com/ncurran/gokrb5/v8` (branch
`badpwd-instrument`) adds stderr prints at both `sendToKDC` call sites.

## Build

    go build -o kerbrute .

## Run (against a test DC, with a wrong password)

    ./kerbrute passwordspray -d example.local --dc 10.0.0.1 users.txt 'WrongPassword1'

Per pre-auth-required user you will see two AS-REQs on stderr:

    [gokrb5][ATTEMPT 1] AS-REQ for bob@EXAMPLE.LOCAL - preemptive PA-ENC-TIMESTAMP (wrong password = badPwdCount +1)
    [gokrb5][ATTEMPT 2] retry after KDC_ERR_PREAUTH_FAILED (code 24) - second PA-ENC-TIMESTAMP (wrong password AGAIN = badPwdCount +1, total +2 for one guess)

## Verify

On the DC, read the target user's `badPwdCount` before and after a single
one-password run. It increases by 2 per guess for kerbrute, versus 1 for tools
that treat `KDC_ERR_PREAUTH_FAILED` as terminal (e.g. CrackMapExec/NetExec).
