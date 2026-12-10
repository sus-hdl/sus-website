## Main Features through examples
### Pipelining through [Latency Counting](../docs/latency_counting/latency_counting.md)
```sus
module pow17 : int#(0..100) i -> int o {
        int i2  = i   * i
    reg int i4  = i2  * i2
        int i8  = i4  * i4
    reg int i16 = i8  * i8
            o   = i16 * i
}
```
![Registers can be inserted](insertRegisters.png)

### FIZZ-BUZZ Lookup Table using Generative Code
```sus
module fizz_buzz_gen #(int TABLE_SIZE) : int#(0..TABLE_SIZE) v -> int fb {
    gen int FIZZ = 888
    gen int BUZZ = 555
    gen int FIZZ_BUZZ = 888555

    gen int[TABLE_SIZE] lut

    for int i in 0..TABLE_SIZE {
        gen bool fizz = i mod 3 == 0
        gen bool buzz = i mod 5 == 0

        gen int tbl_fb
        if fizz & buzz {
            tbl_fb = FIZZ_BUZZ
        } else if fizz {
            tbl_fb = FIZZ
        } else if buzz {
            tbl_fb = BUZZ
        } else {
            tbl_fb = i
        }

        lut[i] = tbl_fb
    }

    fb = lut[v]
}
```
In the end, the generative code is executed and all that results is a lookup table. 

### [Domains](../docs/latency_counting/domains.md) for separating out logically distinct pipelines
Latency Domains are a way of splitting up temporally unrelated wires. Take for instance the [FIFO](https://sus-lang.org/std/fifo.html#FIFO):
```sus
module FIFO #(T, int DEPTH, int MAY_PUSH_LATENCY) {
   domain push_dom
    output bool may_push'-MAY_PUSH_LATENCY
    action push'0 : T push_data'0

   domain pop_dom
    output bool may_pop'0
    action pop'0 : -> T pop_data'1

   domain reset
    action rst
}
```

Similar to [Clocks](../docs/clocks.md), the `domain` statement applies to all **ports** that are declared lexically after it. In the FIFO example, `may_push`, `push`, and `push_data` belong to `domain push_dom`, and `may_pop`, `pop`, and `pop_data` belong to `pop_dom`. The reset signal also goes into its own domain. 

Clearly, within the scope of "pushing" there are cycle-wise relationships, and within the scope of "popping" there are relationships, but there is no such direct cycle-to-cycle correspondence across these two scopes. 

With domains, we make the lack of dependencies between the interfaces clear. 
