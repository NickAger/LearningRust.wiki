Homework from Kieran:

* How does Rust handle C++ placement new across a set of registers
* How to bit twiddle with say a 32bit register
* How does threading work for an embedded target.

## Mapping to registers
* [svd2rust](https://github.com/rust-embedded/svd2rust)
* [Memory-Mapped Registers in Tock](https://www.tockos.org/blog/2018/mmio-registers/) - comparison of svdregs vs svdrust
* [Bit-level packing and unpacking](http://www.hashmismatch.net/libraries/packed-struct/)
* [Bit flags crate](https://docs.rs/bitflags/1.0.4/bitflags/)
* [Memory Mapped Registers](https://docs.rust-embedded.org/book/start/registers.html)

## Placement new
* [How I Wrote a Modern C++ Library in Rust](https://hsivonen.fi/modern-cpp-in-rust/)
* [Mapping rust to the vector table](https://rust-embedded.github.io/embedonomicon/exceptions.html)

## Embedded OS
* [Realtime for the masses](https://github.com/japaric/cortex-m-rtfm)
* [Rust wrapper for FreeRTOS](https://github.com/hashmismatch/freertos.rs) and [Free Rtos meets rust](http://www.hashmismatch.net/freertos-meets-rust/)
* [TockOS](https://www.tockos.org) - but more for running "mutually distrustful applications on low-memory and low-power microcontrollers"

## Other
* [Memory Safe DMA transfer](https://blog.japaric.io/safe-dma/)