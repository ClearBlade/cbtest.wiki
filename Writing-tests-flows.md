
Most tests will usually be a series of steps that prepare the test, perform an
action, and then check for expected results. However, sometimes some tests cannot
be expressed as a series of steps in a single timeline, sometimes we need to be
able to represent multiple timelines running in parallel, one after the other,
etc.

For this kind of tests you can use the `flow` module, which exposes three main
components that make it easy to build highly parallel workflows:

1. The flow builder (`flow.NewBuilder`) for creating the workflows that we use in
   our tests.

2. The flow runner (`flow.Run`) for executing workflows that were created with
   the builder.

3. The flow memoizer (`flow.NewMemoizer`) for creating shared context(s) that can
   be used across the workflow.

### Flow builder

The builder lets you create the workflows using a fluent builder pattern. A
`Sequence` block will run its steps in order, while a `Parallel` block will
run its steps in parallel (hence unpredictable order); a worker in the workflow
can be defined using the `Run` block.

See the following example for reference:

```Go
workflow := flow.NewBuilder().Sequence(func(b *flow.Builder) {

  b.Parallel(func(b *flow.Builder) {

    b.Run(func(t *flow.T, ctx flow.Context) {
      t.Log("FOO")
    })

    b.Run(func(t *flow.T, ctx flow.Context) {
      t.Log("BAR")
    })

    b.Run(func(t *flow.T, ctx flow.Context) {
      t.Log("BAZ")
    })
  })

  b.Sequence(func(b *flow.Builder) {

    b.Run(func(t *flow.T, ctx flow.Context) {
      t.Log("ONE")
    })

    b.Run(func(t *flow.T, ctx flow.Context) {
      t.Log("TWO")
    })

    b.Run(func(t *flow.T, ctx flow.Context) {
      t.Log("THREE")
    })
  })
})
```

Please note that in the example above, the workers that we pass to `Run` are
lazily evaluated, and will be executed later when we run the workflow; in contrast
with `Sequence` and `Parallel` that are evaluated eagerly.

### Flow runner

To execute the workflow:

```Go
flow.Run(t, workflow)
```

Note that the test driven by `t` will fail if the workflow fails. If you want to
keep the test running even after the workflow is done executing, use the `RunE`
function instead.

### Flow memoizer

Workers defined by the builder `Run` function receive a context parameter that
is usually created before the worker is ran. However, sometimes we have workflows
that are separated in initialization, action, and verification stages; with the
latter stages depending on values created in the former stages.

For example, a worker could create a databse connection in an initial stage, passing
the value down for a different worker to use. In those cases, we can use the memoizer:

```Go
devices := flow.NewMemoizer()

workflow := flow.NewBuilder().Sequence(func(b *flow.Builder) {

  b.WithName("Create and connect").Parallel(func(b *flow.Builder) {
    for idx := 0; idx < 100; idx++ {
      b.WithContext(devices.get(idx)).Run(func(t *flow.T, ctx flow.Context) {
        conn, err := ConnectToSomewhere()
        should.NoError(t, err)
        ctx.Stash("conn", conn)
      })
    }
  })

  b.WithName("Use connection").Parallel(func(b *flow.Builder) {
    for idx := 0; idx < 100; idx++ {
      b.WithContext(devices.get(idx)).Run(func(t *flow.T, ctx flow.Context) {
        conn, ok := ctx.Untash("conn")
        should.Expect(t, ok, to.BeTrue())
        // use conn
      })
    }
  })
})
```

### Full example

[flow-example]: https://github.com/clearblade/cbtest/tree/master/examples/flow

Check the [flow example][flow-example] for a working test of everything we
discussed here.

