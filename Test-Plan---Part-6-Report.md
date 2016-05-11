### Test Plan

Testing has been a part of our development process since day one. In the below sections, we what are test suite looks like and how we do automation - 

#### Unit Tests
The **Scanner** and **Parser** portions of our compiler have been unit-tested. This was done so that we could be sure that the grammar codified in `parser.mly` was correct and outputted valid token on entering expression. To test this aspect, we used **Menhir**'s `--interpret` flag to help us in testing. We created a Python program that takes a filename of tokens and generates a parse tree as outputted by Menhir. 

```python
#!/usr/bin/python

from datetime import datetime

def interpret(s):
    from subprocess import Popen, PIPE, STDOUT
    p = Popen(["menhir", "--interpret", "src/parser.mly"], stdout=PIPE, stdin=PIPE, stderr=PIPE)
    p.stdin.write(s + "\n")
    res = p.communicate()[0].strip()
    return "ACCEPT" == res

def log(msg, success=False):
    color = u'\033[92m' if success else u'\033[91m'
    symbol = u'\u2713' if success else u'\u2717'
    print " ".join([color, symbol, msg])

def begintest(filename):
    with open(filename) as f:
        count = 0
        start = datetime.now()
        for line in f.readlines():
            tokens = line.strip()
            if len(tokens) and not tokens.startswith("//"):
                res = interpret(tokens)
                log("Passed" if res else "Fail", res)
                if not res:
                    print line
                count += 1
    diff = datetime.now() - start
    print "Ran %d tests in %fs" % (count, diff.total_seconds())

begintest("test/menhir-test.txt")
```

#### Integration Tests

Once we started work on the remaining portions of the compiler (typechecker and codegen), we started writing integration tests to test the compiler end-to-end. Though we did not follow test-driven development in the usual style, we followed every feature commit with a thorough set of test cases. At the time of this writing, our compiler has 110 test cases which check each aspect of the compiler. 

The following is a list of test-cases that we have written. As it can be seen, the names of the files have been kept descriptive for each feature they stand for. The sections below give a rough outline of a few test cases that were added in the test suite. The complete list of all the test cases are given below -
 
- *Literals*
  - declaration of literals of all types.
  - assignment of literals.
  - ...

- *Functions*
  - function declaration.
  - passing functions as arguments.
  - function calls.
  - recursive function calls.
  - generic functions
  -  ...

- *Type System*
  - annotating types explicitly
  - incorrect number of function arguments check. 
  - incorrect type of function arguments.
  - type check of primary type expressions.
  - type check of composite type expressions.
  -  ...

- *Maps*
  - Adding an element gives a new map
  - Only a key of valid type should be allowed
  - Deleting the key from the map gives a new map
  - ...

- *List*
  - List standard library functions work as expected
  - List concat works only with correct types
  - List equality on lists containing the same elements
  - ... 

#### Automation
The test suite is automated and is written in OCaml. It works by simply looking at format of the `jsjs` file, compiles it and finally runs it with Node.js. If the file starts with `pass` the test-runner expects the code to compile and produce output as given in the corresponding `.out` file. Instead, if the test starts with `pass`, the file is expected to not compile and generate a warning message as given in the corresponding output file. 

Here's a sample output of the test-cases -

```
    Test Summary
    -------------------------
    All testcases complete.
    Total Testcases : 110
    Total Passing   : 110
    Total Failed    : 0
    Execution time  : 0.123073s
```

Lastly, we also have continuous integration with Travis CI setup that automatically checks and runs all our test cases whenever a commit is pushed or a pull-request is opened on our repository. 

#### Testcases

A list of all test-cases

