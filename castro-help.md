```
$ castro -h

castro 1.0.0 (Astrolog 7.70)

Usage: castro [-h] [several-options] [-o outfile] infile+
    if outfile not specified, it is derived from infile.
    -o outfile      allowed if exactly one infile, '-' is stdout
    --mapname=mapname     Map file name is <mapname>.map.
                            Default is derived from first infile.
    --helpername=name     File name is <name>.helper.castro
                            Default is derived from map name.
    --nohelperload  Do not put '-i file1 -i file2...' in helper.
    -O level        Optimization level, default -O4.
                    -O2 constant folding, simplify boolean expr.
                    -O0 no optimization. -O3 reorders +/- operands.
                    -O4 '&&' and '||' expressions.
    --astrolog version      Astrolog version to target.
                            For example "760" or "770".
    --addrsort      In "*.map", "*.def" sort by addr, else by name.
    --anonymous     no dates/versions in output files (golden test files)
    --version       version
    -h      output this message
    --Ewarn=ename   Make the specified error a warning.
                    Multiple uses is additive.
                    Can do no-ename to turn warning to error.
                    Use --Ewarn=all for all errors as warnings.
                    Use --Ewarn=none for no errors as warnings.
                    Order is important when using all/none.
                    Use --Ewarn=junk for a list.
                    Default: func-castro var-rsv inner-quote const-ambig switch-base.
    The remaining options are for debug.
    --formatoutput=opt1,... # (for debug) comma separated list of:
            min             - no extra/blank lines
            qflip           - quote flip default inner/outer
            bslash          - split into new-line/backslash lines
            nl              - split into lines
            indent          - indent lines
            run_nl          - split into lines
            run_indent      - indent lines
            debug           - precede macro output with original text
        Default is no options; switch/macro/run on a single line
        which is compatible with all Astrolog versions.
        "min"/"qflip" usable with any Astrolog version.

    The following options are primarily for debug. --gui is also fun to see
    and may provide insight. It shows how the program is parsed. Only uses
    the first file and does not generate any compilation output files.
    --gui           show AST in GUI
    --console       show the tokens and AST in the console
    --test  output prefix parse data
    -v      output debug info, each use increases the output

Errors that can be made warnings
    func-unk     unknown function
    func-narg    wrong number of function arguments
    func-castro  function used internally for code generation
    var-rsv      assign variable to reserved area
    array-oob    array index out of bounds
    inner-quote  inner quote in string stripped
    const-ambig  constant id is ambiguous
    switch-base  switch base adjusted to after function keys
```
