# Testa Rossa

<p align="center"><img src="testarossa.png" width="256"></p><p></p>

`TestaRossa` is a simple utility on top of Go's standard `testing` library that prints the `full/path/to/the/source/file/of/the/unit_test.go:line` of a failed assertion, which in VSCode is a clickable link. Unlike `t.Log`, output is printed using `fmt.Printf` during the execution of the test rather than at its conclusion.

`TestaRossa` supports a functional pattern:

```go
func TestMe(t *testing.T) {
    neo := 1999
    testarossa.Equal(t, 1, neo, "You are not the %d", 1)
    
    err := errors.New("This is bad")
    testarossa.NoError(t, err)

    html := `<html><body><div class="banner">Hello, <b>World</b>!</div></body></html>`
    testarossa.HTMLMatch(t, html, "DIV.banner", "^World$")

    droids := 1234
    testarossa.Must(t, testarossa.Zero(t, droids, "These are not the droids you are looking for")) // Stops the test if the assertion fails

    db, err := openDatabase()
    testarossa.MustNoError(t, err) // Stops the test if err is not nil
}
```

as well as a more object-oriented pattern:

```go
func TestMe(t *testing.T) {
    assert := testarossa.For(t)

    neo := 1999
    assert.Equal(1, neo, "You are not the %d", 1)
    
    err := errors.New("This is bad")
    assert.NoError(err)
    
    result, err := doSomething(param)
    assert.Expect(err, nil, result, 1234)

    html := `<html><body><div class="banner">Hello, <b>World</b>!</div></body></html>`
    assert.HTMLMatch(html, "DIV.banner", "^World$")

    db, err := openDatabase()
    assert.MustNoError(err)        // Stops the test if err is not nil
    assert.Must(assert.NotNil(db)) // Stops the test if the assertion fails
}
```

Example test output:

```
--- FAIL: TestMe
    /my_projects/github.com/microbus-io/testarossa/my_test.go:10
    Expected '1', actual '1999'
    You are not the 1
--- FAIL: TestMe
    /my_projects/github.com/microbus-io/testarossa/my_test.go:12
    Expected no error
    This is bad
--- FAIL: TestMe (0.00s)
FAIL
FAIL	github.com/microbus-io/testarossa	0.173s
FAIL
```

`TestaRossa` is licensed by Microbus LLC under the [Apache License 2.0](http://www.apache.org/licenses/LICENSE-2.0).