```
λ make run-test

    ✓ pass-unit_equality2.jsjs
    ✓ pass-unit_equality.jsjs
    ✓ pass-unaryops.jsjs
    ✓ pass-semi_annotated_map.jsjs
    ✓ pass-semi_annotated_function.jsjs
    ✓ pass-scoping2.jsjs
    ✓ pass-scoping.jsjs
    ✓ pass-moreexception.jsjs
    ✓ pass-modulenamescoping.jsjs
    ✓ pass-math.jsjs
    ✓ pass-mapvalues.jsjs
    ✓ pass-mapmerge.jsjs
    ✓ pass-mapinit.jsjs
    ✓ pass-mapequality1.jsjs
    ✓ pass-mapcount.jsjs
    ✓ pass-map_set.jsjs
    ✓ pass-map_keys_values.jsjs
    ✓ pass-map_keys.jsjs
    ✓ pass-map_has.jsjs
    ✓ pass-map_get.jsjs
    ✓ pass-map_del.jsjs
    ✓ pass-map_booleanops.jsjs
    ✓ pass-listequality3.jsjs
    ✓ pass-listequality1.jsjs
    ✓ pass-list_sort_str.jsjs
    ✓ pass-list_sort_num.jsjs
    ✓ pass-list_sort_custom_comp.jsjs
    ✓ pass-list_rev.jsjs
    ✓ pass-list_remove.jsjs
    ✓ pass-list_range.jsjs
    ✓ pass-list_nthexception.jsjs
    ✓ pass-list_map.jsjs
    ✓ pass-list_length.jsjs
    ✓ pass-list_iter.jsjs
    ✓ pass-list_insertexception.jsjs
    ✓ pass-list_insert.jsjs
    ✓ pass-list_foldleft.jsjs
    ✓ pass-list_filter.jsjs
    ✓ pass-list_concat.jsjs
    ✓ pass-list_booleanops.jsjs
    ✓ pass-ifelse.jsjs
    ✓ pass-identityfn.jsjs
    ✓ pass-helloworld.jsjs
    ✓ pass-generic_annotated_map.jsjs
    ✓ pass-generic_annotated_list.jsjs
    ✓ pass-generic_annotated_function.jsjs
    ✓ pass-function_args.jsjs
    ✓ pass-fn_compose.jsjs
    ✓ pass-exception.jsjs
    ✓ pass-empty_list.jsjs
    ✓ pass-disposablevar.jsjs
    ✓ pass-cons.jsjs
    ✓ pass-booleanprecedence.jsjs
    ✓ pass-booleanops2.jsjs
    ✓ pass-booleanops.jsjs
    ✓ pass-assign2.jsjs
    ✓ pass-anonymousfnapp.jsjs
    ✓ pass-annotated_type.jsjs
    ✓ fail-unaryops.jsjs
    ✓ fail-scoping_order.jsjs
    ✓ fail-recursivelistfnapp.jsjs
    ✓ fail-recursivefnapp.jsjs
    ✓ fail-recursive3.jsjs
    ✓ fail-recursive2.jsjs
    ✓ fail-recursive.jsjs
    ✓ fail-mapvalues.jsjs
    ✓ fail-mapmerge.jsjs
    ✓ fail-mapinit.jsjs
    ✓ fail-map_value_type2.jsjs
    ✓ fail-map_value_type.jsjs
    ✓ fail-map_set2.jsjs
    ✓ fail-map_set1.jsjs
    ✓ fail-map_key_type2.jsjs
    ✓ fail-map_key_type.jsjs
    ✓ fail-map_has.jsjs
    ✓ fail-map_get.jsjs
    ✓ fail-map_del.jsjs
    ✓ fail-map_booleanops.jsjs
    ✓ fail-listequality2.jsjs
    ✓ fail-list_sort_comptype.jsjs
    ✓ fail-list_sort_comp.jsjs
    ✓ fail-list_lit.jsjs
    ✓ fail-list_insert.jsjs
    ✓ fail-list_foldleft.jsjs
    ✓ fail-list_filter.jsjs
    ✓ fail-list_concat.jsjs
    ✓ fail-list_booleanops.jsjs
    ✓ fail-js_keyword.jsjs
    ✓ fail-invalid_return.jsjs
    ✓ fail-invalid_module.jsjs
    ✓ fail-incorrect_block_usage.jsjs
    ✓ fail-ifelse3.jsjs
    ✓ fail-ifelse2.jsjs
    ✓ fail-ifelse1.jsjs
    ✓ fail-genericfns.jsjs
    ✓ fail-faulty_iter.jsjs
    ✓ fail-equality_type.jsjs
    ✓ fail-duplicate_vars_in_functions.jsjs
    ✓ fail-duplicate_variables.jsjs
    ✓ fail-duplicate_args.jsjs
    ✓ fail-disposablevar.jsjs
    ✓ fail-declare_keyword.jsjs
    ✓ fail-cons.jsjs
    ✓ fail-booleanops.jsjs
    ✓ fail-assign3.jsjs
    ✓ fail-assign1.jsjs
    ✓ fail-anonymousfnapp2.jsjs
    ✓ fail-anonymousfnapp.jsjs
    ✓ fail-annotated_num.jsjs
    ✓ fail-annotated_lists.jsjs

    Test Summary
    -------------------------
    All testcases complete.
    Total Testcases : 110
    Total Passing   : 110
    Total Failed    : 0
    Execution time  : 0.123073s
```