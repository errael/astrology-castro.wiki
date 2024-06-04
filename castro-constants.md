
Currently, the constants defined by `castro` are related to function keys and how `Astrolog` works with them.

## Function keys

| constant   | value | note |
| ---------- | ----- | ---- |
|   FK_NKEY  |   12  | number of function keys

### System key codes

The `~XQ` and `~WQ` `AstroExpression` hook uses the `z` variable for the keycode
for what was entered. The following functions corresond to the function keys.
**Note**: the values returned by these functions are constant on any given
`astrolog` version on a particular system. But the values differ between systems
and versions. Using these functions hides the difference.

Note, these constants are 0 based but the function keys start at one.<br>
**The key code for F1 is `FK_F0_KC() + 1`; for F7 it is `FK_F0_KC() + 7`**.

| function   | note |
| ---------- | ---- |
|   FK_F0_KC() | unmodified function key
| S_FK_F0_KC() | Shift function key
| C_FK_F0_KC() | Control function key
| A_FK_F0_KC() | Alt function key (Shift-Control on some systems)


see ~WQ and ~XQ at
[AstroExpressions](https://www.astrolog.org/ftp/astrolog.htm#express).

This example invokes `dispatch_shift_fk` when a shifted function key is entered.
Note that if the key is consumed, meaning there is no further processing for it,
do something like `z = -1` in the handler.

```
run {
    // register the keypress hook.
    ~XQ {
        if(z > S_FK_F0_KC() && z <= S_FK_F0_KC() + FK_NKEY)
            Switch(dispatch_shift_fk);
    }
}
```

### Function key slots

When a function key is pressed, by default the corresponding switch is invoked.

Note, these constants are 0 based but the function key switch slots start at one.<br>
**The switch slot for F1 is `FK_F0 + 1`; for F7 it is `FK_F0 + 7`**.

| constant   | switch slot | note |
| ---------- | ----------- | ---- |
|   FK_F0 |   0         | unmodified function key slots
| S_FK_F0 |  12         | Shift function key slots
| C_FK_F0 |  24         | Control function key slots
| A_FK_F0 |  37         | Alt function key slots (Shift-Control on some systems)

Example
```
switch my_op @FK_F0 + 3 { cprintf "executing my_op\n" } // assigned to F3

macro run_my_op { Switch(my_op); } // execute my_op, which happens to be F3

// execute the switch associated with function key F3
macro runf3 { Switch(FK_F0 + 3); }
```

